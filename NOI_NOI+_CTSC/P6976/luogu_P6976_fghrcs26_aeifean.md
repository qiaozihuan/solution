我们先考虑在一个网格图上求最短路，一个比较简单的做法是，分治枚举中心，然后计算从中心开始到两边的距离，最后让询问在中点相遇，有的时候可能横着竖着都要缩减范围。

接下来，看看这个玩意能否拓展到这个凸多边形上。

考虑如何选择一条对角线，让它能将问题规模缩减到一个可接受范围。

一个简单的想法，选择包含多边形中心的三角形，我们选择最优的一条边，考虑此时较小的一边的点数肯定是小于等于 $\frac{n}{2}$，然后大于等于 $\frac{n}{3}$（鸽巢原理，三条边总有一条是满足这个条件的），然后找到这条边作为分治中心就可以了，具体实现中枚举每一条对角线，选择将小的部分分得尽量大的那条就可以了。

最短路可以直接 bfs，是 $\mathcal{O}(n)$ 的。

复杂度

$$
T(n) = T(\frac{n}{3}) + T(\frac{2}{3}n) + \mathcal{O}(n)
\le 2 T(\frac{2n}{3}) + \mathcal{O}(n) = \mathcal{O}(n ^ {\log_{\frac{3}{2}}2}) \approx \mathcal{O}(n ^ {1.7})
$$

上界是比较松的，实际情况下，90 ms 能过最大的点。

因为这个题边权都是 $1$，所以不会出现走到分界线再回来的情况，如果不是 $1$ 的话注意特判这种情况。

```cpp
#include <bits/stdc++.h>

using i64 = long long;

constexpr int N = 1E5 + 5;
constexpr int inf = 1E9;

int n, q;
std::vector<int> adj[N];
int dis[2][N];
int ans[N], cnt[N];

void solve(const std::vector<std::pair<int, int>> & edge, const std::vector<std::tuple<int, int, int>> & queries, const std::vector<int> & vertex) {
	if (edge.size() <= 3) {
		for (auto [u, v, id] : queries) {
			if (u == v) ans[id] = 0;
			else ans[id] = 1;
		}
		return;
	}

	int n = vertex.size();
	for (int i = 0; i < n; i++) {
		cnt[vertex[i]] = 1;
		if (i > 0) {
			cnt[vertex[i]] += cnt[vertex[i - 1]];
		}
		dis[0][vertex[i]] = dis[1][vertex[i]] = inf;
	}

	int u = 0, v = 0, mx = 0;
	for (auto [x, y] : edge) {
		if (x > y) std::swap(x, y);
		int mn = std::min(cnt[y] - cnt[x] - 1, cnt[x] - 1 + n - cnt[y]);
		if (mx < mn) {
			u = x, v = y, mx = mn;
		}
		adj[x].push_back(y);
		adj[y].push_back(x);
	}

	dis[0][u] = dis[1][v] = 0;
 
	std::queue<int> q;
	q.push(u);
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (auto v : adj[u]) {
			if (dis[0][v] == inf) {
				dis[0][v] = dis[0][u] + 1;
				q.push(v);
			}
		}
	}

	q.push(v);
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (auto v : adj[u]) {
			if (dis[1][v] == inf) {
				dis[1][v] = dis[1][u] + 1;
				q.push(v);
			}
		}
	}

	std::vector<std::tuple<int, int, int>> ql, qr;
	for (auto [x, y, id] : queries) {
		if (u < x && x < v && u < y && y < v) {
			qr.emplace_back(x, y, id);
		} else if ((x < u || x > v) && (y < u || y > v)) {
			ql.emplace_back(x, y, id);
		} else {
			ans[id] = std::min(dis[0][x] + dis[0][y], dis[1][x] + dis[1][y]);
		}
	}

	std::vector<std::pair<int, int>> el, er;
	for (auto [x, y] : edge) {
		if (u <= x && x <= v && u <= y && y <= v) {
			er.emplace_back(x, y);
		}
		if ((x <= u || x >= v) && (y <= u || y >= v)) {
			el.emplace_back(x, y);
		}
	}

	std::vector<int> vl, vr;
	for (auto i : vertex) {
		adj[i].clear(), cnt[i] = 0;
		if (u <= i && i <= v) {
			vr.push_back(i);
		}
		if (i >= v || i <= u) {
			vl.push_back(i);
		}
	}

	solve(el, ql, vl), solve(er, qr, vr);
}

int main() {
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);

	std::cin >> n;

	std::vector<std::pair<int, int>> edge;
	for (int i = 1; i <= n - 3; i++) {
		int u, v;
		std::cin >> u >> v;
		edge.emplace_back(u, v);
	}

	for (int i = 1; i <= n; i++) {
		edge.emplace_back(i, i % n + 1);
	}

	std::cin >> q;

	std::vector<std::tuple<int, int, int>> queries(q);
	for (int i = 0; i < q; i++) {
		auto &[u, v, id] = queries[i];
		std::cin >> u >> v;
		id = i;
	}

	std::vector<int> vec(n);
	std::iota(vec.begin(), vec.end(), 1);
	solve(edge, queries, vec);

	for (int i = 0; i < q; i++) {
		std::cout << ans[i] << "\n";
	}
	return 0;
}
```
