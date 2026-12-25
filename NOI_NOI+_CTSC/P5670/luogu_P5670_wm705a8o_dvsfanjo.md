## solution

因为 $m$ 较小而且仅需要维护区间内数模 $2^m$ 的结果，提示可以维护值域，一个数能产生对于异或的贡献仅有其在区间内出现奇数次，这就很明显了，使用 `bitset` 维护线段树每个结点上所有数模 $2^m$ 后出现次数奇偶性，加法操作就是 `bitset` 的循环移位，两个区间合并就是 `bitset` 的异或操作。

但是这里有一些要注意的地方，因为 `bitset` 维护循环移位时只能保存前 $m$ 位内的循环，这需要每次移位都要对 $2^m$ 取一次模来保证无意左移至高位的数不会对后面的右移产生影响。

怎么解决呢，只要把 `bitset` 的大小设为 $2^m$ 即可，但是这个 $m$ 是输入后才定下来，所以有一个这样的写法：

```cpp
template <int M> void solve() {
	using bit = bitset <1 << M>;
  ...
}
```

在后面用 lambda 表达式在函数内定义线段树操作就行了。

## code

```cpp
#include <bits/stdc++.h>
#define int long long
#define fi first
#define se second
using namespace std;
using bit = bitset <1024>;
const int maxn = 1e5 + 5;
int n, m, q, a[maxn];
template <int M> void solve() {
	// segment
	using bit = bitset <1 << M>;
	int tag[maxn << 1];
	bit t[maxn << 1];
	#define mid (l + r >> 1)
	#define ls (mid << 1)
	#define rs (ls | 1)
	auto apply = [&](int i, int x)->void{
		tag[i] += (x &= ((1 << M) - 1)), 
		t[i] = (t[i] << x) | (t[i] >> ((1 << M) - x));
		return;
	};
	auto pushdown = [&](int l, int r, int i)->void{
		apply(ls, tag[i]), apply(rs, tag[i]), tag[i] = 0;
		return;
	};
	auto build = [&](auto &&self, int l, int r, int i)->void{
		tag[i] = 0, t[i].reset();
		if (l == r) return t[i][a[l]] = 1, void(); 
		self(self, l, mid, ls), self(self, mid + 1, r, rs);
		return t[i] = t[ls] ^ t[rs], void();
	};
	auto update = [&](auto &&self, int l, int r, int i, int a, int b, int x)->void{
		if (a <= l && r <= b) return apply(i, x);
		pushdown(l, r, i);
		if (a <= mid) self(self, l, mid, ls, a, b, x);
		if (mid < b) self(self, mid + 1, r, rs, a, b, x);
		return t[i] = t[ls] ^ t[rs], void();
	};
	auto query = [&](auto &&self, int l, int r, int i, int a, int b)->bit{
		if (a <= l && r <= b) return t[i];
		pushdown(l, r, i); 
		if (b <= mid) return self(self, l, mid, ls, a, b);
		if (mid < a) return self(self, mid + 1, r, rs, a, b);
		return self(self, l, mid, ls, a, b) ^ self(self, mid + 1, r, rs, a, b);
	};
	// main
	build(build, 1, n, 1);
	for (int i = 1, op, l, r, x; i <= q; i++) {
		cin >> op >> l >> r;
		if (op == 1) cin >> x, update(update, 1, n, 1, l, r, x);
		else {
			bit temp = query(query, 1, n, 1, l, r);
			int ans = 0;
			for (int i = 0; i < (1 << m); i++)
				if (temp[i]) ans ^= i;
			cout << ans << '\n';
		}
	}
	return; 
}
signed main() {
	ios::sync_with_stdio(0); 
	cout.tie(0), cin.tie(0);
	cin >> n >> m >> q;
	for (int i = 1; i <= n; i++) 
		cin >> a[i];
	if (m == 1) solve<1>();
	if (m == 2) solve<2>();
	if (m == 3) solve<3>();
	if (m == 4) solve<4>();
	if (m == 5) solve<5>();
	if (m == 6) solve<6>();
	if (m == 7) solve<7>();
	if (m == 8) solve<8>();
	if (m == 9) solve<9>();
	if (m == 10) solve<10>();
	return 0;
}
```
