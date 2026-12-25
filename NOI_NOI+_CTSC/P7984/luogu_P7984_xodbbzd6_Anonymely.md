首先考虑建图，$[a,b]$ 向 $p$ 连长度为 $c$ 边，即可求出到 $1/n$ 的最短路。

但是题目要求同时能扩展到两个点的花费，如果两个点路径上有重合就寄了。

注意到跑出 $dis_{1 \to i},dis_{n \to i}$ 后设 $f_{i} = dis_{1 \to i} + dis_{n \to i}$，之后的转移是 $f_i + val(i \to j) \to j$，发现还是最短路转移，所以跑三遍最短路即可，问题转化为如何跑最短路。

暴力一点直接线段树优化建图，默认 $n,m$ 同阶，复杂度 $O(n \log^2 n)$。

考虑这样一个事实：对于每张票，能从 $[a,b]$ 转移过来且转移来的边权都为 $0$，故跑 dijkstra 时第一次松弛即为最终答案，也就是只会被松弛一边。

对于每条线段，我们将它挂到线段树上 $\log$ 个区间，扩展点 $u$ 时直接找出所有覆盖它的区间拓展并删掉，复杂度 $O(n \log n)$。


```cpp
#include <bits/stdc++.h>
using namespace std;

#define QwQ01AwA return 0
#define ll long long
#define debug(x) cerr << #x << " = " << x << '\n'
#define look_time cerr << 1.0 * clock() / CLOCKS_PER_SEC << '\n'
template <typename T> void ckmax(T &x, const T y) {x = max(x, y);}
template <typename T> void ckmin(T &x, const T y) {x = min(x, y);}

const int N = 2e5 + 5;
int n, m, c[N], p[N];
bool vis[N], ok[N], clr[N << 2];
vector <int> t[N << 2];
ll dis[2][N * 2];
#define ls (p << 1)
#define rs (p << 1 | 1)
void ins(int p, int l, int r, int L, int R, int i) {
	if (L <= l && r <= R) return t[p].push_back(i), void();
	int mid = (l + r) / 2;
	if (L <= mid) ins(ls, l, mid, L, R, i);
	if (mid < R) ins(rs, mid + 1, r, L, R, i);
}
vector <int> pos;
void query(int p, int l, int r, int x) {
	if (!clr[p]) {
		for (auto i : t[p]) if (!ok[i]) pos.push_back(i), ok[i] = 1;
		clr[p] = 1;
	}
	if (l == r) return ;
	int mid = (l + r) / 2;
	x <= mid ? query(ls, l, mid, x) : query(rs, mid + 1, r, x);
}
void dijkstra(ll *dis) {
	for (int i = 1; i <= m; i++) ok[i] = 0;
	memset(clr, 0, sizeof(clr));
	priority_queue < pair <ll, int> > q;
	for (int i = 1; i <= m; i++) ckmin(dis[p[i]], dis[i + n] + c[i]);
	for (int i = 1; i <= n + m; i++) {
		vis[i] = 0;
		if (i <= n) q.push({-dis[i], i});
	}
	while (!q.empty()) {
		auto [d, u] = q.top();
		q.pop();
		if (vis[u]) continue;
		vis[u] = 1;
		pos.clear();
		query(1, 1, n, u);
		for (auto i : pos) {
			if (dis[i + n] > dis[u]) {
				dis[i + n] = dis[u];
				if (dis[p[i]] > dis[i + n] + c[i]) {
					dis[p[i]] = dis[i + n] + c[i];
					q.push({-dis[p[i]], p[i]});
				}
			}
		}
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m;
	for (int i = 1, l, r; i <= m; i++) {
		cin >> p[i] >> c[i] >> l >> r;
		ins(1, 1, n, l, r, i);
	}
	for (int i = 1; i <= n + m; i++) dis[0][i] = dis[1][i] = 1e18;
	dis[0][1] = 0, dis[1][n] = 0;
	dijkstra(dis[0]), dijkstra(dis[1]);
	for (int i = 1; i <= n + m; i++) dis[0][i] += dis[1][i];
	dijkstra(dis[0]);
	for (int i = 1; i <= n; i++) {
		if (dis[0][i] >= 1e18) cout << -1 << '\n';
		else cout << dis[0][i] << '\n';
	}
	QwQ01AwA;
}
```
