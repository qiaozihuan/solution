赛时一开始复杂度写假了痛失首 A（悲）。

队友第一眼让我看看这个模数是不是质数，然后我顺带算了一下，发现还是个 $\text{NTT}$ 模数，生成函数估计跑不掉了，于是这个题就被甩给了我。

看完题显然会做一个 dp，设 $f_{i,j}$ 为以 $i$ 为根的子树中，$i$ 在一个大小为 $j$ 的联通块的方案数，若将 $F_u(x)$ 视作 $f_u$ 的生成函数，即 $F_u(x)=\sum\limits_{i=1}^{siz_u}f_{u,i}x^i$。

由于要求的就是 $F_{1}(x)$，这个 dp 大概率是不可避免的，硬刚一下。

显然有转移 $F_u(x)=x(\prod\limits_{(u,v)\in E} (F_v(x)+2^{siz_v-1}))$，后面的这一项 $2^{siz_v-1}$ 表示割掉 $(u,v)$ 这条边。

直接做当然是 $O(n^2)$ 的，考虑优化一下：

### 如果是菊花怎么做

换句话说，假如我已经知道了 $u$ 节点所有儿子的生成函数，怎么快速算 $F_u(x)$。这个问题很经典，我们要计算一堆多项式的乘积，考虑如果使用 $\text{NTT}$ 做多项式乘法，算两个生成函数的乘积的代价是他们长度的和乘一个 $\log$ 的。这个 $\log$ 可以放到最外面，那这就是合并石子问题，直接拿一个堆去贪心选出当前长度最小的两个把它们乘到一起即可。

然而这样做的复杂度依旧不会低于 $O(\sum\limits_{i=1}^n siz_i)$，希望能上一点更好用的优化。

发现这样的相当于是枚举所有子树大小，所以可以考虑像 dsu 一样直接套一个轻重链剖分上去。我们树剖，对于轻儿子做上面的事情，重儿子单独考虑一下。

那么也就是说，对于一条重链，需要单独处理一条链上的转移，于是自然联想到下面的问题：

### 如果是链怎么做

首先发现转移每次都要乘的部分是 $F_v(x)+2^{siz_v-1}$，所以不妨维护 $F_v(x)+2^{siz_v-1}$，而不是 $F_v(x)$ 本身。

发现转移有点像一个一次函数的复合，比如说现在考虑 $F_v \to F_u$，其中 $v$ 是 $u$ 的重儿子，已经算出来了 $F_v$ 的真实值，计算现在 $F_u$，设 $G_u$ 是 $u$ 所有轻儿子的生成函数加上 $2^{siz}$ 的乘积，那么 $F_u=xG_u\times F_v+2^{siz_u-1}$，于是可以使用矩阵刻画一次函数的复合。

$$
\begin{bmatrix}
F_v , 1\\
\end{bmatrix} 
\times 
\begin{bmatrix}
xG_u , 0\\
2^{siz_u-1} , 1\\
\end{bmatrix} =
\begin{bmatrix}
F_u , 1\\
\end{bmatrix} 
$$

因此直接预处理所有转移矩阵，对这些多项式矩阵跑一个分治$\text{NTT}$ 即可，这样就可以快速合并重链。

把两个做法拼到一起就做完了。

下面分析复杂度：首先是重链合并部分，把矩阵乘法看作是普通的多项式乘法，复杂度不变，底层节点的多项式长度和不超过 $O(n)$，于是这部分复杂度是分治带一个 $\log$，乘法带一个 $\log$，总复杂度 $O(n\log^2n)$。

然后是轻儿子部分，轻儿子大小和是 $O(n\log n)$ 的，合并果子部分复杂度和分治没有区别，所以复杂度是 $O(n\log^3 n)$。

正解应该是 $O(n\log^2n)$ 的，但是我复杂度有两个 $\log$ 跑不满，先自信一下。

然后看这个题 $20$ 组多测，$10^5$ 的数据范围以及巨大时限，还是写了一下，最后加上了预处理单位根（lfxxx：至尊 $\text{NTT}$）以及对多项式乘法的神秘卡常还是通过了。

