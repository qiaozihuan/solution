彻底胜利！

对于两个能够建道路的城市，我们将它们连起来，这样就形成了一张图。我们先不考虑如何建图，假设我们已经建出来了。

显然我们肯定在一个连通块的任意点建立机场，即对于每个 $k$ 求出使得连通块数为 $k$ 的最少保留边权和。这就是一个 Kruskal 的过程，模拟即可。最后查询的时候将所有大于 $b$ 的边权改成 $b$ 即可。

接下来考虑如何建图，这个是容易的，使用扫描线与线段树维护矩阵，查询即可。

时间复杂度 $\mathcal{O}(n\log n)$。

:::warning[赛时代码较为丑陋，谨慎观看]

```cpp
#include <bits/stdc++.h>
// #define int long long
#define pii std::pair< int, int >
const int N = 1e6 + 5;
using i64 = long long;
struct mat { int p, q, r, s; } A[N];
struct node { int l, r, v; node() {} node(int _l, int _r, int _v) { l = _l, r = _r, v = _v; } };
struct edge { int u, v, w; edge() {} edge(int _u, int _v, int _w) { u = _u, v = _v, w = _w; } };
int n, m, q, x[N], y[N], ox[N], oy[N]; i64 pr[N], ewp[N], b, h;
std::vector< node > mX[N], mY[N], vt;
std::vector< int > lsX, lsY;
std::vector< edge > E;
// mX：竖线，mY：横线
#define mi ((L + R) >> 1)
int v[N << 2], T[N << 2];
void js(int u, int L, int R) { 
	v[u] = T[u] = 0; 
	if (L == R) return; 
	js(u << 1, L, mi), js(u << 1 | 1, mi + 1, R); 
} void up(int u) { v[u] = v[u << 1] + v[u << 1 | 1]; }
void modi(int u, int L, int R, int w) { v[u] += (R - L + 1) * w, T[u] += w; }
void down(int u, int L, int R) {
	if (!T[u]) return;
	modi(u << 1, L, mi, T[u]), modi(u << 1 | 1, mi + 1, R, T[u]), T[u] = 0;
} void xg(int u, int L, int R, int l, int r, int w) {
	if (L > r || R < l) return;
	if (l <= L && R <= r) return modi(u, L, R, w);
	down(u, L, R), xg(u << 1, L, mi, l, r, w), xg(u << 1 | 1, mi + 1, R, l, r, w), up(u);
} int cx(int u, int L, int R, int l, int r) {
	if (L > r || R < l) return 0;
	if (l <= L && R <= r) return v[u];
	return down(u, L, R), cx(u << 1, L, mi, l, r) + cx(u << 1 | 1, mi + 1, R, l, r);
}
int fa[N];
int F(int x) { return x == fa[x] ? x : fa[x] = F(fa[x]); }
void M(int x, int y) { fa[F(x)] = F(y); }
signed main() {
	// freopen("large_samples/large.05.in", "r", stdin), freopen("construction.out", "w", stdout);
	std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
	std::cin >> n >> m >> q;
	for (int i = 1; i <= n; ++i) std::cin >> x[i] >> y[i], lsX.push_back(ox[i] = x[i]), lsY.push_back(oy[i] = y[i]);
	for (int i = 1, p, q, r, s; i <= m; ++i) {
		std::cin >> p >> q >> r >> s, A[i] = {p, q, r, s};
		lsX.push_back(p), lsX.push_back(r), lsY.push_back(q), lsY.push_back(s);
//		lsX.push_back(r + 1), lsY.push_back(s + 1);
	} 
	std::sort(lsX.begin(), lsX.end()), lsX.erase(std::unique(lsX.begin(), lsX.end()), lsX.end());
	std::sort(lsY.begin(), lsY.end()), lsY.erase(std::unique(lsY.begin(), lsY.end()), lsY.end());
	int limX = lsX.size(), limY = lsY.size();
	auto gX = [&](int x) -> int { return std::lower_bound(lsX.begin(), lsX.end(), x) - lsX.begin() + 1; };
	auto gY = [&](int x) -> int { return std::lower_bound(lsY.begin(), lsY.end(), x) - lsY.begin() + 1; };
	for (int i = 1; i <= n; ++i) x[i] = gX(x[i]), y[i] = gY(y[i]), vt.emplace_back(x[i], y[i], i);
//	return 0;
	for (int i = 1; i <= m; ++i) {
		A[i].p = gX(A[i].p), A[i].q = gY(A[i].q), A[i].r = gX(A[i].r), A[i].s = gY(A[i].s);
		mX[A[i].p].emplace_back(A[i].q, A[i].s, 1), mX[A[i].r + 1].emplace_back(A[i].q, A[i].s, -1);
		mY[A[i].q].emplace_back(A[i].p, A[i].r, 1), mY[A[i].s + 1].emplace_back(A[i].p, A[i].r, -1);
	}
	std::sort(vt.begin(), vt.end(), [&](node x, node y) { return x.l == y.l ? x.r < y.r : x.l < y.l; });
	int tx = 1, ty = 1;
	js(1, 1, limY);
	for (int i = 1; i < n; ++i) {
		auto [ax, ay, i1] = vt[i - 1]; auto [bx, by, i2] = vt[i];
		if (ax != bx) continue;
		for (; tx <= ax && tx <= limX; ++tx) 
			for (auto [l, r, v] : mX[tx]) xg(1, 1, limY, l, r, v);
		if (cx(1, 1, limY, ay, by) == 0) E.emplace_back(i1, i2, oy[i2] - oy[i1]);
	} 
	std::sort(vt.begin(), vt.end(), [&](node x, node y) { return x.r == y.r ? x.l < y.l : x.r < y.r; });
	js(1, 1, limX);
	for (int i = 1; i < n; ++i) {
		auto [ax, ay, i1] = vt[i - 1]; auto [bx, by, i2] = vt[i];
		if (ay != by) continue;
		for (; ty <= ay && ty <= limY; ++ty)
			for (auto [l, r, v] : mY[ty]) xg(1, 1, limX, l, r, v);
		if (cx(1, 1, limX, ax, bx) == 0) E.emplace_back(i1, i2, ox[i2] - ox[i1]);
	}
	std::sort(E.begin(), E.end(), [&](edge x, edge y) { return x.w < y.w; });
	for (int i = 1; i <= n; ++i) fa[i] = i;
	int cnt = 0;
	for (auto [u, v, w] : E) {
		if (F(u) == F(v)) continue;
		++cnt, M(u, v);
		ewp[cnt] = 1ll * w;
		pr[cnt] = pr[cnt - 1] + 1ll * w;
	}
	int tim1 = std::clock();
	for (int i = 1; i <= q; ++i) {
		std::cin >> b >> h;
		// 这坨跑这么慢？？？？
		if (h + cnt < n) { std::cout << "-1\n"; continue; }
		int id = std::upper_bound(ewp + 1, ewp + cnt + 1, b) - ewp - 1;
		if (b > ewp[cnt]) id = cnt;
		if (id + h < n) std::cout << pr[n - h] + h * b << "\n";
		else std::cout << pr[id] + (n - id) * b << "\n";
	}
	return 0;
}
```

:::

:::info[题外话]

大家一定不要用小熊猫 C++，这东西太诡异了，明明跑 2s 就跑完的要跑 9s？？？

:::
