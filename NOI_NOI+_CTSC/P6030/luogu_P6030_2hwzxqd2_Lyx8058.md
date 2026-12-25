### 前言

神秘题目啊，调了一下午。我太菜了说是。

### 题意

$n$ 点 $m$ 条边的有向图，求出从 $s$ 到 $t$ 的步数期望值，或报告期望无穷大 `INF`。

### 思路

注意到设 $f_u$ 表示点 $u$ 到点 $t$ 的期望步数，初始化显然是如果无法到达则为 `INF`。

我们考虑到 $t$ 到达后立即结束，所以将输入中起点为 $t$ 的边舍去。

那可以先判无解：如果存在一点 $u$ 使得 $s$ 可以不经过 $t$ 的条件下到达 $u$，而 $u$ 无法到达 $t$，此时无解输出 `INF`。

接下来一定有解了。

我们发现一般的动态规划需要一个合理的转移顺序，而有向图中如果产生环无法判断转移顺序，于是考虑缩点，将图变为一个 DAG，进行动态规划。

那么强连通分量中如何转移呢？我们分析可以发现该转移式子：

$$
f_u = \frac{1}{deg_u}\sum_{v \in E} f_v + 1
$$

其中 $deg_u$ 表示点 $u$ 的出度，$E$ 为点 $u$ 的出边连向的点的集合。

那么如果强连通分量内形成的环需要转移方程，我们可以考虑在同一分量内的点 $v$ 的式子提到左侧，即将 $\frac{f_v}{deg_u}$ 提到左边，而在另一个强连通分量上的其他点放置在右边作为常量。

那么考虑高斯消元，由于题目中保证强连通分量大小不超过 $100$，显然复杂度可取。

遍历 DAG 的时候按照逆拓扑序即可，保证了不同连通块更新的时候一定有解。

### 时间复杂度

设 $B = 100$。

时间复杂度为 $O(\sum B_i ^ 3)$，其中 $\sum B_i = n$，可以通过计算得到 $\sum B_i ^ 3 \leq n\times B ^ 2 = 10 ^ 8$，可以通过本题。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;
const int N = 1e4 + 4, B = 1e2 + 4;
const double EPS = 1e-7;
int n, m, s, t;
vector<int> e[N], e_m[N];
int deg[N];
// basic (cin, deg, edge)


int belong[N], dfn[N], low[N], times = 0;
int id[N];
bool in_stack[N];
int scc_cnt = 0, siz[N];
vector<int> scc[N];
int st[N], len = 0;
inline void Tarjan(int u, int fa) {
	dfn[u] = low[u] = ++times;
	st[++len] = u;
	in_stack[u] = true;
	for (int v : e[u]) {
		if (!dfn[v]) {
			Tarjan(v, u);
			low[u] = min(low[v], low[u]);
		}
		else if (in_stack[v]) low[u] = min(low[u], dfn[v]);
	}
	if (dfn[u] == low[u]) {
		++scc_cnt;
		do {
			in_stack[st[len]] = false;
			belong[st[len]] = scc_cnt;
			scc[scc_cnt].emplace_back(st[len]);
			siz[scc_cnt]++;
			id[st[len]] = siz[scc_cnt];
		} while (st[len--] != u);
	}
	return ;
}
// scc & belong
vector<int> G[N], G_m[N];
int d[N];
// build DAG

bool vis1[N], vis2[N];
inline void dfs1(int u) {
	vis1[u] = true;
	if (u == belong[t]) return ;
	for (int v : G[u]) if (!vis1[v]) dfs1(v);
	return ;
}
inline void dfs2(int u) {
	vis2[u] = true;
	if (u == belong[s]) return ;
	for (int v : G_m[u]) if (!vis2[v]) dfs2(v);
	return ;
}
// check

double f[N], a[B][B];
// solve & Gauss
inline void Gauss(int scc_id) {
	int n = siz[scc_id];
	for (int i = 1; i < B; i++) for (int j = 1; j < B; j++) a[i][j] = 0.0;
	for (int i = 1; i <= n; i++) {
		a[i][i] = 1;
		a[i][n + 1] = 1;
	}
	for (int u : scc[scc_id]) {
		for (int v : e[u]) {
			if (belong[u] == belong[v] && v != t) {
				a[id[u]][id[v]] -= 1.0 / deg[u];
			}
			else {
				a[id[u]][n + 1] += 1.0 / deg[u] * f[v];
			}
		}
	}
	// Gauss all
	int rank = 1;
	for (int i = 1; i <= n; i++) {
		int r = rank;
		for (int j = rank + 1; j <= n; j++) if (fabs(a[r][i]) < fabs(a[j][i])) r = j;
		if (fabs(a[r][i]) < EPS) {
			continue;
		}
		if (r != rank) swap(a[r], a[rank]);
		double dis = a[rank][i];
		for (int j = i; j <= n + 1; j++) {//本行处理
			a[i][j] /= dis;
		}
		for (int j = 1; j <= n; j++) {
			if (j == rank) continue;
			double w = a[j][i];
			for (int k = i; k <= n + 1; k++) a[j][k] -= a[rank][k] * w;
		}
		++rank;
	}
	for (int i = n; i >= 1; i--) {
		f[scc[scc_id][i - 1]] = a[i][n + 1];
		for (int j = i + 1; j <= n; j++) {
			f[scc[scc_id][i - 1]] -= (a[i][j] * f[scc[scc_id][j - 1]]);
		}
	}
	return ;
}
signed main() {
	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> s >> t;
	for (int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		if (u == t) continue;
		e[u].emplace_back(v);
		e_m[v].emplace_back(u);
		deg[u]++;
	}
	// solve scc
	for (int i = 1; i <= n; i++) {
		if (!dfn[i]) Tarjan(i, 0);
	}
	// build a DAG
	for (int u = 1; u <= n; u++) {
		for (int v : e[u]) {
			if (belong[u] == belong[v]) continue;
			G[belong[u]].emplace_back(belong[v]);
			G_m[belong[v]].emplace_back(belong[u]);
			d[belong[u]]++;
		}
	}
	// solve INF or not (check the answer have)
	dfs1(belong[s]);
	dfs2(belong[t]);
	for (int i = 1; i <= scc_cnt; i++) {
		if (vis1[i] && !vis2[i]) {
			cout << "INF";
			return 0;
		}
	}
	// solve (new_topus and Gauss)
	queue<int> q;
	for (int i = 1; i <= scc_cnt; i++) {
		if (!d[i]) q.push(i);
	}
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		if (vis2[u] && u != belong[t]) Gauss(u);
		for (int v : G_m[u]) {
			if (--d[v] == 0) q.push(v);
		}
	}
	// solution all 
	cout << fixed << setprecision(3) << f[s] << '\n';
	return 0;
}
```

（嗯真的不是 AI 啊这个就是随便乱写的英文，反正我也看不懂）。
