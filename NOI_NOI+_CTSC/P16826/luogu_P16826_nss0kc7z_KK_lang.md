模拟赛搬这个？？

**【sol】**

注意以下事实：

- 没有被重建的点始终构成连通块

- 新树上两点间距离始终大于等于原树上距离

第二点是因为，如果 $s\rightarrow t$ 不在同一个被重建的连通块中，那么重建的边可以替代原来的边，距离不变；如果 $s\rightarrow t$ 都被 $v$ 重建，则相当于在原树上钦定途径点 $v$，此时距离不会变小。

所以如果 $s$ 没有被重建，答案就和原树一样，维护原树直径两端点即可；如果 $s$ 被重建了，那么答案先对原树答案取 $\max$，再做被 $v$ 重建的连通块里的 $s\rightarrow v\rightarrow t$ 的答案，直接维护以 $v$ 为根的菊花里的最大和次大距离即可。

实现上，只需要维护一个带权并查集，维护重建连通块的 top 以及连通块里的最远和次远即可，不知道为什么难写。

合并直接暴力合并，每个点只会被合并一次，复杂度 $O(n\alpha\log n)$，如果写 $O(1)$ 求 LCA 可以做到 $O(n\log n)$。

**【code】**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int nr = 5e5 + 10;
const int lr = 23;
int lg[nr], n, q, dtot, dfn[nr], nfd[nr], sz[nr], dep[nr], dis[nr], tmp[nr], anc[nr][lr], L, R, far[nr];
vector<pair<int, int> > adj[nr];

void init(int x, int ft)
{
	dep[x] = dep[ft] + 1, anc[x][0] = ft;
	dfn[x] = ++dtot, nfd[dtot] = x, sz[x] = 1;
	for (int i = 1; i <= lg[dep[x]]; i++)
		anc[x][i] = anc[anc[x][i - 1]][i - 1];
	for (int i = 0; i < adj[x].size(); i++)
	{
		int v = adj[x][i].first, w = adj[x][i].second;
		if (v == ft) continue;
		dis[v] = dis[x] + w;
		init(v, x);
		sz[x] += sz[v];
	}
}

int lca(int x, int y)
{
	if (dep[x] < dep[y]) swap(x, y);
	for (int i = lg[dep[x]]; i >= 0; i--)
		if (dep[anc[x][i]] >= dep[y]) x = anc[x][i];
	if (x == y) return x;
	for (int i = lg[dep[x]]; i >= 0; i--)
		if (anc[x][i] != anc[y][i]) x = anc[x][i], y = anc[y][i];
	return anc[x][0];
}

int dist(int x, int y)
{
	if (!x || !y) return 0;
	return dis[x] + dis[y] - 2 * dis[lca(x, y)];
}

void dfs(int x, int ft)
{
	for (int i = 0; i < adj[x].size(); i++)
	{
		int v = adj[x][i].first, w = adj[x][i].second;
		if (v == ft) continue;
		tmp[v] = tmp[x] + w;
		dfs(v, x); 
	}
}

void calc(int &mx1, int &mx2, int top, int x)
{
	if (dist(x, top) >= dist(mx1, top)) mx2 = mx1, mx1 = x;
	else if (dist(x, top) >= dist(mx2, top)) mx2 = x;
}

struct DSU
{
	int mx1[nr], mx2[nr], ft[nr];
	void build() { for (int i = 1; i <= n; i++) ft[i] = i, mx1[i] = i, mx2[i] = 0; }
	int find(int x) { return ft[x] == x ? x : ft[x] = find(ft[x]); }
	void merge(int x, int y, int w)
	{
		int fx = find(x), fy = find(y);
		if (fx == fy) return;
		ft[fx] = fy;
		calc(mx1[fy], mx2[fy], fy, mx1[fx]);
		calc(mx1[fy], mx2[fy], fy, mx2[fx]);
	}
} dsu;

int find(int x, int y)
{
	if (!(dfn[y] <= dfn[x] && dfn[x] <= dfn[y] + sz[y] - 1)) return anc[y][0];
	for (int i = 0; i < adj[y].size(); i++)
	{
		int v = adj[y][i].first;
		if (v == anc[y][0]) continue;
		if (dfn[v] <= dfn[x] && dfn[x] <= dfn[v] + sz[v] - 1) return v;
	}
}

void merge(int x, int ft)
{
	if (dsu.find(x) != x) return;
	for (int i = 0; i < adj[x].size(); i++)
	{
		int v = adj[x][i].first;
		if (v == ft) continue;
		if (dsu.find(x) == x) merge(v, x);
	}
	for (int i = 0; i < adj[x].size(); i++)
	{
		int v = adj[x][i].first, w = adj[x][i].second;
		if (v == ft) continue;
		if (dsu.find(x) == x) dsu.merge(v, x, w);
	}
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	lg[0] = -1;
	for (int i = 1; i < nr; i++) lg[i] = lg[i >> 1] + 1; 
	cin >> n;
	for (int i = 1; i < n; i++)
	{
		int u, v, w; cin >> u >> v >> w;
		adj[u].push_back(make_pair(v, w));
		adj[v].push_back(make_pair(u, w)); 
	}
	init(1, 0);
	tmp[1] = 0, dfs(1, 0); for (int i = 1; i <= n; i++) if (tmp[i] > tmp[L]) L = i;
	tmp[L] = 0, dfs(L, 0); for (int i = 1; i <= n; i++) if (tmp[i] > tmp[R]) R = i;
	for (int i = 1; i <= n; i++) far[i] = max(dist(i, L), dist(i, R));
	dsu.build(); 
	cin >> q;
	for (int i = 1; i <= q; i++)
	{
		int op; cin >> op;
		if (op == 1)
		{
			int u, v; cin >> u >> v;
			merge(v, find(u, v));
		}
		if (op == 2)
		{
			int x; cin >> x;
			int res = far[x], top = dsu.find(x);
			if (top != x)
			{
				int len = dist(x, top), mx1 = dsu.mx1[top], mx2 = dsu.mx2[top]; 
				res = max(res, len + (x == mx1 ? dist(mx2, top) : dist(mx1, top)));
			}
			cout << res << '\n';
		}
	}
	return 0;
}

```
