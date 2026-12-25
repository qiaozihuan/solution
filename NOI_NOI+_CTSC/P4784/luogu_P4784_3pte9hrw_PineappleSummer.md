[P4784 [BalticOI 2016 Day2] 城市](https://www.luogu.com.cn/problem/P4784)

题意：给出一个 $n$ 个点 $m$ 条边的边带权无向图，并指定 $k$ 个关键点，求将 $k$ 个关键点联通的最小代价。

这种题一般 $k$ 非常小，如本题中限制 $k\le 5$，所以考虑状压 DP 解决此类问题。

设 $f_{i,S}$ 为以第 $i$ 个点为根，且该 $k$ 个点联通状态为 $S$ 的最小代价。此处定义的以 $i$ 个点为根指的其实是强制让第 $i$ 个点与 $S$ 中的点联通，这样做方便转移。

有两种转移：
- 当合并两个都包含 $i$ 的联通块时，$f_{i,S}=\min(f_{i,S},f_{i,T}+f_{i,S-T})$，其中 $T$ 是 $S$ 的一个子集。

- 当根改变时，$f_{i,S}=\min (f_{i,S},f_{j,S}+e_{i,j})$，这个是不是很像三角形不等式？我们可以类似最短路更新答案的方式进行转移，常见的是使用 Dijkstra 和 SPFA。

这样跑完之后，答案就是 $\min\limits_{i=1}^nf_{i,2^{k-1}-1}$。

来分析一波时间复杂度，枚举所有的子集总共是 $\mathcal O(3^n)$，单次 Dijkstra 是 $\mathcal O(m\log m)$，总时间复杂度是 $\mathcal O(n\times 3^n+m\log m\times 2^k)$。

**由于将状态放在数组第一维效率较高，所以代码中数组的两维与上述是相反的。**

本题参考代码实现：
```cpp
const int N = 1e5 + 10;
const LL INF = 0x3f3f3f3f3f3f3f3f;
LL n, k, m, ans = 1e18;
LL a[N], f[32][N];
vector <pii> G[N];
bool vis[N];
priority_queue <pii, vector <pii>, greater <pii> > q;
void Dijkstra (int s) {
	for (int i = 1; i <= n; i++) vis[i] = 0;
	while (!q.empty ()) {
		int x = q.top ().second; q.pop ();
		if (vis[x]) continue; vis[x] = 1;
		for (auto i : G[x]) {
			int y = i.fi, v = i.se;
			if (f[s][y] > f[s][x] + v) {
				f[s][y] = f[s][x] + v;
				q.push ({f[s][y], y});
			}
		}
	}
}
signed main () {
	n = read (), k = read (), m = read ();
	memset (f, 0x3f, sizeof f);
	for (int i = 1; i <= k; i++) a[i] = read (), f[1 << (i - 1)][a[i]] = 0;
	for (int i = 1, u, v, w; i <= m; i++) {
		u = read (), v = read (), w = read ();
		G[u].push_back ({v, w});
		G[v].push_back ({u, w});
	}
	for (int mask = 1; mask < (1 << k); mask ++) {
		for (int i = 1; i <= n; i++) {
			for (int j = mask & (mask - 1); j; j = (j - 1) & mask)
				f[mask][i] = min (f[mask][i], f[j][i] + f[mask ^ j][i]);
			if (f[mask][i] < INF) q.push ({f[mask][i], i});
		}
		Dijkstra (mask);
	}
	for (int i = 1; i <= n; i++) ans = min (ans, f[(1 << k) - 1][i]);
	cout << ans;
	return 0;
}
```
