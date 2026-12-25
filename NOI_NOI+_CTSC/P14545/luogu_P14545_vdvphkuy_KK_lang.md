给出一种不用树剖的 $O(m \log m)$ 方法（虽然是经典 trick）。

求出原来的最小生成树。

对于所有非树边 $(u,v,w)$，与树上的链 $u \rightarrow v$ 组成一个环，这个环上应该剔除一条边，则它想作为最小生成树的边，最大边权为 $u \rightarrow v$ 的树边边权最大值，容易倍增维护。

对于所有树边，考虑一个“越过”这条边的非树边，如果这条边的边权比非树边大，则它会被非树边替代；换句话说，对于每一条非树边 $(u,v,w)$，链 $u \rightarrow v$ 的所有边的答案都对 $w$ 取 $\min$。

显然可以用树剖维护这个东西，但是我们可以用并查集维护。

离线，按边权从小到大排序，注意到被更小的边 checkmin 之后答案不会再更新了，所以可以暴力把 $u \rightarrow v$ 上的边都用并查集缩起来，从此不再更新答案。

$O(m \log m)$，瓶颈在排序。

**【code】**

```cpp
#include<bits/stdc++.h>
using namespace std;

const int nr = 1e5 + 10;
const int lr = 25;
const int mr = 4e5 + 10;
const int inf = 1e9;
int n, m, dep[nr], anc[nr][lr], mx[nr][lr], RES[mr], mn[nr], lg[nr];
struct elist { int u, v, w, id, type; friend bool operator < (const elist a, const elist b) { return a.w < b.w; } } e[mr];
struct edge { int v, w; }; vector<edge> adj[nr];
struct dsu
{
	int ft[nr];
	void init()
	{
		for (int i = 1; i <= n; i++) ft[i] = i;
	}
	int find(int x)
	{
		if (ft[x] == x) return x;
		return ft[x] = find(ft[x]);
	}
	void merge(int x, int y)
	{
		int fx = find(x), fy = find(y);
		if (fx == fy) return;
		ft[fx] = fy;
	}
} mst, tr; 

void kru()
{
	sort(e + 1, e + m + 1);
	int cnt = 0;
	for (int i = 1; i <= m; i++)
	{
		int u = e[i].u, v = e[i].v, w = e[i].w;
		if (mst.find(u) == mst.find(v)) continue;
		cnt++, e[i].type = 1, mst.merge(u, v);
		adj[u].push_back({v, w});
		adj[v].push_back({u, w});
		if (cnt == n - 1) break;
	}
}

void init(int x, int ft, int w)
{
	dep[x] = dep[ft] + 1;
	anc[x][0] = ft, mx[x][0] = w;
	for (int i = 1; i <= lg[dep[x]]; i++)
		anc[x][i] = anc[anc[x][i - 1]][i - 1],
		mx[x][i] = max(mx[x][i - 1], mx[anc[x][i - 1]][i - 1]);
	for (int i = 0; i < adj[x].size(); i++)
		if (adj[x][i].v != ft) init(adj[x][i].v, x, adj[x][i].w);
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

int solveMax(int x, int y)
{
	int l = lca(x, y);
	int res = 0;
	for (int i = lg[dep[x]]; i >= 0; i--)
		if (dep[anc[x][i]] >= dep[l]) res = max(res, mx[x][i]), x = anc[x][i];
	for (int i = lg[dep[y]]; i >= 0; i--)
		if (dep[anc[y][i]] >= dep[l]) res = max(res, mx[y][i]), y = anc[y][i];
	return res;
}

int search(int x, int l)
{
	for (int i = lg[dep[x]]; i >= 0; i--)
		if (dep[anc[x][i]] > dep[l]) x = anc[x][i];
	return x; 
}

void chkmin(int x, int y, int w)
{
	int l = lca(x, y), kx = search(x, l), ky = search(y, l);
	if (x != l)
	{
		x = tr.find(x);
		while (dep[x] >= dep[kx])
		{
			if (mn[x] == inf) mn[x] = w;
			tr.merge(x, kx);
			x = tr.find(anc[x][0]);
		}
	}
	if (y != l)
	{
		y = tr.find(y);
		while (dep[y] >= dep[ky])
		{
			if (mn[y] == inf) mn[y] = w;
			tr.merge(y, ky);
			y = tr.find(anc[y][0]);
		}
	}
}

int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	lg[0] = -1;
	for (int i = 1; i <= n; i++) lg[i] = lg[i >> 1] + 1;
	for (int i = 1; i <= m; i++)
	{
		int u, v, w;
		cin >> u >> v >> w;
		e[i] = {u, v, w, i, 0};
	}
	mst.init();
	kru();
	init(1, 0, 0);
	tr.init();
	for (int i = 1; i <= n; i++) mn[i] = inf;
	for (int i = 1; i <= m; i++)
		if (e[i].type == 0)	RES[e[i].id] = solveMax(e[i].u, e[i].v), chkmin(e[i].u, e[i].v, e[i].w);
	for (int i = 1; i <= m; i++)
		if (e[i].type == 1)
		{
			int down = dep[e[i].u] > dep[e[i].v] ? e[i].u : e[i].v;
			RES[e[i].id] = mn[down];
		}
	for (int i = 1; i <= m; i++) cout << RES[i] << '\n';
	return 0;
}

/*

7 7
1 2 1
2 3 1
3 4 1
3 5 1
4 5 1
4 6 1
5 7 1


*/


```
