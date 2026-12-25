AI 声明：使用了 AI 优化排版，并保证本人贡献大于 AI。

首先，这类题看起来很诡异；其次，做法其实很套路；最后，它非常难调。

首先，我们发现这道题给出了树的部分分，因此可以先研究树上的做法，再推广到一般图。

先考虑树上的暴力。二进制枚举树上的一个点集 $T$，然后求出

$$
\left|\bigcup_{x\in T,y\in T}\operatorname{path}(x,y)\right|.
$$

这个问题很经典：它其实就是 $T$ 在树上的虚树大小。因此，将 $T$ 中的点按 dfs 序排序，求出

$$
\frac{\sum_{i=1}^{|T|}\operatorname{dist}(T_i,T_{i-1})}{2}
$$

即可，其中特别地令 $T_0=T_{|T|}$。这个式子给出的是虚树的边权和，因此虚树点数为该值加 $1$。记虚树点数为 $siz$，则这个 $T$ 对应的 $S$ 的数量是 $2^{siz}$。

现在考虑优化这个过程，进行树形 dp。定义 $f_u$ 表示：在 $u$ 的子树中选出一个非空子集，使得这个非空子集对应的虚树的最高点为 $u$ 时，所有虚树的 $2^{siz}$ 之和。

令 $\operatorname{Tree}(S)$ 表示点集 $S$ 对应的虚树，$\operatorname{High}(S)$ 表示点集 $S$ 中最浅的点。

为了满足 $u\in \operatorname{Tree}(T)$，$T$ 应该满足：$u\in T$，或者存在至少两棵子树 $v_1,v_2,\dots,v_k$，这些子树中存在点被 $T$ 包含。

如果选择 $v$ 的子树中的点，可能会发现：选择出来的点集 $T_v$ 可能满足

$$
\operatorname{High}(\operatorname{Tree}(T_v))\ne v,
$$

也就是说，只用 $f_v$ 计算会漏掉一部分情况，应该使用

$$
\sum_{x\in \operatorname{Subtree}(v)} 2^{dep_v-dep_x}f_x,
$$

令这个东西为 $g_v$。

则选择 $u$ 的总权值和是

$$
2\prod_{v\in son_u}(g_v+1),
$$

不选择 $u$ 的总权值和是

$$
2\left(\prod_{v\in son_u}(g_v+1)-\sum_{v\in son_u}g_v-1\right).
$$

于是

$$
f_u=2\prod_{v\in son_u}(g_v+1)
+2\left(\prod_{v\in son_u}(g_v+1)-\sum_{v\in son_u}g_v-1\right).
$$

最后

$$
g_u=f_u+2\sum_{v\in son_u}g_v.
$$

现在考虑把这个树形 dp 拓展到图上，因此要先把图转换为树。

有两个选择：第一个是边双缩点，第二个是建立圆方树。然而我们发现缩点是很差的，因为缩完点之后一个点的状态还和这个点内部有关，实在没有办法刻画这个东西，因此考虑建立圆方树。

我们称一个点对点集 $T$ 是可达的，当这个点在点集 $T$ 的某两个点的简单路径上。

对于圆点，我们考虑定义 $f_u,g_u$，定义同上，但是略有不同，这一点后面再讲。

对于方点，我们考虑：这个方点被“选中”，当且仅当删去这个方点后，整棵树有超过一个部分里存在点；此时这个方点所有直接连接到的点都是可达的。

因此，考虑对方点定义 $f_{u,0/1/2}$，表示方点 $u$ 有 $0/1/\ge 2$ 棵子树中选择了点时，方案的权值和。则转移是平凡的。

但是存在一个问题：我们用 $g_v$ 转移到 $f_u$ 的时候，$g_v$ 里面其实已经乘过 $v$ 的贡献了，这样就没有办法描述这个方点的贡献。因此我们用 $\frac{g_v}{2}$ 贡献到 $f_u$，最后再对 $f_u$ 乘上 $2^{cnt}$ 即可，其中 $cnt$ 表示 $u$ 的儿子数量。

考虑 $f_u$ 的转移。为了让 $u$ 是可达的，则 $u$ 要么存在一个儿子方点被选中，要么存在至少两个儿子方点的子树里选了点，要么 $u$ 自己被选中。三种转移分别是：

