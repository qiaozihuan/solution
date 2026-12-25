哇哦简单题。

操作为删边，考虑时光倒流。可以通过二分 + 可持久化并查集的方式做到 $\mathcal{O}(n^2\log^2n)$，无法通过考虑优化。

这个优化一看就很简单嘛上整体二分就行了。时间复杂度 $\mathcal{O}(n \log ^2 n)$。

:::success[code]

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii std::pair< int, int >
const int N = 2e5 + 5;
int n, m, d, s, a[N], A[N]; std::set< pii > E;
struct idea { int o, x, y, i; } q[N];
struct qry { int x, y, z, i; }; std::vector< qry > q2;
// dsu
struct node { int o, u, x; };
int fa[N], siz[N], val[N]; std::stack< node > stk;
int F(int x) { return x == fa[x] ? x : F(fa[x]); }
void M(int u, int v) {
	u = F(u), v = F(v); if (u == v) return;
	if (siz[u] < siz[v]) std::swap(u, v);
	siz[u] += siz[v], val[u] += val[v], fa[v] = u, stk.push({0, v, 0});
} 
void C(int u, int x) { u = F(u), val[u] += x, stk.push({1, u, x}); } 
void rem() {
	if (!stk.size()) return;
	auto [o, u, x] = stk.top(); stk.pop();
	if (!o) siz[fa[u]] -= siz[u], val[fa[u]] -= val[u], fa[u] = u;
	else val[u] -= x;
} void rtil(int x) { while ((int)stk.size() > x) rem(); }
//
void slv(int l, int r, std::vector< qry > Q) { // 1 <= l <= r <= d
	if (l == r) {
		auto [o, x, y, id] = q[l];
		for (auto [x, y, z, i] : Q) A[i] = id - 1;
		return;
	}
	int mi = (l + r) >> 1, T = stk.size();
	for (int i = l; i <= mi; ++i) {
		auto [o, x, y, id] = q[i];
		if (o == 1) M(x, y); 
		else C(x, y);
	} std::vector< qry > ql, qr;
	for (auto [x, y, z, i] : Q) {
		if (val[F(x)] + val[F(y)] >= z) ql.push_back({x, y, z, i});
		else qr.push_back({x, y, z, i});
	}
	slv(mi + 1, r, qr), rtil(T), slv(l, mi, ql);
} signed main() {
	// freopen("happiness.in", "r", stdin), freopen("happiness.out", "w", stdout);
	std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
	std::cin >> n >> m >> d >> s;
	for (int i = 1; i <= s; ++i) A[i] = -1;
	for (int i = 1; i <= n; ++i) std::cin >> a[i];
	for (int i = 1, u, v; i <= m; ++i) 
		std::cin >> u >> v, E.insert({std::min(u, v), std::max(u, v)});
	for (int i = 1, o, x, y; i <= d; ++i) {
		std::cin >> o >> x >> y;
		if (o == 1) {
			if (x > y) std::swap(x, y);
			E.erase({x, y});
		} else a[x] -= y;
		q[i] = {o, x, y, i};
	} std::reverse(q + 1, q + d + 1);
	for (int i = 1; i <= n; ++i) fa[i] = i, siz[i] = 1, val[i] = a[i];
	for (auto [u, v] : E) M(u, v);
	std::vector< qry > qq;
	for (int i = 1, x, y, z; i <= s; ++i) {
		std::cin >> x >> y >> z;
		if (val[F(x)] + val[F(y)] >= z) A[i] = d;
		else qq.push_back({x, y, z, i});
	} int T = stk.size();
	for (int i = 1; i <= d; ++i) {
		auto [o, x, y, id] = q[i];
		if (o == 1) M(x, y); 
		else C(x, y);
	}
	for (auto [x, y, z, i] : qq) {
		if (val[F(x)] + val[F(y)] < z) A[i] = -1;
		else q2.push_back({x, y, z, i});
	}
	rtil(T);
	slv(1, d, q2);
	for (int i = 1; i <= s; ++i) std::cout << A[i] << "\n";
	return 0;
}
/*
g++ -std=c++14 -O2 -Wl,-stack=2147483647 happiness.cpp -o happiness.exe
happiness.exe < large_samples\large.01.in > large_samples\large.01.out
fc large_samples\large.01.out large_samples\large.01.ans
happiness.exe < large_samples\large.02.in > large_samples\large.02.out
fc large_samples\large.02.out large_samples\large.02.ans
happiness.exe < large_samples\large.03.in > large_samples\large.03.out
fc large_samples\large.03.out large_samples\large.03.ans
happiness.exe < large_samples\large.04.in > large_samples\large.04.out
fc large_samples\large.04.out large_samples\large.04.ans
happiness.exe < large_samples\large.05.in > large_samples\large.05.out
fc large_samples\large.05.out large_samples\large.05.ans

*/
/*
经典老套路，删边问题时间倒流变成加边。
然后整体二分就做完了喵。
*/
```

:::
