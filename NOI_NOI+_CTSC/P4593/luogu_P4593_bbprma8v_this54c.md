~~依旧交叉火力。~~

考虑一件事情，如果存在一段极长连续区间，那么这个区间一定会在某一次亵渎中被全部消灭。而每一次亵渎其实等价于将最小的那个区间消灭，然后所有区间向前移动（区间可以为空）。所以，我们可以先得到一个结论，我们一定会**使用 $m+1$ 张亵渎**。

然后考虑到，最终的式子一定是 $O(m^2)$ 次区间幂和的累和，现在问题在于如何快速计算幂级数。存在使用拉插或直接用伯努利数的定理，但是这个东西是可以用归纳法简单的推导出来的。我们只需要二项式定理就可以开始推导了。先定义一个函数 $S_p(n)=\sum_{i=1}^{n}i^p$。

$$
(x+1)^p=\sum_{i=0}^{p} \binom{p}{i}x^i
$$

$$
(x+1)^p-x^p=\sum_{i=0}^{p-1} \binom{p}{i}x^i
$$

$$
\begin{aligned}
(n+1)^{p+1}-1 &= \sum_{i=1}^{n}(i+1)^{p+1}-i^{p+1} \\
&= \sum_{i=1}^{n} \sum_{j=0}^{p} \binom{p+1}{j}i^j \\
&= \sum_{i=0}^{p} \binom{p+1}{i} \sum_{j=1}^{n}j^i \\
&= \sum_{i=0}^{p} \binom{p+1}{i} S_i(n) \\
\end{aligned}
$$

$$
S_p(n)=\frac{\sum_{i=1}^{p+1}\binom{p+1}{i}n^i-\sum_{i=0}^{p-1} \binom{p+1}{i} S_i(n)}{p+1}
$$

然后很明显最后一个式子可以 $O(m^3)$ 递推了。

```cpp
#include <bits/stdc++.h>
#define N 60
#define int long long
#define mod 1000000007
using namespace std;
int f[N][N], C[N][N];
inline int qp(int b, int p = mod - 2)
{
	int res = 1;
	for (b %= mod; p; p >>= 1, b = b * b % mod)
		if (p & 1)
			res = res * b % mod;
	return res;
}
inline int cac(int x, const int& p)
{
	x %= mod;
	int res = 0, nw = x;
	for (int i = 1; i <= p + 1; i++) res = (res + nw * f[p][i]) % mod, nw = nw * x % mod;
	return res;
}
inline int cac(const int& l, const int& r, const int& p) { return (cac(r, p) - cac(l - 1, p) + mod) % mod; }
int n, m, a[N];
int l[N], r[N];
signed main()
{
	for (int i = 0; i <= 55; i++)
	{
		C[i][0] = 1;
		for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	}
	f[0][1] = 1;
	for (int i = 1; i <= 53; i++)
	{
		for (int j = 1; j <= i + 1; j++) f[i][j] = C[i + 1][j];
		for (int j = 0; j < i; j++)
			for (int k = 1; k <= j + 1; k++)
				f[i][k] = (f[i][k] - C[i + 1][j] * f[j][k] % mod + mod) % mod;
		int val = qp(i + 1);
		for (int j = 1; j <= i + 1; j++) f[i][j] = f[i][j] * val % mod;
	}
	int t;
	cin >> t;
	while (t--)
	{
		cin >> m >> n;
		for (int i = 1; i <= n; i++) cin >> a[i];
		sort(a + 1, a + 1 + n);
		for (int i = 1; i <= n; i++) l[i] = a[i - 1] + 1, r[i] = a[i] - 1;
		n++, l[n] = a[n - 1] + 1, r[n] = m;
		int ans = 0;
		for (int i = 1; i <= n; i++)
			for (int j = i; j <= n; j++)
				ans = (ans + cac(l[j] - l[i] + 1, r[j] - l[i] + 1, n)) % mod;
		cout << ans << '\n';
	}
	return 0;
}
```
