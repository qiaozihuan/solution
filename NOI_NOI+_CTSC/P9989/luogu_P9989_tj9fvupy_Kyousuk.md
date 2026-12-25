第一道简单的 Ynoi 纪念一下

#### 思路

典题，一眼势能线段树。

首先对于一个修改操作 $a_i=\gcd(a_i,x)$，首先肯定有变化后的 $a_i$ 一定不会比原来的 $a_i$ 大。

其次，若 $a_i$ 变小，则一定至少变为 $\left\lfloor\dfrac{a_i}{2}\right\rfloor$。

又因为还有一个性质：当 $a_i \mid x$ $\gcd(a_i,x)=a_i$

所以可以想到若 $x$ 整除一个区间内的所有数那么就无事发生。

$a_i$ 最多被除以 $\log V$ 次变为 $1$。

所以可以维护一个区间 $\operatorname{lcm}$ 来判断 $x$ 是否整除所有数。

#### 代码

非常奇怪我没开 __int128 也能过。

```cpp
#include <bits/stdc++.h>

#define MAXN 200000
#define int long long
#define lc(p) p<<1
#define rc(p) p<<1|1

using namespace std;
long long INF = 1e18 + 5;
const int mod = (1LL << 32);

int n, m;
int opt, l, r, x;

int a[MAXN+5];

struct node {
	int l, r;
	int s, lcm;
} seg[(MAXN<<2)+5];

int gcd(int x, int y) {
	if (x < y) swap(x, y);
	while (x) {
		int t = x;
		x = y % x;
		y = t;
	}
	return y;
}

int lcm(int x, int y) {
	__int128 v = x / gcd(x, y) * y;
	return x / gcd(x, y) * y;
}

void pushup(int p) {
	seg[p].s = (seg[lc(p)].s + seg[rc(p)].s) % mod; 
	seg[p].lcm = lcm(seg[lc(p)].lcm, seg[rc(p)].lcm);
}

void build(int p, int l, int r) {
	seg[p].l = l, seg[p].r = r;
	if (l == r) {
		seg[p].s = seg[p].lcm = a[l];
		return;
	}
	int mid = (l + r) >> 1;
	build(lc(p), l, mid), build(rc(p), mid + 1, r);
	pushup(p);
}

void change(int p, int l, int r, int x) {
	if (seg[p].l > r || seg[p].r < l) return;
	if (seg[p].lcm > 0 && x % seg[p].lcm == 0) return;
	if (seg[p].l == seg[p].r) {
		seg[p].s = seg[p].lcm = gcd(seg[p].s, x);
		return;
	}
	change(lc(p), l, r, x), change(rc(p), l, r, x);
	pushup(p);
}

int query(int p, int l, int r) {
	if (seg[p].r < l || seg[p].l > r) return 0;
	if (l <= seg[p].l && seg[p].r <= r) return seg[p].s;
	return (query(lc(p), l, r) + query(rc(p), l, r)) % mod; 
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; ++i) cin >> a[i];
	build(1, 1, n);
	while (m--) {
		cin >> opt >> l >> r;
		if (opt == 1) {
			cin >> x;
			change(1, l, r, x);
		} else 
			cout << query(1, l, r) << endl;
	}
	return 0;
}
```
