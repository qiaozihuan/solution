## 思路流程
::::info[Hint]
先考虑一个弱化版，如果是一个序列，每次计划是一个区间该怎么做？  
显然可以 DP，从左往右依次枚举，定义 $f_i$ 为前 $i$ 个数的答案，则对于一个计划 $j$ 到 $i(j\le i)$，$f_i=\max(f_i,f_j-1+c)$，同时还有简单的 $f_i=\max(f_i,f_{i-1})$。  
思考，这个做法该如何扩展到树上情况？  
::::  
::::info[正解]
把计划拍到 $\operatorname{lca}(A_i,B_i)$ 上进行树上 DP，对于每个点 $p$，先考虑 $p$ 到 $A_i$ 这一侧的链，我们要让链上每一个点都不能选。似乎不好维护，但是这个东西是可加的。所以状态转移好列，但我们需要查询链上信息，而我们不想写树剖。但是单点修、链加，所以可以拍成子树修改、单点查，容易维护。  
然后就做完了。~~哪有蓝~~。复杂度 $O((n+m)\log n)$。  
::::
## 代码实现
::::info[here]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define mkp make_pair
#define pii pair<int,int>
#define fi first
#define sc second
#define debug(i) cout<<"Debug_MKS "<<i<<' '
const int N=2e5+10;
int tot,head[N],to[N],nxt[N],fa[21][N],dep[N];
int n,m,f[N],g[N],c[N],dfn[N],siz[N];
vector< pair<pii,int> >pl[N];
inline void upt(int p,int v){for(;p<=n;p+=p&-p) c[p]+=v;}
inline int que(int p){int ans=0;for(;p;p-=p&-p) ans+=c[p];return ans;}
inline void add(int a,int b){tot++;nxt[tot]=head[a];head[a]=tot;to[tot]=b;}
void dfs(int p,int fat)
{
	siz[p]=1;dfn[p]=++dfn[0];
	fa[0][p]=fat;dep[p]=dep[fat]+1;
	for(int i=head[p];i;i=nxt[i])
	{
		int t=to[i];
		if(t==fat) continue;
		dfs(t,p);siz[p]+=siz[t];
	}
}
inline int lca(int u,int v)
{
	if(dep[u]<dep[v]) swap(u,v);
	for(int i=18;i>=0;i--) if(dep[fa[i][u]]>=dep[v]) u=fa[i][u];
	if(u==v) return u;
	for(int i=18;i>=0;i--) if(fa[i][u]!=fa[i][v]) u=fa[i][u],v=fa[i][v];
	return fa[0][u];
}
void dp(int p,int fat)
{
	for(int i=head[p];i;i=nxt[i])
	{
		int t=to[i];
		if(t==fat) continue;
		dp(t,p);g[p]+=f[t];f[p]+=f[t];
	}
	for(int i=0;i<pl[p].size();i++)
	{
		int a=pl[p][i].fi.fi,b=pl[p][i].fi.sc,c=pl[p][i].sc;
		int v=que(dfn[a])+que(dfn[b])+g[p];
		f[p]=max(f[p],v+c);
	}
	upt(dfn[p],g[p]-f[p]),upt(dfn[p]+siz[p],f[p]-g[p]);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1,u,v;i<n;i++) cin>>u>>v,add(u,v),add(v,u);
	dfs(1,0);
	for(int i=1;i<=18;i++) for(int j=1;j<=n;j++) fa[i][j]=fa[i-1][fa[i-1][j]];
	cin>>m;
	for(int i=1,a,b,c;i<=m;i++) cin>>a>>b>>c,pl[lca(a,b)].push_back(mkp(mkp(a,b),c));
	dp(1,0);
	cout<<f[1];
 }

```

::::