- $u$ 自己被选中，权值是

  $$
  2\prod_{v\in son_u}(f_{v,1}+f_{v,2}+1).
  $$

- $u$ 存在一个儿子方点被选中，权值是

  $$
  2\sum_{v\in son_u}f_{v,2}.
  $$

- $u$ 存在至少两个儿子方点里面选了点，权值是

  $$
  2\left[\prod_{v\in son_u}(f_{v,1}+f_{v,2}+1)
  -\sum_{v\in son_u}(f_{v,1}+f_{v,2})-1\right].
  $$

现在考虑 $g_u$。转移到 $u$ 的儿子方点时，如果选了超过一个子树，那么这种情况应该在 $f_u$ 里已经被计算过了，因此

$$
g_u=f_u+2\sum_{v\in son_u}f_{v,1}.
$$

```c++
#include<bits/stdc++.h>
#define pii pair<int,int>
#define Name 838412064
#define raed(x) read(x)
#define Nxt puts("")
#define Spa putchar(32)
#define Pline puts("------------------------------")
namespace FastIO{
	int write_top,read_f,read_x;
	char read_char;
	int write_st[20];
	inline int read(int &a){
		read_char=getchar();
		read_f=1;
		a=0;
		while(!isdigit(read_char)){
			if(read_char=='-')read_f=-1;
			read_char=getchar();
		}
		while(isdigit(read_char)){
			a=(a<<1)+(a<<3)+(read_char^48);
			read_char=getchar();
		}
		return a=a*read_f;
	}
	inline int read(){
		read_char=getchar();
		read_f=1;
		read_x=0;
		while(!isdigit(read_char)){
			if(read_char=='-')read_f=-1;
			read_char=getchar();
		}
		while(isdigit(read_char)){
			read_x=(read_x<<1)+(read_x<<3)+(read_char^48);
			read_char=getchar();
		}
		return read_x*read_f;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		write_top=0;
		do{
		   write_st[++write_top]=x%10;
		   x/=10;
		}while(x);
		while(write_top)putchar(write_st[write_top--]+'0');
		return ;
	}
	inline void tomax(int &a,int b){
		if(a<b)a=b;
		return ;
	}
	inline void tomin(int &a,int b){
		if(a>b)a=b;
		return ;
	}
}
using namespace FastIO;
using namespace std;
const int N=1e6+5,mod=998244353,Inv2=499122177; 
int n,m;
vector<int>e[N];
int add(int x,int y){
	x+=y;
	return x>=mod?x-mod:x;
}
void toadd(int &x,int y){
	((x+=y)>=mod)&&(x-=mod);
}
int sub(int x,int y){
	x-=y;
	return x<0?x+mod:x;
}
void tosub(int &x,int y){
	((x-=y)<0)&&(x+=mod);
}
int mul(int x,int y){
	long long res=1ll*x*y;
	return res>=mod?res%mod:res; 
}
void tomul(int &x,int y){
	x=mul(x,y);
}
int binpow(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=mul(res,a);
		b>>=1;
		a=mul(a,a);
	}
	return res;
}
namespace Subtask1{
#define Min(x,y) (dep[x]<dep[y]?x:y)
int ans,cnt_dfn;
int dfn[N],dep[N],st[20][N],idx[N];
void dfs(int u,int fa){
	dfn[u]=++cnt_dfn;
	st[0][cnt_dfn]=fa;
	for(int v:e[u]){
		if(v==fa)continue;
		dep[v]=dep[u]+1;
		dfs(v,u);
	}
}
int LCA(int u,int v){
	if(u==v)return u;
	u=dfn[u],v=dfn[v];
	if(u>v)swap(u,v);
	int j=__lg(v-u);
	return Min(st[j][u+1],st[j][v-(1<<j)+1]);
}
int dist(int u,int v){
	return dep[u]+dep[v]-2*dep[LCA(u,v)];
}
bool cmp(const int &x,const int &y){
	return dfn[x]<dfn[y];
}
void solve(){
	dep[1]=1;
	dfs(1,0);
	for(int j=1;j<20;j++)
		for(int i=1;i+(1<<j)-1<=cnt_dfn;i++)
			st[j][i]=Min(st[j-1][i],st[j-1][i+(1<<j-1)]);
	ans=1;
	for(int st=1;st<(1<<n);st++){
		int now=0;
		for(int j=0;j<n;j++)
			if((st>>j)&1)idx[++now]=j+1;
		sort(idx+1,idx+now+1,cmp);
		int sum=0;
		for(int j=2;j<=now;j++)
			sum+=dist(idx[j-1],idx[j]);
		sum+=dist(idx[now],idx[1]);
		(sum/=2)+=1;
		ans=add(ans,binpow(2,sum));
	}
	write(ans),Nxt;
}
#undef Min
}
namespace Subtask2{
int ans;
int f[N],g[N];
void dfs(int u,int fa){
	int Mul=1,Sum=0;
	for(int v:e[u]){
		if(v==fa)continue;
		dfs(v,u);
		Mul=mul(Mul,g[v]+1);
		Sum=add(Sum,g[v]);
	}
	f[u]=add(mul(2,sub(Mul,add(Sum,1))),mul(2,Mul));
	g[u]=add(f[u],mul(2,Sum));
}
void solve(){
	
	dfs(1,0);
	
	ans=1;
	for(int i=1;i<=n;i++)
		ans=add(ans,f[i]);
	write(ans),Nxt;
}
}
namespace Subtask3{
int ans;

int cnt_dfn,cnt_dcc,top;
int dfn[N],low[N],st[N];
bool vis[N],flag[N];
vector<int>E[N<<1];
void Tarjan(int u){
	vis[u]=1;
	dfn[u]=low[u]=++cnt_dfn;
	st[++top]=u;
	for(int v:e[u]){
		if(!vis[v]){
			Tarjan(v);
			tomin(low[u],low[v]);
			if(low[v]>=dfn[u]){
				cnt_dcc++;
				do{
					E[cnt_dcc+n].push_back(st[top]);
				}while(st[top--]!=v);
				E[u].push_back(cnt_dcc+n);
			}
		}else tomin(low[u],dfn[v]);
	}
}

int f1[N<<1][3],f2[N<<1],g[N<<1],pw[N<<1];
void dfs(int u){
	if(u>n){
		for(int v:E[u])
			dfs(v);
		f1[u][0]=1;
		for(int v:E[u]){
			f1[0][0]=f1[u][0]; 
			f1[0][1]=f1[u][1]; 
			f1[0][2]=f1[u][2]; 

			toadd(f1[0][1],mul(f1[u][0],mul(g[v],Inv2))); 
			toadd(f1[0][2],mul(f1[u][1],mul(g[v],Inv2))); 
			toadd(f1[0][2],mul(f1[u][2],mul(g[v],Inv2))); 
			
			f1[u][0]=f1[0][0];
			f1[u][1]=f1[0][1];
			f1[u][2]=f1[0][2];
		}
		int pw=binpow(2,E[u].size());
		tomul(f1[u][0],pw);
		tomul(f1[u][1],pw);
		tomul(f1[u][2],pw);
	}else{
		for(int v:E[u])
			dfs(v);

		toadd(f2[u],2);

		int sum=0;
		for(int v:E[u])
			toadd(sum,f1[v][2]);
		toadd(f2[u],mul(2,sum));

		int val=1;
		for(int v:E[u])
			tomul(val,add(add(f1[v][1],f1[v][2]),1));
		tosub(val,1);
		for(int v:E[u])
			tosub(val,add(f1[v][1],f1[v][2]));
		toadd(f2[u],mul(2,val));

		val=1;
		for(int v:E[u])
			tomul(val,add(add(f1[v][1],f1[v][2]),1));
		tosub(val,1);
		toadd(f2[u],mul(2,val));
        
		toadd(g[u],f2[u]); 
		for(int v:E[u])
			toadd(g[u],mul(2,f1[v][1]));
		
		toadd(ans,f2[u]);
	}
}
void solve(){
	Tarjan(1);
	
	ans=1;
	dfs(1);
	write(ans),Nxt;
}
}
signed main(){
	read(n),read(m);
	for(int i=1,u,v;i<=m;i++){
		read(u),read(v);
		e[u].push_back(v);
		e[v].push_back(u);
	}

	if(m==n-1)Subtask2::solve();
	else Subtask3::solve();
}
```
