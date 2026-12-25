[因解法太劣获得最劣解（总用时5.14s）](https://www.luogu.com.cn/record/239867715)

但是这个做法真的好想且好写。

首先容易想到二分距离 $d$，如果我们能处理出不能走的点那么直接广搜就可以了。

这一部分我们考虑对每个点做出 $dis$ 表示他与离他最近的坏点的距离。

但是这个直接做是 $O(n^2m^2)$ 的，考虑优化这个东西。我们拿出 $x = i$ 一行来看，容易知道同一 $y$ 坐标上的坏点 $k$，$|x_k - x|$ 最小的坏点一定优于其他坏点。

那我们把同一 $y$ 坐标的坏点丢进一个 vector 并排序，然后扫一遍 $x$ 坐标，扫的时候维护一下 $pre$ 和 $nxt$，判断 $pre,nxt$ 哪个离 $x=i$ 这一行更近，把更近的那个坏点丢进 $x=i$ 需要计算距离的坏点集合内。

那么对于一个点 $(x_i,y_i)$ 只需要与上述过程中加入 $x=x_i$ 集合中的坏点求距离取 min 就行，坏点数量为 $O(m)$。于是这一部分复杂度为 $O(nm^2)$。

做完这个就简单了，二分 $d$，用每个点 $dis$ 与 $d$ 的关系标记这个点是否能走，然后从起点开始广搜看是否能搜到终点。

总复杂度 $O(nm(m+\log_2(n^2+m^2)))$。

tips：注意第二个测试点起点终点重合，并且都是坏点。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e3 + 5;
int n, m, sx, sy, ex, ey, nds;
struct Cir { int x, y; } c[N * N];
vector <int > ny[N];
vector <pair <int, int> > cir[N];
int dis[N][N]; bool fl[N][N], vis[N][N];
pair <int, int > delta[4] = { { 1, 0}, {-1, 0}, { 0, 1}, { 0, -1}};
inline bool check(int d) {
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= m; ++ j)
			fl[i][j] = dis[i][j] < d, vis[i][j] = 0;
	queue <pair <int, int> > q; if (!fl[sx][sy]) q.push(make_pair(sx, sy)), vis[sx][sy] = 1;
	while (!q.empty()) {
		auto [ x, y] = q.front(); q.pop();
		for (auto [ dx, dy] : delta) {
			auto [ tx, ty] = make_pair(x + dx, y + dy);
			if (tx < 1 || tx > n || ty < 1 || ty > m) continue;
			if (!vis[tx][ty] && !fl[tx][ty]) q.push(make_pair(tx, ty)), vis[tx][ty] = 1;
		}
	}
	return vis[ex][ey];
}
signed main() {
	ios::sync_with_stdio(false), cin.tie(nullptr);
	cin >> n >> m >> sx >> sy >> ex >> ey >> nds;
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= m; ++ j) dis[i][j] = 10000000;
	for (int i = 1; i <= nds; ++ i) cin >> c[i].x >> c[i].y, ny[c[i].y].emplace_back(c[i].x);
	for (int i = 1; i <= m; ++ i) {
		if (ny[i].empty()) continue;
		sort(ny[i].begin(), ny[i].end());
		auto it = ny[i].begin(), it2 = ny[i].begin(); ++ it2; // *it 是 pre 的值，*it2 是 nxt 的值
		for (int j = 1; j <= n; ++ j) {
			if ((*it) >= j) cir[j].emplace_back(make_pair(*it, i));
			else {
				if (it2 != ny[i].end() && (*it2) <= j) ++ it2, ++ it;
				if (it2 != ny[i].end()) {
					if (j - (*it) > (*it2) - j) cir[j].emplace_back(make_pair(*it2, i));
					else cir[j].emplace_back(make_pair(*it, i));
				} else cir[j].emplace_back(make_pair(*it, i));
			}
		}
	}
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= m; ++ j)
			for (auto [u, v] : cir[i]) dis[i][j] = min(dis[i][j], (i - u) * (i - u) + (j - v) * (j - v));
	int l = 0, r = n * n + m * m, ans = 0;
	while (l <= r) {
		int mid = (l + r) >> 1;
		if (check(mid)) ans = mid, l = mid + 1;
		else r = mid - 1;
	}
	cout << ans << '\n';
}
```
