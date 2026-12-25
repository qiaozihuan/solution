组合意义天地灭。

二维递推的题，一般是一维非常小，另一维非常大，可以用矩阵乘法做到 $O(n^3\log m)$。本题显然不是这种类型，考虑另辟蹊径。

显然的想法是，考虑每个点的贡献。由于除了第一行和第一列以外，其他的值都可以看作 $c$，因此可以统一计算。对于行或者列的情况，钦定第一步向内部走剩下任意，变成组合数问题就解决了。

对于内部的数，为了方便，下文的 $n$ 已经减少了 $2$。

显然，我们暴力按照上面的式子 DP 是一种做法。考虑到每次走要么 $i+1$，要么 $j+1$，这是一个非常有用的单调性。这意味着，对于所有 $i+j=s$ 的点，他们的贡献只会转移给 $i+j=s+1$ 的点。

考虑组合意义。对于 $s<n$ 的点，每个在当前点的方案都可以选择向下或者向右走，因此根据乘法原理有 $dp[s+1] \gets dp[s] \times (a+b)$。

对于 $s \ge n$ 的点，跟上面是类似的，但是要注意下边界的点不能再向下，右边界的点不能再向右，只需要减去这两部分的贡献即可，有 $dp[s+1] \gets dp[s] \times (a+b) - \left( \begin{array}{c} s \\ n \end{array} \right) \times (a^{n+1}b^{s-n}+a^{s-n}b^{n+1})$，其中后面减去的部分就是边界。

然后就做完了。

```cpp
#include <bits/stdc++.h>
#define N 400010
#define mod 1000003
#define int long long
using namespace std;
int fac[N], inv[N];
int n, a, b, c, v, ans, res;
inline int qp(int b, int p)
{
	int res = 1;
	for (; p; p >>= 1, b = b * b % mod)
		if (p & 1)
			res = res * b % mod;
	return res;
}
inline void init()
{
	fac[0] = 1;
	for (int i = 1; i <= 4e5; i++) fac[i] = fac[i - 1] * i % mod;
	inv[400000] = qp(fac[400000], mod - 2);
	for (int i = 4e5; i; i--) inv[i - 1] = inv[i] * i % mod;
}
inline int C(int n, int m)
{
	if (n < 0 || m < 0 || n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
signed main()
{
	cin >> n >> a >> b >> c;
	init();
	cin >> v;
	for (int i = 2; i <= n; i++) cin >> v, ans = (ans + C(n + n - 2 - i, n - 2) * qp(a, n - 1) % mod * qp(b, n - i) * v) % mod;
	cin >> v;
	for (int i = 2; i <= n; i++) cin >> v, ans = (ans + C(n + n - 2 - i, n - 2) * qp(a, n - i) % mod * qp(b, n - 1) * v) % mod;
	n -= 2;
	for (int i = 0; i <= n; i++) res = (res + qp(a + b, i)) % mod;
	int nw = qp(a + b, n);
	for (int i = n + 1; i <= 2 * n; i++) nw = ((a + b) * nw - (qp(a, i - n - 1) * qp(b, n + 1) + qp(a, n + 1) * qp(b, i - n - 1)) % mod * C(i - 1, n) % mod + mod) % mod, res = (res + nw) % mod;
	cout << (ans + res * c) % mod;
	return 0;
}
```
