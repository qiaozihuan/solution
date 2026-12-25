显然，对于 $b$ 序列中出现的每一个数，都一定是 $a$ 序列中的数，否则可以通过答案不变大的变化变为 $a$ 中的数。


定义 $dp_{i,j}$ 为前 $i$ 位，最后一个数是 $a_j$ 的最小代价。发现对于 $p<q$，一定有 $dp_{i,p} \le dp_{i,q}$。于是转移可以通过排序后前缀和优化做到 $O(n^2)$。

考虑用线段树优化这个问题，需要维护的操作有区间加（对应 $b_i<a_i$ 的情况）、区间加自身下标（对应 $b_i>a_i$ 的情况）、区间修改（对应每一个数取后缀 min）。

注意到我们进行修改的时候，一定是拿当前位置上的答案，对前串的一段后缀进行修改，所以还需要使用线段树二分找到最后一个修改位置进行修改。

线段树直接维护 3 个 tag 即可，具体见代码。
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
struct node {
	int l, r, addtag, changetag, val, addstag;
} b[4000006];
int n, ls[1000006], m, a[1000006], c;
inline void build(int p, int l, int r) {
	b[p].l = l, b[p].r = r;
	b[p].addtag = 0, b[p].changetag = -1, b[p].addstag = 0;
	if (l == r) {
		return;
	}
	build(2 * p, l, (l + r) >> 1);
	build(2 * p + 1, ((l + r) >> 1) + 1, r);
}
inline void adds(int p, int q) {
	b[p].val += q;
	b[p].addtag += q;
}
inline void changes(int p, int q) {
	b[p].val = q;
	b[p].changetag = q;
	b[p].addtag = b[p].addstag = 0;
}
inline void qadds(int p, int q) {
	b[p].val += ls[b[p].r] * q;
	b[p].addstag += q;
}
inline void push_down(int p) {
	if (b[p].changetag != -1) {
		changes(2 * p, b[p].changetag);
		changes(2 * p + 1, b[p].changetag);
		b[p].changetag = -1;
	}
	if (b[p].addtag) {
		adds(2 * p, b[p].addtag);
		adds(2 * p + 1, b[p].addtag);
		b[p].addtag = 0;
	}
	if (b[p].addstag) {
		qadds(2 * p, b[p].addstag);
		qadds(2 * p + 1, b[p].addstag);
		b[p].addstag = 0;
	}
}
inline void update(int p) {
	b[p].val = b[2 * p + 1].val;
}
inline void add(int p, int l, int r, int w) {
	if (b[p].l >= l && b[p].r <= r) {
		adds(p, w);
		return;
	}
	push_down(p);
	int mid = (b[p].l + b[p].r) >> 1;
	if (l > mid) add(2 * p + 1, l, r, w);
	else if (r <= mid) add(2 * p, l, r, w);
	else add(2 * p, l, mid, w), add(2 * p + 1, mid + 1, r, w);
	update(p);
}
inline void qadd(int p, int l, int r, int w) {
	if (b[p].l >= l && b[p].r <= r) {
		qadds(p, w);
		return;
	}
	push_down(p);
	int mid = (b[p].l + b[p].r) >> 1;
	if (l > mid) qadd(2 * p + 1, l, r, w);
	else if (r <= mid) qadd(2 * p, l, r, w);
	else qadd(2 * p, l, mid, w), qadd(2 * p + 1, mid + 1, r, w);
	update(p);
}
inline void change(int p, int l, int r, int w) {
	if (b[p].l >= l && b[p].r <= r) {
		changes(p, w);
		return;
	}
	push_down(p);
	int mid = (b[p].l + b[p].r) >> 1;
	if (l > mid) change(2 * p + 1, l, r, w);
	else if (r <= mid) change(2 * p, l, r, w);
	else change(2 * p, l, mid, w), change(2 * p + 1, mid + 1, r, w);
	update(p);
}
inline int query(int p, int q) {
	if (b[p].l == b[p].r) return b[p].val;
	push_down(p);
	if (q <= ((b[p].l + b[p].r) >> 1)) return query(2 * p, q);
	return query(2 * p + 1, q);
}
inline int finds(int p, int r, int val) {
	if (b[p].r <= r) {
		if (b[p].val <= val) return b[p].r + 1;
		if (b[p].l == b[p].r) return b[p].l;
		push_down(p);
		if (b[2 * p].val > val) return finds(2 * p, r, val);
		return finds(2 * p + 1, r, val);
	} else {
		int mid = (b[p].l + b[p].r) >> 1;
		push_down(p);
		if (r <= mid) return finds(2 * p, r, val);
		if (b[2 * p].val > val) return finds(2 * p, r, val);
		return finds(2 * p + 1, r, val);
	}
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> c;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		ls[i] = a[i];
	}
	sort(ls + 1, ls + n + 1);
	m = unique(ls + 1, ls + n + 1) - ls - 1;
	build(1, 1, m);
	int op, val, p;
	for (int i = 1; i <= n; i++) {
		op = lower_bound(ls + 1, ls + m + 1, a[i]) - ls;
		if (op > 1) {
			add(1, 1, op - 1, c);
		}
		if (op != m) {
			add(1, op + 1, m, -a[i]);
			qadd(1, op + 1, m, 1);
		}
		if (op > 1) {
			val = query(1, op);
			p = finds(1, op - 1, val);
			if (p <= op - 1) change(1, p, op - 1, val);
		}
	}
	cout << query(1, 1);
}
```
