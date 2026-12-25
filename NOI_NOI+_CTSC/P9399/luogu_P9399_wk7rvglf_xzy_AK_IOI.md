#### 思路分析
首先显然将操作离线，先把操作 2 的树给建了，再处理操作 1。 

看到两串数列进行奇怪的比对操作，可以想到类似字符串匹配的东西，这题 KMP 并不能很好的维护，考虑 Hash。Hash 类似于进制，而题目中维护的 $a_j+j=b_j$，我们将他拆成 $a_j$ 和 $j$ 两个数列，分别算出 Hash 值直接相加即可。

既然在树上操作，直接差分不太可行，考虑倍增维护，具体的：

设 $fa_{u,i}$ 为节点 $u$ 的 $2^i$ 倍祖先，$l_{u,i} $ 为从节点 $u$ 向上走走到 节点 $u$ 的 $2^i-1$ 级祖先所构成权值序列的 Hash 值，$r_{u,i} $ 为从节点 $u$ 的 $2^i$ 级祖先往下走走到节点 $i$ **的父节点**所构成权值序列的 Hash 值。

转移类似于倍增求 LCA 的转移，易得：

- $$fa_{u,i}=fa_{fa_{u,i-1},i-1}$$
- $$l_{u,i}=l_{u,i-1}\times b^{2^{i-1}}+l_{fa_{u,i-1},i-1}$$
- $$r_{u,i}=r_{u,i-1}+r_{fa_{u,i-1},i-1}\times b^{2^{i-1}}$$

其中 $b$ 为 Hash 的固定模数，数组的初始值如下：

- $$l_{u,i}=w_u$$
- $$r_{u,i}=w_{fa_{u,0}}$$


然后就比较好做了，注意到答案具有单调性，考虑二分，判断 $a$ 序列加上自然数序列的 Hash 值是否等于 $b$ 序列的 Hash 值，有一些实现细节。


时间复杂度为 $O (n \log^2 n)$。


#### 完整代码


```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define db long double
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ins insert
#define mes(a,b) memset(a,b,sizeof a)
const int N=2e6+10;
const int M=22;
const int inf=1e18;
const int base=131;
const int mod=1e9+7;
struct ques{
	int u1,v1,u2,v2;
};
int n,m,op,a,b,c,d;
int u1,v1,u2,v2,lca1,lca2;
int w[N];
int _pow[N];
int init[N];
int fa[N][M];
int dep[N];
int l[N][M],r[N][M];
vector<ques>v;
vector<int>T[N];
void dfs(int u,int p){
	fa[u][0]=p;
	dep[u]=dep[p]+1;
	l[u][0]=w[u];
	r[u][0]=w[p];
	F(i,1,20){
		fa[u][i]=fa[fa[u][i-1]][i-1];
		l[u][i]=l[u][i-1]*_pow[(1<<(i-1))]+l[fa[u][i-1]][i-1];
		l[u][i]%=mod;
		r[u][i]=r[fa[u][i-1]][i-1]*_pow[(1<<(i-1))]+r[u][i-1];
		r[u][i]%=mod;
	}
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i];
		if (v==p) continue;
		dfs(v,u);
	}
}
int LCA(int x,int y){
	if (x==y) return x;
	if (dep[y]>dep[x]) swap(x,y);
	int delta=dep[x]-dep[y];
	R(i,20,0){
		if (delta>=(1<<i)){
			x=fa[x][i];
			delta-=(1<<i);
		}
	}
	if (x==y) return x;
	R(i,20,0){
		if (fa[x][i]!=fa[y][i]){
			x=fa[x][i];
			y=fa[y][i];
		}
	}
	return fa[x][0];
}
int get(int x,int k){
	R(i,20,0){
		if (k>=(1<<i)) x=fa[x][i],k-=(1<<i);
	}
	return x;
}
bool check(int mid){
	int ans1=0,ans2=0;
	if (mid>=dep[u1]-dep[lca1]){
		int delta=dep[u1]-dep[lca1];
		int x=u1;
		R(i,20,0){
			if (delta>=(1<<i)){
				ans1=ans1*_pow[(1<<i)]+l[x][i];
				x=fa[x][i];
				ans1%=mod;
				delta-=(1<<i);
			}
		}
		delta=mid-(dep[u1]-dep[lca1]);
		int po=dep[v1]-dep[lca1];
		bool k=0;
		if (delta>po) delta--,k=1;
		R(i,20,0){
			if (delta>=(1<<i)){
				x=get(v1,po-(1<<i));
				ans1=ans1*_pow[(1<<i)]+r[x][i];
				po-=(1<<i);
				delta-=(1<<i);
				ans1%=mod;
			}
		}
		if (k) ans1=ans1*base+w[v1],ans1%=mod;
	}
	else{
		int delta=mid;
		int x=u1;
		R(i,20,0){
			if (delta>=(1<<i)){
				ans1=ans1*_pow[(1<<i)]+l[x][i];
				x=fa[x][i];
				ans1%=mod;
				delta-=(1<<i);
			}
		}
	}
	if (mid>=dep[u2]-dep[lca2]){
		int delta=dep[u2]-dep[lca2];
		int x=u2;
		R(i,20,0){
			if (delta>=(1<<i)){
				ans2=ans2*_pow[(1<<i)]+l[x][i];
				x=fa[x][i];
				ans2%=mod;
				delta-=(1<<i);
			}
		}
		delta=mid-(dep[u2]-dep[lca2]);
		int po=dep[v2]-dep[lca2];
		bool k=0;
		if (delta>po) delta--,k=1;
		R(i,20,0){
			if (delta>=(1<<i)){
				x=get(v2,po-(1<<i));
				po-=(1<<i);
				ans2=ans2*_pow[(1<<i)]+r[x][i];
				delta-=(1<<i);
				ans2%=mod;
			}
		}
		if (k) ans2=ans2*base+w[v2],ans2%=mod;
	}
	else{
		int delta=mid;
		int x=u2;
		R(i,20,0){
			if (delta>=(1<<i)){
				ans2=ans2*_pow[(1<<i)]+l[x][i];
				x=fa[x][i];
				ans2%=mod;
				delta-=(1<<i);
			}
		}
	}
	return (ans1+init[mid])%mod==ans2;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	_pow[0]=1;
	F(i,1,N-7) _pow[i]=_pow[i-1]*base%mod;
	F(i,1,N-7) init[i]=init[i-1]*base+i,init[i]%=mod;
	cin>>n>>m>>a;
	F(i,1,n) cin>>w[i];
	F(i,1,n-1){
		cin>>a>>b;
		T[a].pu(b);
		T[b].pu(a);
	}
	F(i,1,m){
		cin>>op;
		if (op==1){
			cin>>a>>b>>c>>d;
			v.pu({a,b,c,d});
		}
		else cin>>a>>b,n++,T[n].pu(a),T[a].pu(n),w[n]=b;
	}
	dfs(1,0);
	F(i,0,(int)v.size()-1){
		u1=v[i].u1,v1=v[i].v1,u2=v[i].u2,v2=v[i].v2;
		lca1=LCA(u1,v1),lca2=LCA(u2,v2);
		int l=-1,r=min(dep[u1]+dep[v1]-2*dep[lca1],dep[u2]+dep[v2]-2*dep[lca2])+2,mid;
		while (l+1!=r){
			mid=(l+r)>>1;
			if (check(mid)) l=mid;
			else r=mid;
		}
		cout<<l<<'\n';
	}
	return 0;
}
```
