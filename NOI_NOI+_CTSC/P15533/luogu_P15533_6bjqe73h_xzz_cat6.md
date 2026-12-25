首先，我们将开朗型当成白点，内向型当成黑点。注意到以下性质：

- 一个极大的白连通块不会与另一个极大的白连通块有边，因为两个连通块之间必会有一个黑点，则 $b$ 一定为内向型。
- 无论哪一天，两点的最短路径可以只经过树上在两点简单路径上的边，证明显然。
- 最多只会有 $\log n$ 个有效天数，因为一个极大的白连通块在这么多天之后必然会两两之间有边。

于是我们可以用树上差分求出第 $k$ 天一个点到某个黑点祖先的最短路。具体的，记录 $f_{k,i}$ 表示第 $k$ 天这个点到深度最小的黑点的最短路，$lst_i$ 表示一个点在树上深度最大的黑点祖先（不包括自己）。则 $f_{k,i}=f_{k,lst_i}+dis_k(i,lst_i)$ 其中 $dis$ 是好计算的。要计算一个点到某个黑点祖先的最短路，只需用 $f$ 做差即可。

处理询问时，假设询问两点为 $u$ 与 $v$，设 $l$ 为两点的 lca。找到 $u$ 的祖先中深度最小的比 $l$ 深度大的黑点，记作 $x$，找到 $v$ 的记作 $y$，则将路径拆分为 $[u,x][x,y][y,v]$ 三段，其中 $[u,x][y,v]$ 两段用上文的差分数组算，剩下一段直接算是好算的，求 $x$ 与 $y$ 用倍增做，本题就做完了，复杂度 $O(n\log n)$。



::::info[Code]
```cpp
#include<bits/stdc++.h>
#define P array<int,2>
#define P3 array<int,3>
#define P4 array<int,4>
#define P5 array<int,5>
#define ll long long
#define ull unsigned long long
#define mod 998244353
#define N 100005
#define inf 0x3f3f3f3f
#define Lb lower_bound
#define Ub upper_bound
using namespace std;
namespace xzz{
int add(int x,int y){return (x+y>=mod?x+y-mod:x+y);}
int del(int x,int y){return (x-y<0?x-y+mod:x-y);}
void pls(int &x,int y){x=add(x,y);}
void sub(int &x,int y){x=del(x,y);}
void chkmax(int &x,int y){x=max(x,y);}
void chkmin(int &x,int y){x=min(x,y);}
void chkmax(ll &x,ll y){x=max(x,y);}
void chkmin(ll &x,ll y){x=min(x,y);}
bool CHK(ll x,ll l,ll r){return l<=x&&x<=r;}
void IO(){ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);}
void DB(int x){cout<<fixed<<setprecision(x);}
bool beg;
int n,q,a[N],dep[N],lst[N],st[21][N],sum[21][N],c[21][N],dfn[N],cnt,st2[21][N];
int get(int x,int y){return (dep[x]<dep[y]?x:y);}
int lca(int x,int y){
	if(x==y)	return x;
	if((x=dfn[x])>(y=dfn[y]))	swap(x,y);
	int t=__lg(y-x++);
	return get(st2[t][x],st2[t][y-(1<]);
}
string s;
vector<int> e[N];
void dfs(int u,int f){
	dep[u]=dep[f]+1,st[0][u]=lst[u],dfn[u]=++cnt,st2[0][dfn[u]]=f;
	if(lst[u]){
		for(int i=1;i<=20;i++){
			if(a[u]&&dep[u]-dep[lst[u]]==1)	sum[i][u]=sum[i][lst[u]]+1;
			else	sum[i][u]=sum[i][lst[u]]+max(c[i][dep[u]-dep[lst[u]]],1+a[u]);
		}
	}
	for(auto v:e[u]){
		if(v==f)	continue;
		if(a[u])	lst[v]=u;
		else	lst[v]=lst[u];
		dfs(v,u);
	}
}
bool ed;
void main(){
	IO(),cerr<<(&beg-&ed)/1048576.0<<'\n';
	cin>>n>>q>>s,s=" "+s;
	for(int i=1;i<=n;i++)	a[i]=(s[i]=='I');
	for(int k=1;k<=20;k++){
		c[k][1]=1;
		for(int i=2;i<=n;i++)	c[k][i]=c[k][i-1]+((i-1)%(1<<k)==0);
	}
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		e[u].push_back(v),e[v].push_back(u);
	}
	dfs(1,0);
	for(int i=1;i<=20;i++){
		for(int j=1;j<=n;j++){
			st[i][j]=st[i-1][st[i-1][j]];
		}
	}
	for(int i=1;i<=20;i++){
		for(int j=1;j+(1<<i)-1<=n;j++){
			st2[i][j]=get(st2[i-1][j],st2[i-1][j+(1<]);
		}
	}
	while(q--){
		int u,v,lim,l,x,y;
		cin>>u>>v>>lim,lim=min(lim,20),l=lca(u,v),x=u,y=v;
		if(u==v){cout<<1<<'\n';continue;}
		for(int t=20;t>=0;t--){
			if(dep[st[t][x]]>=dep[l])	x=st[t][x];
			if(dep[st[t][y]]>=dep[l])	y=st[t][y];
		}
		int ans=inf;
		for(int k=1;k<=lim;k++){
			int res=sum[k][u]-sum[k][x]+sum[k][v]-sum[k][y];
			if(x==y){ans=min(ans,res+k);continue;}
			if(x==u&&a[u]==0||y==v&&a[v]==0)	res+=c[k][dep[x]-dep[l]+dep[y]-dep[l]];
			else	res+=max(c[k][dep[x]-dep[l]+dep[y]-dep[l]],2);
			ans=min(ans,res+k);
		}
		cout<<ans<<'\n';
	}
}
}signed main(){xzz::main();}
```
::::
