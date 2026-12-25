[Problem Link](https://www.luogu.com.cn/problem/P11038)

**题目大意**

> 给定 $n$ 个点的有根带权树，对于 $k=0\sim n-1$，求出：每个节点可以选择 $\le k$ 条出边，将其边权变成 $0$，此时最小的最大深度。
>
> 数据范围：$n\le 2\times 10^5$。

**思路分析**

容易想到简单贪心，每次把最深的 $k$ 个儿子边权清零。

$f_u$ 表示 $u$ 子树的答案且 $v\in\mathrm{son}(u)$，那么 $f_u\gets \max f_v$ 并且用第 $k+1$ 大的 $f_v+w(u,v)$ 更新 $f_u$。

注意到如果一个点的度数 $\le k$，那么 $f_u\gets \max f_v$，这是简单的，因此我们实际上只要保留度数 $>k$ 的点，并在他们构成的虚树上 dp 即可。

容易发现一个点只会出现 $\mathrm{deg}(u)$ 次，因此总的出现次数为均摊 $\mathcal O(n)$，虚树大小之和也是均摊 $\mathcal O(n)$
。

但是对于一个度数 $\ge k$ 的点，他不在虚树上的儿子 $v$ 也是有贡献的，虽然 $f_v=0$，但我们要考虑 $w(u,v)$ 的贡献。

用平衡树维护 $u$ 的所有出边，如果 $v$ 是 $u$ 虚树上的儿子，那么在平衡树上暴力更新 $v$ 所在子树对应的权值，这部分同样是均摊 $\mathcal O(n)$ 次的，最后查询第 $k+1$ 大并还原即可。

时间复杂度 $\mathcal O(n\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#define ll long long
using namespace std;
using namespace __gnu_pbds;
const int MAXN=2e5+5;
tree <array<ll,2>,null_type,greater<array<ll,2>>,rb_tree_tag,tree_order_statistics_node_update> Q[MAXN];
struct Edge { int v,w; };
vector <Edge> G[MAXN],T[MAXN];
int n,deg[MAXN],dfn[MAXN],dcnt,st[MAXN][20],val[MAXN];
int dep[MAXN],up[MAXN][20];
void dfs0(int u,int fz) {
	dep[u]=dep[fz]+1,dfn[u]=++dcnt,st[dcnt][0]=up[u][0]=fz;
	for(int k=1;k<20;++k) up[u][k]=up[up[u][k-1]][k-1];
	for(auto e:G[u]) if(e.v^fz) {
		Q[u].insert({e.w,e.v}),val[e.v]=e.w,dfs0(e.v,u),++deg[u];
	}
}
int gs(int x,int r) {
	for(int k=19;~k;--k) if(dep[up[x][k]]>dep[r]) x=up[x][k];
	return x;
}
int bit(int x) { return 1<<x; }
int cmp(int x,int y) { return dfn[x]<dfn[y]?x:y; }
int LCA(int x,int y) {
	if(x==y) return x;
	int l=min(dfn[x],dfn[y])+1,r=max(dfn[x],dfn[y]),k=__lg(r-l+1);
	return cmp(st[l][k],st[r-bit(k)+1][k]);
}
ll f[MAXN];
void dfs1(int u,int k) {
	f[u]=0;
	for(auto e:T[u]) dfs1(e.v,k),f[u]=max(f[u],f[e.v]);
	if(deg[u]<=k) return ;
	for(auto e:T[u]) Q[u].erase({val[e.w],e.w}),Q[u].insert({f[e.v]+val[e.w],e.w});
	f[u]=max(f[u],(*Q[u].find_by_order(k))[0]);
	for(auto e:T[u]) Q[u].erase({f[e.v]+val[e.w],e.w}),Q[u].insert({val[e.w],e.w});
}
void solve(vector<int>&id,int k) {
	sort(id.begin(),id.end(),[&](int x,int y){ return dfn[x]<dfn[y]; });
	for(int i=1,m=id.size();i<m;++i) id.push_back(LCA(id[i-1],id[i]));
	sort(id.begin(),id.end(),[&](int x,int y){ return dfn[x]<dfn[y]; });
	id.erase(unique(id.begin(),id.end()),id.end());
	for(int i=1,m=id.size();i<m;++i) {
		int x=LCA(id[i-1],id[i]);
		T[x].push_back({id[i],gs(id[i],x)});
	}
	dfs1(1,k);
	for(int u:id) T[u].clear();
}
vector <int> id[MAXN];
signed main() {
	scanf("%d",&n);
	for(int i=1,u,v,w;i<n;++i) {
		scanf("%d%d%d",&u,&v,&w);
		G[u].push_back({v,w}),G[v].push_back({u,w});
	}
	dfs0(1,0);
	for(int k=1;k<20;++k) for(int i=1;i+bit(k)-1<=n;++i) st[i][k]=cmp(st[i][k-1],st[i+bit(k-1)][k-1]);
	for(int i=0;i<n;++i) id[i].push_back(1);
	for(int u=2;u<=n;++u) for(int i=0;i<deg[u];++i) id[i].push_back(u);
	for(int i=0;i<n;++i) solve(id[i],i),printf("%lld ",f[1]);
	puts("");
	return 0;
}
```
