送。

考虑什么样的长度为 $3$ 的串会动，$0$ 开头的肯定不会动，$1$ 开头且第二、三个位置上相等的串也不会动，因此会动的只有 $101$ 和 $110$。

对于 $101$，动一下之后会变成 $100$，然后就不动了。

对于 $110\text{X}$，动一下之后就会变成 $\text{X}110$ 这个形式的串，相当于往右走了一格。

因此若 $S$ 中存在 $110$，设最左边的 $110$ 的 $0$ 为第 $x$ 位，答案即为 $n-x+1$；否则若存在 $101$ 则答案为 $1$，否则为 $0$。

现在带上区间修改，使用线段树维护，由于有 01 反转，需要同时维护 $010$ 和 $001$。

pushup 时，跨越 $\text{mid}$ 的长度为 $3$ 的区间有两个，因此需要维护每个节点的最左边、左数第二个、最右边、右数第二个位置上的值。

为什么要线段树二分呢，直接把 $110$ 和 $001$ 的位置当成信息维护就行了。

没写 pushdown 调了接近半个小时，这辈子有了。

有一点细节，详见代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int N = 4e5 + 5, INF = 1e9;
int task_id, T, n, q;
char a[N]; bool tg[N << 2];
struct node { int p1, p0, l, ll, r, rr; bool f1, f0; } t[N << 2];
#define lc p << 1
#define rc lc | 1
#define rev(x) (x = x == -1 ? -1 : !x)
il void flip(int p) { tg[p] = !tg[p], swap(t[p].p1, t[p].p0), swap(t[p].f1, t[p].f0), rev(t[p].l), rev(t[p].ll), rev(t[p].r), rev(t[p].rr); }
il void psd(int p) { if (tg[p]) flip(lc), flip(rc), tg[p] = 0; }
il void psu(int p, int mid) {
	t[p].p1 = min({t[lc].p1, t[rc].p1, t[lc].rr == 1 && t[lc].r == 1 && t[rc].l == 0 ? mid + 1 : INF, t[lc].r == 1 && t[rc].l == 1 && t[rc].ll == 0 ? mid + 2 : INF});
	t[p].p0 = min({t[lc].p0, t[rc].p0, t[lc].rr == 0 && t[lc].r == 0 && t[rc].l == 1 ? mid + 1 : INF, t[lc].r == 0 && t[rc].l == 0 && t[rc].ll == 1 ? mid + 2 : INF});
	t[p].f1 = (t[lc].f1 || t[rc].f1 || t[lc].rr == 1 && t[lc].r == 0 && t[rc].l == 1 || t[lc].r == 1 && t[rc].l == 0 && t[rc].ll == 1);
	t[p].f0 = (t[lc].f0 || t[rc].f0 || t[lc].rr == 0 && t[lc].r == 1 && t[rc].l == 0 || t[lc].r == 0 && t[rc].l == 1 && t[rc].ll == 0);
	t[p].l = t[lc].l, t[p].ll = t[lc].ll == -1 ? t[rc].l : t[lc].ll;
	t[p].r = t[rc].r, t[p].rr = t[rc].rr == -1 ? t[lc].r : t[rc].rr;
}
il void build(int p, int l, int r) {
	tg[p] = 0;
	if (l == r) return t[p] = {INF, INF, a[l] - '0', -1, a[l] - '0', -1, 0, 0}, void();
	int mid = l + r >> 1; build(lc, l, mid), build(rc, mid + 1, r), psu(p, mid);
}
il void upd(int p, int l, int r, int L, int R) {
	if (L <= l && r <= R) return flip(p), void();
	int mid = l + r >> 1; psd(p);
	if (L <= mid) upd(lc, l, mid, L, R); if (R > mid) upd(rc, mid + 1, r, L, R);
	psu(p, mid);
}
il int qry() {
	if (t[1].p1 != INF) return n - t[1].p1 + 1;
	return t[1].f1;
}
il void solve() {
	ll ans = 0;
	cin >> n >> q >> a + 1, build(1, 1, n), ans ^= qry();
	for (int _q = 1, l, r; _q <= q; _q++) cin >> l >> r, upd(1, 1, n, l, r), ans ^= ll(_q + 1) * qry();
	cout << ans << '\n';
}
int main() {
	// freopen("ternary.in", "r", stdin), freopen("ternary.out", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> task_id >> T; while (T--) solve();
}
```
