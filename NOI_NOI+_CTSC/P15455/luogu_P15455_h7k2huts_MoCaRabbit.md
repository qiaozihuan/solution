超短的解法，不用 Kruskal 重构树。

这个题面是 Prim 算法求最小生成树的过程。

因为边权互不相同，所以最小生成树唯一，那么可以跑 Kruskal 求最小生成树了。

考虑刻画 $D_{s,i}$，设 $i$ 到 $s$ 路径上的最大边权为 $w$。

那么 $D_{s,i}$ 就等于在最小生成树到 $s$ 到 $i$ 这条路径的路径上的最大边权 $<w$ 的点的数量（包括 $s$ 到 $i$ 的路径的点）减去 $1$。

减去的那个 $1$ 可以理解成树的边数等于点数减 $1$，可以看作不用把点 $i$ 算进答案。

继续考虑最小生成树合并的过程。

设此时 $u$ 所在连通块为 $S_u$，$v$ 所在连通块为 $S_v$。

继续在整个最小生成树中断掉 $u$ 到 $v$ 这条边后设 $u$ 所在连通块为 $T_u$，设 $v$ 所在连通块为 $T_v$。

考虑边 $u$ 到 $v$ 作为 $i$ 到 $s$ 路径上的最大边权 $w$ 的贡献。

那我们可以考虑 $T_v$ 里的每个数作为 $s$ 对 $S_u$ 里的每个点的贡献。

那么你会发现 $S_v$ 里的每个点都可以对 $D_{s,i}$ 产生贡献，所以 $S_u$ 里每个点的答案都要加上 $|S_v|\times |T_v|$。

剩下的那就是一个集合整体加，合并两个集合的问题了，可以使用对一个集合整体打加法 tag 加上启发式合并来解决这个问题。

代码只有不到 40 行，非常短，时间复杂度 $O((n+m)\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,q,fa[300010],add[300010],siz[300010],ans[300010],f[300010];
vector<int>T[300010],E[300010];
struct node{int u,v,w;}e[600010];
inline bool operator < (node x,node y){return x.w<y.w;}
inline void dfs(int x,int fa){
	siz[x]=1,f[x]=fa;
	for(int i=0;i<E[x].size();i++) if(E[x][i]!=fa) dfs(E[x][i],x),siz[x]+=siz[E[x][i]];
}
inline int find(int x){return x==fa[x] ? x : fa[x]=find(fa[x]);}
signed main() {
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++) cin>>e[i].u>>e[i].v>>e[i].w;
	sort(e+1,e+m+1);
	for(int i=1;i<=m;i++){
		if(find(e[i].u)==find(e[i].v)) continue;
		E[e[i].u].push_back(e[i].v),E[e[i].v].push_back(e[i].u),fa[find(e[i].u)]=find(e[i].v);
	}
	dfs(1,0);
	for(int i=1;i<=n;i++) fa[i]=i,T[i].push_back(i);
	for(int i=1;i<=m;i++){
		if(find(e[i].u)==find(e[i].v)) continue;
		int u=find(e[i].u),v=find(e[i].v);
		add[u]+=T[v].size()*(e[i].v==f[e[i].u] ? n-siz[e[i].u] : siz[e[i].v]);
		add[v]+=T[u].size()*(e[i].v==f[e[i].u] ? siz[e[i].u] : n-siz[e[i].v]);
		if(T[v].size()<T[u].size()) swap(u,v);
		while(!T[u].empty()) ans[T[u].back()]+=add[u]-add[v],T[v].push_back(T[u].back()),T[u].pop_back();
		fa[u]=v;
	}
	while(q--){
		int x;
		cin>>x;
		cout<<ans[x]+add[find(x)]<<"\n";
	}
	return 0;
}
```
