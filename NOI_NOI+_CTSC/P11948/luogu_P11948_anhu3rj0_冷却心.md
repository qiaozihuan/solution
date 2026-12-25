发现环一定同色，所以同一个边双内部同色，于是把图缩成树。手玩可以发现，一个度数大于等于 $3$ 的点中至多有两条出边连向的点和当前点不同色，所以最终缩掉极大同色块之后得到的是一条链。最大化不同色对数，转换为最小化同色对数，问题变成我们在树上找一条链，链上每个点管辖的同色连通块是整棵树切掉链上和该点相连的两条边后剩下的连通块，设为 $s_u$，那么路径 $p$ 的权值是 $(n^2 - \sum_{u \in p} s_u^2)/2$，要求找到权值最大的路径的权值。

树上找一条链最大化权值，看起来就很像直径，沿用两次 dfs 的做法。任取一个点 $u$，跑出以 $u$ 开始的路径的权值最大路径 $(u,s)$，然后跑出以 $s$ 开头的权值最大路径 $(s,t)$，我声称 $(s,t)$ 就是权值最大的路径之一。感性理解一下，由于任意两条路径拼接在一起得到的新权值不降，并且任意一条路径往末尾加入一个点，路径权值不减，于是可以使用两次 dfs 贪心是对的。

时间复杂度 $\mathcal O(n)$。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 1e6 + 10;
int n, m;
struct Edge { int v, nxt; } e[N * 5]; int h[N], etot = 1;
void adde(int u, int v) { e[++ etot] = {v, h[u]}; h[u] = etot; }
int dfn[N], low[N], dfncnt; bool vis[N]; bool tag[N * 5];
void Tarjan(int u, int f) {
	dfn[u] = low[u] = ++ dfncnt;
	for (int i = h[u]; i; i = e[i].nxt) if (i != f) {
		int v = e[i].v;
		if (!dfn[v]) {
			Tarjan(v, i ^ 1), low[u] = min(low[u], low[v]);
			if (low[v] > dfn[u]) tag[i] = tag[i ^ 1] = 1;
		} else low[u] = min(low[u], dfn[v]);
	} return ;
}
vector<int> ECC[N]; int tot, bel[N];
void DFS(int u, int idx) {
	ECC[idx].push_back(u); vis[u] = 1; bel[u] = idx;
	for (int i = h[u]; i; i = e[i].nxt) if (!vis[e[i].v] && !tag[i]) DFS(e[i].v, idx);
}

vector<int> G[N]; int s[N], sz[N];

LL res; int resx;
void DFS0(int u, int f) {
	sz[u] = s[u]; for (int v : G[u]) if (v != f) DFS0(v, u), sz[u] += sz[v];
}
void DFS(int u, int f, LL cur) {
	if (cur + 1ll * sz[u] * sz[u] < res) res = cur + 1ll * sz[u] * sz[u], resx = u;
	for (int v : G[u]) if (v != f) DFS(v, u, cur + 1ll * (sz[u] - sz[v]) * (sz[u] - sz[v]));
}

long long max_diversity(int n, int m, vector<int> U, vector<int> V) {
	for (int i = 0; i < m; i ++) {
		++ U[i], ++ V[i]; adde(U[i], V[i]), adde(V[i], U[i]);
	}
	for (int i = 1; i <= n; i ++) if (!dfn[i]) Tarjan(1, 0); 
	for (int i = 1; i <= n; i ++) if (!vis[i]) DFS(i, ++ tot);
	int cnt = 0;
	for (int i = 1; i <= tot; i ++) {
		s[i] = ECC[i].size();
		for (int u : ECC[i]) for (int j = h[u]; j; j = e[j].nxt)
			if (bel[e[j].v] != i) G[i].push_back(bel[e[j].v]), ++ cnt;
	}
	res = 1e18; DFS0(1, 0); DFS(1, 0, 0); 
	res = 1e18; DFS0(resx, 0); DFS(resx, 0, 0);
	return (1ll * n * n - res) / 2;
}
```
