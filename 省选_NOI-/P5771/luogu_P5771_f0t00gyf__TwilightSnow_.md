## Sol

网络流好题。

观察到除了 $2$ 以外的所有质数都是奇数，所以想到可以把奇数与偶数分开看，和为质数的不可以一起选，然后就转化为了最小割模型。同时要特判 $1$ 的情况，由于 $1 + 1=2$（~~废话~~），所以最多只能留 $1$ 个 $1$。删掉多余的 $1$ 之后，就可以跑最小割了，我们将 $s$ 向奇数点连边，偶数点向 $t$ 连边，如果 $a_i + a_j$ 是质数，那么就从 $i$ 向 $j$ 连一条流量为无穷大的边（代表不能割）。

至于质数判断，跑一边质数筛就可以了。

## Code

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
const int N = 3002, M = 5e6 + 2, INF = 2e9, V = 2e5 + 2; // 这里 V 要开到 2e5
int n, a[N], dist[M], q[M], cur[M], mark[V], h[M], hh, tt, cnt = 1, s, t, pid;
struct node { int v, nxt, flow; } e[M];
void init() {
	for (int i = 2; i < V; i++)
		if (!mark[i])
			for (int j = 2; i * j < V; j++)
				mark[i * j] = 1;
}
void add(int u, int v, int w) {
	e[++cnt] = {v, h[u], w}, h[u] = cnt;
	e[++cnt] = {u, h[v], 0}, h[v] = cnt;
}
int bfs() {
	rep(i, 0, pid) cur[i] = h[i], dist[i] = 0;
	q[hh = tt = 1] = s, dist[s] = 1;
	while (hh <= tt) {
		int u = q[hh++];
		for (int i = h[u], v; i; i = e[i].nxt)
			if (e[i].flow && !dist[v = e[i].v]) {
				dist[v] = dist[u] + 1, q[++tt] = v;
				if (v == t) return 1;
			}
	}
	return 0;
}
int dfs(int u, int flow) {
	if (u == t || !flow) return flow;
	int res = 0;
	for (int i = cur[u], v, f; i; i = e[i].nxt) {
		cur[u] = i, v = e[i].v;
		if (e[i].flow && dist[v] == dist[u] + 1 && (f = dfs(v, min(flow - res, e[i].flow)))) {
			e[i].flow -= f, e[i ^ 1].flow += f, res += f;
			if (flow - res <= 0) break;
		}
	}
	return res;
}
int Dinic() {
	int res = 0;
	while (bfs()) res += dfs(s, INF);
	return res;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n, init();
	rep(i, 1, n) cin >> a[i];
	vector<int> v; int ok = 0;
	rep(i, 1, n) 
		if (a[i] == 1) ok = 1;
		else v.push_back(a[i]);
	if (ok) v.push_back(1);
	t = pid = v.size() + 1;
	rep(i, 0, v.size() - 1) (v[i] & 1) ? add(s, i + 1, 1) : add(i + 1, t, 1);
	rep(i, 0, v.size() - 1) if (v[i] & 1)
		rep(j, 0, v.size() - 1) if (v[j] % 2 == 0 && !mark[v[i] + v[j]])
			add(i + 1, j + 1, INF);
	cout << v.size() - Dinic();
	return 0;
}
```
