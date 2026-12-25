### 做法 1

设 $f_i$ 表示当前这一段以 $i$ 结尾的最小 $\sum w$，直接暴力转移，时间复杂度 $O(n^3)$ 或 $O(n^2)$。

### 做法 2

注意到当 $a_i$ 正负性相同时，只分一段一定是对的，答案即 $(\min_{i=1}^{n}a_i)\times(\max_{i=1}^{n}a_i)$。

### 做法 3

$a_i\in\{-1,0,1\}$ 时，直接贪心，每当凑齐一对 $-1$ 和 $1$ 时，直接分一段。

### 做法 4

使用**做法 1**，但只从当前位置前面 100 个点转移，可以通过随机生成的数据。

### 做法 5

注意到，如果 $a_i$ 正负性不全相同，那么每一段都至少有一个正数和负数一定不劣，考虑删掉一些没用的数。

对于每一个正数段，只保留最大值、位于最大值左边的数中的最大值（若没有则不保留）、位于最大值右边的数中的最大值（若没有则不保留）。对于 sub7，这样做完之后点数显然小于 $10^4$ 个，可以直接使用**做法1**。

### 做法 6

下面只考虑 $a_i$ 正负性不全相同的情况。

考虑如果划分方案已定，那么对于一段划分方案的区间 $[L,R]$，显然一段的价值只取决于一段的最小值位置 $x$ 和最大值位置 $y$，注意到当 $L \neq 1$ 时，将 $L$ 调整到 $\min(x,y)$ 一定不劣。

设 $f_i$ 为前 $i$ 个数的答案，那么设上一段右端点为 $j$，由上述分析可知：最后一段的其中一个极值的位置为 $j+1$，此时有两种转移：第一种是继承 $i-1$ 的答案，第二种是钦定 $i$ 为另一个极值的位置，转移即可， 时间复杂度 $\Theta(n^2)$。

这么做为什么是对的呢？显然得到的答案不会优于最终答案，然后注意到最优答案的方案一定会被转移，所以是正确的。

注意到这个转移形式类似于 $f_i=\max(f_{j-1}+a_j\cdot a_i)$，直接李超树优化即可，复杂度 $\Theta(n\log n)$，代码十分简短。

```
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 1e6 + 5;
int t[N * 8], n, a[N];
ll f;
struct {
	ll k, b;
	ll operator()(ll x) { return k * x + b; }
} L[N];
void upd(int p, int l, int r, int k) {
	int m = l + r >> 1;
	bool a = L[k](l) <= L[t[p]](l), b = L[k](r) <= L[t[p]](r);
	if (a & b) return swap(t[p], k);
	if (a | b) upd(p * 2, l, m, k), upd(p * 2 + 1, m + 1, r, k);
}
ll qry(int p, int x, int l, int r) {
	int m = l + r >> 1;
	ll v = L[t[p]](x);
	if (l == r) return v;
	if (x <= m) return min(v, qry(p * 2, x, l, m));
	return min(v, qry(p * 2 + 1, x, m + 1, r));
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	cin >> n;
	for (int i = 1; i <= n; ++i) cin >> a[i];
	auto [mn, mx] = minmax_element(a + 1, a + n + 1);
	if (*mn >= 0 || *mx <= 0) return cout << 1ll * *mn * *mx, 0;
	for (int i = 1; i <= n; ++i)
		L[i] = {a[i], f}, upd(1, -N, N, i),
		f = min(qry(1, a[i], -N, N), f);
	cout << f << '\n';
	return 0;
}
```
