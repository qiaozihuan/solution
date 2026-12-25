## solution

神秘建树方法之行列划分。

其实走的路线可以看作从当前行走到目标行、当前列走到目标列的总和。

对每行的连通块合并，然后以相邻行有接触的连通块连边，对列同理。这样建出来的是树，因为陆地和海洋都是联通的，所以建出来的是树，在树上的多源最短路就是容易的，只要求 LCA 即可。

## code

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define int long long
using namespace std;
const int maxn = 1005;
int n, q, col[maxn][maxn][2], idx[2];
char mp[maxn][maxn];
void fillcol(int x, int y, int op, int c) {
	if (x < 1 || x > n) return;
	if (y < 1 || y > n) return;
	if (mp[x][y] == '.') return;
	if (col[x][y][op]) return;
	col[x][y][op] = c; 
	if (op) fillcol(x + 1, y, op, c), fillcol(x - 1, y, op, c);
	else fillcol(x, y + 1, op, c), fillcol(x, y - 1, op, c);
	return;
}
struct Tree {
	int tot, dep[maxn * maxn], f[maxn * maxn][20];
	vector <int> G[maxn * maxn];
	inline void init(int _tot) { 
		tot = _tot; 
		for (int i = 1; i <= tot; i++) {
			sort(G[i].begin(), G[i].end()),
			G[i].erase(unique(G[i].begin(), G[i].end()), G[i].end());
		} 
		return;
	}
	inline void add_edge(int u, int v) { G[u].push_back(v), G[v].push_back(u); }
	void dfs(int u, int fa) {
		dep[u] = dep[fa] + 1, f[u][0] = fa;
		for (int i = 1; i < 20; i++) f[u][i] = f[f[u][i - 1]][i - 1];
		for (int v : G[u]) if (v != fa) dfs(v, u);
	}
	int lca(int u, int v) {
		if (dep[u] < dep[v]) swap(u, v);
		for (int i = 19; i >= 0; i--) if (dep[f[u][i]] >= dep[v]) u = f[u][i];
		if (u == v) return u;
		for (int i = 19; i >= 0; i--) if (f[u][i] != f[v][i]) u = f[u][i], v = f[v][i];
		return f[u][0];
	}
	inline int dis(int u, int v) { return dep[u] + dep[v] - (dep[lca(u, v)] << 1); }
} T1, T2;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> (mp[i] + 1);
	for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) 
		if (!col[i][j][0] && mp[i][j] == '#') fillcol(i, j, 0, ++idx[0]);
	for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) 
		if (!col[i][j][1] && mp[i][j] == '#') fillcol(i, j, 1, ++idx[1]);
	for (int i = 1; i < n; i++) for (int j = 1; j <= n; j++)
		if (col[i][j][0] && col[i + 1][j][0]) 
			T1.add_edge(col[i][j][0], col[i + 1][j][0]);
	for (int j = 1; j < n; j++) for (int i = 1; i <= n; i++)
		if (col[i][j][1] && col[i][j + 1][1])
			T2.add_edge(col[i][j][1], col[i][j + 1][1]);	
	T1.init(idx[0]), T2.init(idx[1]), T1.dfs(1, 0), T2.dfs(1, 0);
	for (int i = 1, a, b, c, d; i <= q; i++) {
		cin >> a >> b >> c >> d;
		int dis1 = T1.dis(col[a][b][0], col[c][d][0]),
			dis2 = T2.dis(col[a][b][1], col[c][d][1]);
		cout << dis1 + dis2 << '\n';
	}
	return 0;
}
```
