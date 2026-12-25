乐，题解区交一堆分治，还是给个正常的套路解法。

对 $\max$ 和 $\min$ 直接上单调栈。

那么就是对于右端点 $r$ 已经维护了左端点为 $i$ 时的最大值最小值 $a_i$ 和 $b_i$。

那么就是对 $r$ 求 $\sum a_ib_i(r - i + 1)$ 考虑拆柿子。

$(r + 1)\sum a_ib_i  -\sum ia_ib_i$

这个直接线段树维护点积和、线段树维护点积 $\times i$ 就好了。

丢个很丑的实现。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)
#define lc x << 1
#define rc x << 1 | 1

using namespace std;
typedef long long ll;

const int _ = 5e5 + 5, mod = 1e9;

int power (int x, int y) {
	int ret = 1;
	for ( ; y; y >>= 1, x = 1ll * x * x % mod)
		if (y & 1) ret = 1ll * ret * x % mod;
	return ret;
}
void add (int & x, int y) { 
	x += y;
	x -= x >= mod ? mod : 0;
}
int mul (int x, int y) { return 1ll * x * y % mod; }
int su (int l, int r) { return (1ll * (r - l + 1) * (l + r) / 2) % mod; }

struct Info {
	int s[2], si[2], ans[2];
	Info () { rep(i, 0, 1) s[i] = si[i] = ans[i] = 0; }
} tr[_ << 2];
int tag[_ << 2][2];
Info operator + (Info x, Info y) {
	Info z;
	rep(i, 0, 1) {
		z.s[i] = (x.s[i] + y.s[i]) % mod;
		z.si[i] = (x.si[i] + y.si[i]) % mod;
		z.ans[i] = (x.ans[i] + y.ans[i]) % mod;
	}
	return z;
}
void apply (int x, int l, int r, int k, int op) {
	add(tr[x].s[op], 1ll * (r - l + 1) * k % mod);
	add(tr[x].si[op], 1ll * su(l, r) * k % mod);
	add(tr[x].ans[0], 1ll * k * tr[x].s[op ^ 1] % mod);
	add(tr[x].ans[1], 1ll * k * tr[x].si[op ^ 1] % mod);
	add(tag[x][op], k);
}
void pushdown (int x, int l, int mid, int r) {
	rep(i, 0, 1) {
		if (!tag[x][i]) continue ;
		apply(lc, l, mid, tag[x][i], i),
		apply(rc, mid + 1, r, tag[x][i], i);
		tag[x][i] = 0;
	}
}
void modify (int x, int l, int r, int ql, int qr, int k, int op) {
	if (ql <= l && r <= qr) return apply(x, l, r, k, op);
	int mid = (l + r) >> 1; pushdown(x, l, mid, r);
	if (ql <= mid) modify(lc, l, mid, ql, qr, k, op);
	if (qr > mid) modify(rc, mid + 1, r, ql, qr, k, op);
	tr[x] = tr[lc] + tr[rc];
}

int n, a[_];
int stk1[_], stk2[_];
int top1, top2;
ll ret;
signed main() {
	
	/*freopen(".out", "w", stdout);
	黛拉可玛莉·岗德森布莱德，一亿年一遇美少女。
	*/
	cin >> n;
	rep(i, 1, n) scanf("%d", & a[i]);
	rep(i, 1, n) {
		while(top1 && a[stk1[top1]] <= a[i])
			modify(1, 1, n, stk1[top1 - 1] + 1, stk1[top1], (a[i] - a[stk1[top1]]) % mod, 0), 
			top1 --;
		while(top2 && a[stk2[top2]] >= a[i])
			modify(1, 1, n, stk2[top2 - 1] + 1, stk2[top2], ((a[i] - a[stk2[top2]]) % mod + mod) % mod, 1), 
			top2 --;
		modify(1, 1, n, i, i, a[i], 0), modify(1, 1, n, i, i, a[i], 1);
		stk1[++ top1] = i, stk2[++ top2] = i;
		(ret += ((1ll * (i + 1) * tr[1].ans[0]) % mod - tr[1].ans[1] % mod + mod) % mod) %= mod;
		// cout << ret << endl;
	}
	cout << ret;
	return 0;
}
```
