先边双缩点，注意到每个边双只可能恰好对应一个非环节点扩展出的环，或者基环树上那个环上的全部节点扩展出来的导出子图。

判定每个边双是哪种比较容易，看看边双内部点数是否等于边数就行了。

考虑如何处理基环树的环。我们只需要知道每个点在原基环树的环上对应的点就行了。

对所有度数为 $2$ 的点，把它的两个相邻节点缩起来。这时候会剩下一个环，就是原来的基环树了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e6 + 5;

int n, m, dfn[N], low[N], idx, tot = 1, cnt, bel[N], ecnt[N];
int idr, ptr[N], d[N], ptd[N], fa[N], siz[N], head[N], u, v;
bool cut[N << 1], vis[N];
vector<int> g[N];
vector<pair<int, int> > ans;

inline int find(int x)
{
	return (x == fa[x] ? x : fa[x] = find(fa[x]));
}

void merge(int x, int y)
{
	x = find(x), y = find(y);
	if(x == y) return;
	if(siz[x] < siz[y]) swap(x, y);
	siz[x] += siz[y], fa[y] = x;
	return;
}

struct edge
{
	int to, nxt;
} e[N << 1];

void addedge(int u, int v)
{
	e[++tot] = {v, head[u]};
	head[u] = tot, cut[tot] = 0;
}

void tarjan(int u, int fa)
{
	dfn[u] = low[u] = ++idx;
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if(!dfn[v])
		{
			tarjan(v, u);
			low[u] = min(low[u], low[v]);
			if(low[v] > dfn[u]) cut[i] = cut[i ^ 1] = 1;
		}
		else if(v != fa) low[u] = min(low[u], dfn[v]);
	}
	return;
}

void dfs(int u, int id)
{
	g[id].push_back(u), bel[u] = id, vis[u] = 1;
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if(!cut[i] && !vis[v]) dfs(v, id);
	}
	return;
}

void solve()
{
	cin >> n >> m;
	for(int i = 1; i <= m; i++)
	{
		cin >> u >> v;
		addedge(u, v), addedge(v, u);
	}
	for(int i = 1; i <= n; i++)
		if(!dfn[i]) tarjan(i, 0);
	for(int i = 1; i <= n; i++)
		if(!vis[i]) dfs(i, ++cnt);
	for(int u = 1; u <= n; u++)
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if(bel[u] == bel[v] && u < v)
			ecnt[bel[u]]++, d[u]++, d[v]++;
	}
	
	for(int i = 1; i <= n; i++) fa[i] = i, siz[i] = 1;
	for(int i = 1; i <= cnt; i++)
	{
		if(ecnt[i] != (int) g[i].size())
		{
			for(auto p : g[i])
			{
				if(d[p] == 2)
				{
					for(int j = head[p]; j; j = e[j].nxt)
						merge(p, e[j].to);
				}
			}
			for(auto p : g[i])
				if(p == find(p)) ptd[p] = ++idr;
			break;
		}
	}
				
	for(int i = 1; i <= cnt; i++)
		if(ecnt[i] == (int) g[i].size()) ptr[i] = ++idr;
		
	
	for(int u = 1; u <= n; u++)
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if(!ptr[bel[u]] && !ptr[bel[v]] && find(u) != find(v) && ptd[find(u)] < ptd[find(v)])
			ans.push_back({ptd[find(u)], ptd[find(v)]});
	}
	for(int u = 1; u <= n; u++)
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if(!ptr[bel[u]] && ptr[bel[v]])
			ans.push_back({ptd[find(u)], ptr[bel[v]]});
	}
	
	for(int u = 1; u <= n; u++)
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to;
		if(ptr[bel[u]] && ptr[bel[v]] && bel[u] != bel[v] && ptr[bel[u]] < ptr[bel[v]])
			ans.push_back({ptr[bel[u]], ptr[bel[v]]});
	}

	cout << ans.size() << '\n';
	for(auto p : ans) cout << p.first << ' ' << p.second << '\n';

	ans.clear();
	for(int i = 1; i <= cnt; i++)
		ecnt[i] = 0, g[i].clear(), ptr[i] = 0;
	for(int i = 1; i <= n; i++)
		head[i] = dfn[i] = low[i] = d[i] = ptd[i] = bel[i] = vis[i] = 0;
	idx = 0, tot = 1, cnt = 0, idr = 0;
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
