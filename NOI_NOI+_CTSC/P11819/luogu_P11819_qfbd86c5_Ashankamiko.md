### 题意
给了一个错误的 Floyd 算法，最后问错误的 Floyd 算法求出来的结果有多少个是错误的。
## 思路
先分析一下这两个 Floyd 干了什么。

正确的：先枚举中转的点，再枚举两个点，最后让前一个点先到中转的点，再到后一个点，然后求最短路。

错误的：先枚举两个点，再枚举中转的点，然后状态转移不变。~~我有的时候也写成这样（不是 Floyd）。~~

我们先定义 $ans_{u,v}$ 表示错误的 Floyd 可以正确地求出 $u$ 到 $v$ 的最短路。$b_{u,v,x}$ 表示 $u$ 到 $v$ 的最短路上有没有经过 $x$，优化一下。

先枚举第一个点 $i$，再枚举第二个点 $j$。

再枚举个中转点 $v$，然后从 $v$ 开始跑，若 $dis_{i,v}+w=dis_{i,j}$，说明 $i$ 到 $j$ 的最短路径上有 $v$ 点，把 $i$ 到 $v$ 经过点的集合加到 $i$ 到 $j$ 的最短路径上的点集合里。注意这个中转点需要按照 从 $i$ 到 $j$ 的最短路径经过的顺序来，类似拓扑排序。

最后判断 $i$ 到 $j$ 的最短路能否被错误的 Floyd 正确地计算出的方式就是是否存在一个点，满足：
1. 这个点在 $i$ 到 $j$ 的最短路径上的点集合里。
2. 这个点在之前计算的时候就已经确定能被错误的 Floyd 正确算出。
3. 这个点到 $j$ 的最短路可以被错误 Floyd 正确算出。

满足这几个条件就意味着错误 Floyd 可以正确算出 $i$ 到 $j$ 的最短路。
## AC 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
#define ios ios::sync_with_stdio(false), in.tie(nullptr), out.tie(nullptr)
const int N = 2005;
bitset <N> b[N], G[N], ans[N];
int n, m, dis[N][N];
vector <pair <int, int>> e[N], g[N];
priority_queue <pair <int, int>, vector <pair <int, int>>, greater <pair <int, int>> > q;
bool vis[N];
void dijkstra(int s) {
	memset(vis, 0, sizeof(vis)), dis[s][s] = 0, q.push({0, s});
	while (!q.empty()) {
		int u = q.top().second;
		q.pop();
		if (vis[u])
			continue;
		vis[u] = true;
		for (auto [v, w] : e[u])
			if (dis[s][u] + w < dis[s][v])
				dis[s][v] = dis[s][u] + w, q.push({dis[s][v], v});
	}
}
signed main() {
	ios;
	memset(dis, 0x3f, sizeof(dis));
	in >> n >> m;
	while (m--) {
		int u, v, w;
		in >> u >> v >> w;
		e[u].push_back({v, w}), g[v].push_back({u, w});
	}
	for (int i = 1; i <= n; i++)
		dijkstra(i);
	for (int i = 1; i <= n; ans[i][i] = G[i][i] = 1, i++)
		for (auto [v, w] : e[i])
			if (dis[i][v] == w)
				ans[i][v] = G[v][i] = 1;
	for (int i = 1; i <= n; i++) {
		vector <int> v;
		for (int j = 1; j <= n; j++) {
			b[j] = 0, b[j][j] = 1;
			if (dis[i][j] ^ dis[0][0])
				v.push_back(j);
		}
		sort(v.begin(), v.end(), [i](int x, int y) {
			return dis[i][x] < dis[i][y];
		});
		for (int j : v)
			for (auto [v, w] : g[j])
				if (dis[i][v] + w == dis[i][j])
					b[j] |= b[v];
		for (int j = 1; j <= n; j++)
			if ((b[j] & ans[i] & G[j]).count())
				ans[i][j] = G[j][i] = 1;
	}
	int res = 0;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++)
			if ((dis[i][j] ^ dis[0][0]) && !ans[i][j])
				res++;
	out << res;
	return 0;
}
```
