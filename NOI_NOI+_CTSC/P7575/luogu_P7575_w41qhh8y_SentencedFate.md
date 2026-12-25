瞄了眼 tag，想了好久为什么这题能想到 dp。我猜是因为一个 $i_j$ 跟两个信息相关，不好直接拆吧。或者说，这种多重求和问题就该从前往后 dp 一下试一试。

设 $f_{k, j}$ 表示只考虑 $i_1, i_2, \dots, i_k$ 这前 $k$ 个求和符号，其中 $i_k = j$ 的合法方案数。显然有：

$$
f_{k, j} = [x_{k - 1} \mid j] \sum_{l = 1}^{m} [\gcd(l, j) = x_{k - 1}] f_{k - 1, l}
$$

然后再在这个式子上做莫反：

$$
\begin{align*}
f_{k, j} &= [x_{k - 1} \mid j] \sum_{l = 1}^{m} [\gcd(l, j) = x_{k - 1}] f_{k - 1, l} \\
&= [x_{k - 1} \mid j] \sum_{l = 1}^{\lfloor m / x_{k - 1} \rfloor} \left[\gcd\left(l, \dfrac{j}{x_{k - 1}}\right) = 1\right] f_{k - 1, lx_{k - 1}} \\
&= [x_{k - 1} \mid j] \sum_{l = 1}^{\lfloor m / x_{k - 1} \rfloor}  f_{k - 1, lx_{k - 1}} \sum_{d \mid l \wedge d \mid j / x_{k - 1}} \mu(d) \\
&= [x_{k - 1} \mid j] \sum_{d \mid j / x_{k - 1}} \mu(d) \sum_{l = 1}^{\lfloor m / dx_{k - 1} \rfloor}  f_{k - 1, ldx_{k - 1}}
\end{align*}
$$

设 $\displaystyle h(k, d, n) = \sum_{l = 1}^{n} f_{k, ld}$，那么式子转化为 $\displaystyle [x_{k - 1} \mid j] \sum_{d \mid j / x_{k - 1}} \mu(d) h\left(k - 1, dx_{k - 1}, \left\lfloor\dfrac{m}{dx_{k - 1}}\right\rfloor\right)$。

由于 $x_i$ 互不相同，所以有用的状态数只有调和级数 $O(n \log n)$ 个，在这基础上，对于合法的 $f_{k, j}$，合法的 $d$ 一共只有调和级数套调和级数 $O(n \log^2 n)$ 个；对于 $l \cdot d \cdot x_{k - 1}$，相当于要枚举 $f_{k - 1, u}$ 中 $u$ 的因数，所以也是调和级数 $O(n \log^2 n)$ 的。

最后，依然 $\mu(d) \neq 0$ 的数只有约 $60\%$。

```cpp
#include <cstdio>
#include <vector>
namespace FastIn
{
	const int S = 4e6 + 7;
	char *p1, *p2, buf[S];
	#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, S, stdin), p1 == p2) ? EOF : *p1++)
	inline void read(int &x)
	{
		x = 0;
		char c = gc();
		while (c < '0' || c > '9')
			c = gc();
		for (; c >= '0' && c <= '9'; c = gc())
			x = (x << 3) + (x << 1) + (c & 15);
	}
	#undef gc
}
using FastIn::read;
const int MAXN = 1e6 + 7, mod = 998244353;
inline int M(const int &x) { return x >= mod ? x - mod : x; }
int n = 1000000, m, ans, mnp[MAXN], mu[MAXN], x[MAXN], f[MAXN], h[MAXN];
std::vector<int> p;
inline void sieve()
{
	mu[1] = 1;
	for (int i = 2, ij; i <= n; ++i)
	{
		!mnp[i] && (p.push_back(mnp[i] = i), mu[i] = -1);
		for (const int &j : p)
			if ((ij = i * j) > n)
				break;
			else if (j == mnp[i])
			{
				mnp[ij] = j;
				break;
			}
			else
				mnp[ij] = j, mu[ij] = -mu[i];
	}
}
int main()
{
	sieve(), read(n), read(m), x[0] = 1;
	for (int i = 1; i < n; ++i)
		read(x[i]);
	for (int i = x[1]; i <= m; i += x[1])
		f[i] = 1;
	for (int i = 1, upb; i < n; ++i)
	{
		upb = m / x[i];
		for (int j = x[i]; j <= m; j += x[i])
			h[j] = 0;
		for (int j = x[i]; j <= m; j += x[i])
			for (int k = j; k <= m; k += j)
				k % x[i - 1] == 0 && (h[j] = M(h[j] + f[k]));
		for (int j = x[i]; j <= m; j += x[i])
			f[j] = 0;
		for (int j = 1; j <= upb; ++j)
			if (mu[j])
				for (int k = j * x[i], w = k; k <= m; k += w)
					f[k] = M((f[k] + mu[j] * h[w]) % mod + mod);
	}
	for (int i = x[n - 1]; i <= m; i += x[n - 1])
		ans = M(ans + f[i]);
	printf("%d", ans);
	return 0;
}
// 我仍然会寻找，那朵属于我的花，生生世世，直到永远。
// 53
```
