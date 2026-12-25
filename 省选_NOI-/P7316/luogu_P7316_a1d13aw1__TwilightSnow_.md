圆形扫描线？？？

从左往右扫，因为是清零，对于当前列，按时间从后往前处理每一个圆和这个列的相交情况，显然会交出一个一个线段（或者无交），我们对这个区间上线段树维护，每次处理区间覆盖以及查询已覆盖的点数量，对于一条线段，由于是从后向前处理，所以只需要考虑先前处理过的线段对它的影响，假设这个区间里面只有 $cnt$ 个未被覆盖，对应的圆是时刻 $i$，那么它这次对答案的贡献就是 $cnt \times (k-i)$，最后，我们将这整个区间覆盖。当然，未被操作的点的贡献就是 $k$。每次换列的时候需要清空整一棵线段树，用一个懒标记即可。

```
#include <bits/stdc++.h>
using namespace std;
#define rep(i, s, t) for (int i = s; i <= (int)t; i++)
#define pre(i, s, t) for (int i = s; i >= (int)t; i--)
#define pb push_back
#define all(x) begin(x), end(x)
#define sq(x) ((x) * (x))
#define ls u << 1
#define rs u << 1 | 1
#define mid (((l) + (r)) >> 1)
const int N = 1e5 + 2;
int n, m, k, x[N], y[N], R[N], t[N << 2], clr[N << 2], rc[N << 2];
long long res;
inline void rec(int u, int l, int r) { t[u] = r - l + 1, rc[u] = 1; }
inline void pushup(int u) { t[u] = t[ls] + t[rs]; }
inline void pushdw(int u, int l, int r) {
	if (clr[u]) {
		clr[ls] = clr[rs] = 1, clr[u] = 0;
		t[ls] = rc[ls] = t[rs] = rc[rs] = 0;
	}
	if (rc[u]) rec(ls, l, mid), rec(rs, mid + 1, r), rc[u] = 0; 
}
void upd(int u, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) return rec(u, l, r);
	pushdw(u, l, r);
	if (ql <= mid) upd(ls, l, mid, ql, qr);
	if (qr > mid) upd(rs, mid + 1, r, ql, qr);
	pushup(u);
}
int qry(int u, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) return t[u];
	pushdw(u, l, r); int res = 0;
	if (ql <= mid) res += qry(ls, l, mid, ql, qr);
	if (qr > mid) res += qry(rs, mid + 1, r, ql, qr);
	return res;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> k;
	rep(i, 1, k) cin >> x[i] >> y[i] >> R[i];
	rep(i, 1, n) {
		clr[1] = 1, t[1] = rc[1] = 0;
		pre(j, k, 1) {
			if (R[j] < abs(i - x[j])) continue;
			int len = sqrt(sq(R[j]) - sq(i - x[j]));
			int l = y[j] - len, r = y[j] + len;
			res += 1ll * (r - l + 1 - qry(1, 1, m, l, r)) * (k - j);
			upd(1, 1, m, l, r);
		}
		res += 1ll * (m - qry(1, 1, m, 1, m)) * k;
	}
	cout << res << '\n';
	return 0;
}
```
