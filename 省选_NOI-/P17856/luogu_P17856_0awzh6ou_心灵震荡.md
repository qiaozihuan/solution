考虑对一个选定集合 $S$，我们找出 Alice 在这个集合上赢的最大和最小次数 $R(s), L(s)$，那么她一定能控制胜利次数取到任意 $k \in [L(s),R(s)]$。

考虑 Ailce 如何让自己胜利次数尽量多。这相当于有一个值域是 $\{-1, 1\}$ 的数组，每个 $1$ 要选一个 $-1$ 来匹配，Alice 要让尽可能多的 $1$ 匹配到 $-1$。

显然有一个贪心：从小到大，每碰到一个 $1$，如果它前面还有未匹配的 $-1$，就直接匹配掉；否则不管。画出折线图手玩一下可以发现最多匹配 $(n - \max pre_i)$ 对。

同理下界是 $(-\min pre_i)$。我们要对所有 $k \in [-\min pre_i, n - \max pre_i]$ 的数组计数。

转化到格路计数，$1$ 当作向右走，$-1$ 当作向上走，那么这个数组对应一条 $(0, 0) \to (n, n)$ 的路径。

取出路径上的所有点 $(x, y)$。显然 $-\min pre_i = \max (y_i - x_i)$，$n - \max pre_i = n - \max(x_i - y_i)$。

限制可以写成：

- $y_i - x_i \le k$；
- $n - (x_i - y_i) \ge k$。

即：路径不碰到 $y_i = x_i + k+1$，也不碰到 $y_i = x_i + k - n-1$。

看起来是反射容斥板子，但其实更简单。由于上下界限制之间的差达到了 $n$，我们只可能到达其中之一。

因此分别计算总方案数以及两类不合法方案数。

- 合法方案数：${2n \choose n}$。
- 碰到 $y_i = x_i + k+1$ 的不合法方案数：将第一次碰到 $y_i =x_i+k+1$ 后的路径沿直线反射，恰好对应所有 $(0, 0) \to (n-k-1, k+1)$ 的路径。方案数是 ${2n \choose n-k-1}$。
- 碰到 $y_i = x_i + k -n-1$ 的不合法方案数：恰好对应所有 $(0, 0) \to (k-1, 2n-k+1)$ 的路径。方案数是 ${2n \choose k-1}$。

用总方案数减掉不合法的，就得到合法的方案数。再除掉总方案数就得到了概率。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 4e6 + 5, mod = 998244353;

int n, fac[N], ifac[N];

inline int C(int n, int m)
{
	return fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}

inline int ksm(int x, int y)
{
	int res = 1;
	while(y)
	{
		if(y & 1) res = res * x % mod;
		y >>= 1, x = x * x % mod;
	}
	return res;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	fac[0] = 1;
	for(int i = 1; i <= 2 * n; i++) fac[i] = fac[i - 1] * i % mod;
	ifac[2 * n] = ksm(fac[2 * n], mod - 2);
	for(int i = 2 * n; i >= 1; i--) ifac[i - 1] = ifac[i] * i % mod;
	int tot = C(2 * n, n);
	int inv = ksm(tot, mod - 2);
	for(int k = 0; k <= n; k++)
	{
		int rs = tot - C(2 * n, n - k - 1) - C(2 * n, k - 1);
		rs %= mod, rs += mod, rs %= mod;
		cout << rs * inv % mod << '\n';
	}
	return 0;
}
```
