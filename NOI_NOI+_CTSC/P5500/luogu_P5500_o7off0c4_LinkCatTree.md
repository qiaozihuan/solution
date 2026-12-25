很好的观察性质题。

尝试将女装操作转化为更简单的形式。将 $[l, p]$ 和 $(p, r]$ **分别**翻转看起来很神秘。我们发现将整个区间翻转对答案、对后续操作均无影响，**不妨翻转整个区间观察一下**，此时两侧的翻转被抵消，一次操作相当于**交换** $[l, p]$ 与 $(p, r]$ 两个区间。

交换两个区间又可以视为在 $a_l, \cdots, a_r$ 构成的**循环序列**上任取一个位置开始遍历得到的序列，于是我们还能发现，$k > 1$ 的情况与 $k = 1$ **没有区别**。于是我们直接使用线段树维护颜色段即可。

时间复杂度 $\mathcal {O} ((n + m) \log n)$。

```cpp
%:include <bits/stdc++.h>
using namespace std;

constexpr int N = 2e5 + 5;
int n, m, k, a [N];

namespace sgt {
	# define lc (p << 1)
	# define rc (p << 1 | 1)
	# define col first
	# define cnt second
	using Info = pair <int, int>;
	constexpr int Z = N << 2;
	struct Node {
		Info l, r, h; int tag;
		Node () { l = r = h = { 0, 0 }, tag = 0; }
		Node (int len, int x) { l = r = h = { x, len }, tag = x; }
		// Node& operator = (const Node& x) { l = x.l, r = x.r, h = x.h, tag = x.tag; return *this; }
		// Node& operator = (Node x) { l = x.l, r = x.r, h = x.h, tag = x.tag; return *this; }
		friend il Node operator + (const Node& x, const Node& y) {
			Node tmp;
			tmp.h.col = x.h.col == y.h.col ? x.h.col : -1;
			tmp.h.cnt = max ({ x.h.cnt, y.h.cnt, x.r.col == y.l.col ? x.r.cnt + y.l.cnt : 0});
			tmp.l.col = x.l.col, tmp.l.cnt = x.l.cnt + (y.l.col == x.h.col ? y.l.cnt : 0);
			tmp.r.col = y.r.col, tmp.r.cnt = y.r.cnt + (x.r.col == y.h.col ? x.r.cnt : 0);
			return tmp;
		}
	} tr [Z];

	il void shift (int p, int l, int mid, int r) {
		if (!tr [p].tag) return ;
		tr [lc] = Node (mid - l + 1, tr [p].tag);
		tr [rc] = Node (r - mid, tr [p].tag);
		tr [p].tag = 0;
	}
	void build (int p, int l, int r) {
		if (l == r) { tr [p] = Node (1, ::a [l]); return ; }
		int mid = l + r >> 1;
		build (lc, l, mid), build (rc, mid + 1, r);
		tr [p] = tr [lc] + tr [rc];
	}
	void cov (int p, int l, int r, int ql, int qr, int x) {
		if (ql <= l && r <= qr) { tr [p] = Node (r - l + 1, x); return ; }
		int mid = l + r >> 1; shift (p, l, mid, r);
		if (ql <= mid) cov (lc, l, mid, ql, qr, x);
		if (qr > mid) cov (rc, mid + 1, r, ql, qr, x);
		tr [p] = tr [lc] + tr [rc];
	}

	Node res;
	void qry (int p, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) { res = res.h.cnt ? res + tr [p] : tr [p]; return ; }
		int mid = l + r >> 1; shift (p, l, mid, r);
		if (ql <= mid) qry (lc, l, mid, ql, qr);
		if (qr > mid) qry (rc, mid + 1, r, ql, qr);
	}
	il int sol (int l, int r, bool o) {
		res = Node (), qry (1, 1, ::n, l, r); int ans = res.h.cnt;
		if (o && res.l.col == res.r.col) ans = max (ans, min (res.l.cnt + res.r.cnt, r - l + 1));
		return ans;
	}

	# undef lc
	# undef rc
	# undef col
	# undef cnt
}

int main ( /* QAQ */ ) {
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a [i];
	sgt :: build (1, 1, n);
	for (int _ = 1, l, r, x; _ <= m; _++) {
		char opt [3]; cin >> opt;
		if (opt [0] == 'Q') cin >> l >> r >> x, cout << sgt :: sol (l, r, x > 0) << '\n';
		if (opt [0] == 'R') cin >> l >> r >> x, sgt :: cov (1, 1, n, l, r, x);
	}
	return 0;
}
```