复杂度写错的原因是错把大根堆当小根堆，这是什么神奇的写法（全恼）。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1811939329
using namespace std;
int quickpow(int a,int b){
	int ret=1;
	while(b){
		if(b&1) ret=1ll*ret*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}return ret;
}
#define poly vector<int> 
int ri[200005];
int root[1<<22];
int iroot[1<<22];
int G=13;
void init_root(){
	int w=quickpow(G,(mod-1)/(1<<22));
	int iw=quickpow(w,mod-2);
	root[0]=iroot[0]=1;
    for(int i=1;i<(1<<22);i++){
		root[i]=1ll*root[i-1]*w%mod;
		iroot[i]=1ll*iroot[i-1]*iw%mod;
    }
}
void init_NTT(int N,int lim){
	for(int i=0;i<N;i++){
		ri[i]=(ri[i>>1]>>1)|((i&1)<<(lim-1));
	}
}
void NTT(poly &f,int N,int op){
	for(int i=0;i<N;i++){
		if(i<ri[i]) swap(f[i],f[ri[i]]);
	}
	for(int len=2,k=1;len<=N;len<<=1,k<<=1){
		int st=(1<<22)/len;
		for(int i=0;i<N;i+=len){
			for(int j=0,St=0;j<k;j++,St+=st){
				int w=(op==1)?root[St]:iroot[St];
				int x=f[i+j],y=1ll*f[i+j+k]*w%mod;
				f[i+j]=x+y;
				if(f[i+j]>=mod) f[i+j]-=mod;
				f[i+j+k]=x+mod-y;
				if(f[i+j+k]>=mod) f[i+j+k]-=mod;
			}
		}
	}
	if(op!=1){
		int inv=quickpow(N,mod-2);
		for(int i=0;i<N;i++){
			f[i]=1ll*f[i]*inv%mod;
		}
	}
}
poly operator *(poly A,poly B){
	if(1ll*A.size()*B.size()==0) return {};
//	cout<<A.size()<<' '<<B.size()<<'\n';
	if(min(A.size(),B.size())<=7||1ll*A.size()*B.size()<1000){
		poly ret;ret.resize(A.size()+B.size()-1);
		for(int i=0;i<(int)A.size();i++){
			for(int j=0;j<(int)B.size();j++){
				ret[i+j]=(ret[i+j]+1ll*A[i]*B[j])%mod;
			}
		}
		return ret;
	}
	int n=1,lim=0;int len=A.size()+B.size();
	while(n<=len) n<<=1,lim++;
	init_NTT(n,lim);
	A.resize(n),B.resize(n);
	NTT(A,n,1),NTT(B,n,1);
	for(int i=0;i<n;i++) A[i]=1ll*A[i]*B[i]%mod;
	NTT(A,n,0);
	A.resize(len-1);
	return A;
}
poly operator +(poly A,poly B){
	if(A.size()<B.size()) swap(A,B);
	for(int i=0;i<(int)B.size();i++){
		A[i]+=B[i];
		if(A[i]>=mod) A[i]-=mod;
	}
	return A;
}
struct edge{
	int from,to;
}e[100005<<1];int head[100005],Stree;
void addedge(int x,int y){
	e[++Stree].to=y;
	e[Stree].from=head[x],head[x]=Stree;
}
int fa[100005],siz[100005],son[100005],dep[100005];
bool istop[100005];
void dfs1(int now,int F){
	fa[now]=F;
	dep[now]=dep[F]+1;
	siz[now]=1;
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==F) continue;
		dfs1(u,now);
		siz[now]+=siz[u];
		if(siz[u]>siz[son[now]]) son[now]=u;
	}
}
void dfs2(int now,int TOP){
	if(now==TOP) istop[now]=1;
	if(son[now]) dfs2(son[now],TOP);
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa[now]||u==son[now]) continue;
		dfs2(u,u);
	}
}
struct mat{
	poly a[2][2];
	poly *operator [](int x){
		return a[x];
	}
};
mat operator *(mat A,mat B){
	mat ret;
	for(int i=0;i<2;i++) for(int j=0;j<2;j++) ret[i][j].clear();
	for(int i=0;i<2;i++){
		for(int j=0;j<2;j++){
			for(int k=0;k<2;k++){
				ret[i][k]=ret[i][k]+A[i][j]*B[j][k];
			}
		}
	}return ret;
}
struct node1{
	poly f;
};
bool operator <(node1 x,node1 y){
	return x.f.size()>y.f.size();
}
poly f[100005];
bool lf[100005];
vector<mat> vec;
mat solve(int l,int r){
	if(l==r) return vec[l];
	int mid=(l+r)>>1;
	return solve(l,mid)*solve(mid+1,r);
}
void dfs(int now){
	if(!son[now]) lf[now]=1;
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa[now]) continue;
		dfs(u);
	}
	priority_queue<node1> q;
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa[now]||u==son[now]) continue;
		q.push((node1){f[u]});
	}
	q.push((node1){{1}});
	while(q.size()>1){
		node1 L=q.top();q.pop();
		node1 R=q.top();q.pop();
		q.push((node1){L.f*R.f});
	}f[now]=q.top().f;
	
	if(!istop[now]) return ;
	if(lf[now]){
		f[now]={1,1};
		return ;
	}
	int x=now;
	vec.clear();
//	for(int u:f[now]) cout<<u<<' ';cout<<'\n';
	while(!lf[x]){
		mat A;
		f[x].insert(f[x].begin(),0);
//		for(int u:f[x]) cout<<u<<" ";cout<<'\n';
		A[0][0]=f[x];
		A[0][1]={};
		A[1][0]={quickpow(2,siz[x]-1)};
		A[1][1]={1};
		vec.push_back(A);
		x=son[x];
	}
	reverse(vec.begin(),vec.end());
//	cout<<vec.size()<<'\n';
	mat ret=solve(0,vec.size()-1);
	poly A=ret[0][0];
	A.push_back(0);for(int i=(int)A.size()-1;i;i--){
		A[i]+=A[i-1];if(A[i]>=mod) A[i]-=mod;
	}
//	A=A*(poly){1,1};
	poly B=ret[1][0];
	f[now]=A+B;
}
int n;
void solve(){
	cin>>n;
	if(n==1){
		cout<<1<<'\n';
		return ;
	}
	for(int i=1;i<n;i++){
		int x,y;cin>>x>>y;
		addedge(x,y),addedge(y,x);
	}
	dfs1(1,1),dfs2(1,1);
	dfs(1);
	for(int i=1;i<=n;i++){
		cout<<f[1][i]<<' ';
	}cout<<'\n';
	
	for(int i=1;i<=n;i++) head[i]=fa[i]=siz[i]=dep[i]=son[i]=istop[i]=lf[i]=0,f[i].clear();
	for(int i=1;i<=Stree;i++) e[i].from=e[i].to=0;
	Stree=0;
}
signed main(){
	init_root();
//	freopen("_.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int tt;cin>>tt;
	while(tt--) solve();
}
```
