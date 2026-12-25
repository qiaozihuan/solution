这不是我们的 PKUSC2024 D2T2 吗？

对右端点扫描线，考虑维护经过从开头扫到现在，开始是 $x$ 变成了 $f(x) = v$，感知可知，这个函数是单调不降且会形成若干**连续**的同色段的。

考虑使用线段树维护，对于 $a_i$ 的修改，每次只需要二分出区间加的断点即可。每次插入一个数，需要定位到那个 $f(x') = c_i$ 的 $x'$，将这个记下来，扫到 $r_i$ 再查询。

但是你会发现扫了一段前缀后，$[0, 10^6]$ 可能无法完整表示所有的数，因为颜色段可能会被合并。所以你考虑将边界开大一点到 $[-10^6, 2 \times 10^6]$ 即可。

复杂度 $O(n \log V)$，可以通过。


```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)
#define lc x << 1
#define rc x << 1 | 1
/*
使い切って声に出そう
*/
using namespace std;

typedef long long ll;
const int _ = 1e6 + 5, mod = 998244353, Vmax = 2e6;
int read() {
	int x = 0, f = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9') {
		if (ch == '-') f = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9') {
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x * f;
}

int power (int x, int y) {
	int r = 1;
	for ( ; y; y >>= 1, x = 1ll * x * x % mod)
		if (y & 1) r = 1ll * r * x % mod;
	return r;
}
void add_mod (int &x, int y) { x += y; if (x >= mod) x -= mod; }
void del_mod (int &x, int y) { x -= y; if (x < 0) x += mod; }
void tim_mod (int &x, int y) { x = 1ll * x * y % mod; }
int n, q, pos[_], a[_], ans[_];
int t[Vmax << 4], add[Vmax << 4];
vector <array<int, 3> > cv[_], qv[_];

void apply(int x, int k) { t[x] += k, add[x] += k; }
void pushdown (int x) { if (add[x]) apply(lc, add[x]), apply(rc, add[x]), add[x] = 0; }
void build (int x, int l, int r) {
	t[x] = l;
	if (l == r) return ;
	int mid = (l + r) >> 1;
	build(lc, l, mid), build(rc, mid + 1, r);
}
void modify (int x, int l, int r, int ql, int qr, int k) {
	if (ql > qr) return ;
	if (ql <= l && r <= qr) return apply(x, k);
	int mid = (l + r) >> 1; pushdown(x);
	if (ql <= mid) modify(lc, l, mid, ql, qr, k);
	if (qr > mid) modify(rc, mid +1 , r, ql, qr, k);
	return t[x] = min(t[lc], t[rc]), void();
}
int find_pos (int x, int l, int r, int k) {
	if (t[x] > k) return mod;
	if (l == r) return l;
	int mid = (l + r) >> 1, re; pushdown(x);
	if ((re = find_pos(rc, mid + 1, r, k)) != mod) return re;
	return find_pos(lc, l, mid, k);
}
int qry_pos (int x, int l, int r, int v) {
	if (l == r) return t[x];
	int mid = (l + r) >> 1; pushdown(x);
	return v <= mid ? qry_pos(lc, l, mid, v) : qry_pos(rc, mid + 1, r, v);
}
int main () {
	n = read(), q = read();
	rep(i, 1, n) a[i] = read();
	rep(i, 1, q) {
		int l = read(), r = read(), c = read();
		cv[l].push_back({l, c, i});
		qv[r].push_back({l, c, i});
	}
	build(1, -Vmax, Vmax);
	rep(i, 1, n) {
		for (auto [l, c, id] : cv[i]) pos[id] = find_pos(1, -Vmax, Vmax, c);
		int vl = find_pos(1, -Vmax, Vmax, a[i] - 1),
			vr = find_pos(1, -Vmax, Vmax, a[i]);
		modify(1, -Vmax, Vmax, -Vmax, vl, 1);
		modify(1, -Vmax, Vmax, vr + 1, Vmax, -1);
		for (auto [l, c, id] : qv[i]) ans[id] = qry_pos(1, -Vmax, Vmax, pos[id]);
	}
	rep(i, 1, q) printf("%d\n", ans[i]);
	return 0;
}
```
