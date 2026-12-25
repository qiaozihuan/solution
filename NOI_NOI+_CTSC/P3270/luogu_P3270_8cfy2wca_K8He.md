[原题链接。](https://www.luogu.com.cn/problem/P3270)

看到这个「恰好」就比较套路的放上二项式反演：设 $f(k)$ 表示恰好 $k$ 个人被碾压，$g(x)$ 表示钦定 $k$ 个人被碾压。

不难得到反演式子:

$$
g(k) = \sum_{i = k}^{n}\dbinom{i}{k}f(i)\Leftrightarrow f(k) = \sum_{i = k}^{n}(-1)^{i - k}\dbinom{i}{k}g(i)
$$

考虑求 $g(k)$，有式子：

$$
g(k) = \dbinom{n - 1}{k}\prod_{i = 1}^{m}\sum_{s = 1}^{U_i}\dbinom{n - k - 1}{R_i - 1}s^{n - R_i}(U_i - s)^{R_i - 1}
$$

简单解释：选出 $k$ 个人被钦定，对于每一科考虑枚举 D 神的分数，在没被钦定的 $n - k - 1$ 个人中选出 $R_i - 1$ 个人作为分数比 D 神高的人，然后可以知道每个人分数的可能数，其积为每个人的分数的总可能数。

这样复杂度是基于值域的，考虑展开后面的依托：

$$
\begin{aligned}
 &\sum_{s = 1}^{U_i}\dbinom{n - k - 1}{R_i - 1}s^{n - R_i}(U_i - s)^{R_i - 1}\\
=&\sum_{s = 1}^{U_i}\dbinom{n - k - 1}{R_i - 1}s^{n - R_i}\sum_{j = 0}^{R_i - 1}\dbinom{R_i - 1}{j}U_i^{j}(-1)^{R_i - 1 - j}s^{R_i - 1 - j}\\
=&\dbinom{n - k - 1}{R_i - 1}\sum_{j = 0}^{R_i - 1}(-1)^{R_i - 1 - j}\dbinom{R_i - 1}{j}U_i^{j}\sum_{s = 1}^{U_i}s^{n - j - 1}\\
=&\dbinom{n - k - 1}{R_i - 1}h(i)
\end{aligned}
$$

这个 $h(i)$ 部分只与 $i$ 有关所以单独提出来进行预处理，现在和值域有关的部分只剩下了后面的自然数幂和，这样就可以拉插或伯努利数处理了。

但是我不会拉插也不会伯努利数，咋整呀？

答案是用扰动法可以得到自然数幂和的一个递推式：

$$
S_{t}(n) = \sum_{k = 1}^{n}k^{t} = \frac{(n + 1) ^ {t + 1} - \sum_{j = 0}^{t - 1}\dbinom{t + 1}{j}S_j(n)}{(t + 1)}
$$

我写这个是为了让你知道我代码里有啥，最好还是用拉插的，不然别人也不知道你在干什么。

这样可以 $O(mR^2) = O(n^3)$ 预处理出所有的 $h(i)$，然后把它带回原式：

$$
f(k) = \sum_{i = k}^{n}(-1)^{i - k}\dbinom{i}{k}\dbinom{n - 1}{i}\prod_{j = 1}^{m}\dbinom{n - i - 1}{R_j - 1}h(j)
$$


可以 $O(n^2)$ 算出。

代码：

```cpp
#include <bits/stdc++.h>
#define lowb(a, r, x) lower_bound(a + 1, a + r + 1, x) - a
#define uppb(a, r, x) upper_bound(a + 1, a + r + 1, x) - a
#define _for(i, a, b) for (ll i = a; i <= b; ++i)
#define for_(i, a, b) for (ll i = a; i >= b; --i)
#define far(i, vec) for (auto i : vec)
#define bdmd ll mid = (l + r) >> 1
#define NO nullptr
typedef long double ldb;
typedef long long ll;
typedef double db;
typedef std::pair <ll, ll> pll;
const ll N = 110, P = 1e9 + 7;
namespace SOLVE {
	ll n, m, k, U[N], R[N], s[N], h[N], fac[N], inv[N], invf[N], ans;
	inline ll rnt () {
		ll x = 0, w = 1; char c = getchar ();
		while (!isdigit (c)) { if (c == '-') w = -1; c = getchar (); }
		while (isdigit (c)) x = (x << 3) + (x << 1) + (c ^ 48), c = getchar ();
		return x * w;
	}
	inline ll FastPow (ll a, ll b) {
		ll ans = 1;
		while (b) {
			if (b & 1) ans = ans * a % P;
			a = a * a % P, b >>= 1;
		}
		return ans;
	}
	inline void PreC (ll n) {
		fac[0] = fac[1] = 1, inv[0] = inv[1] = 1, invf[0] = invf[1] = 1;
		_for (i, 2, n) {
			fac[i] = fac[i - 1] * i % P;
			inv[i] = (P - P / i) * inv[P % i] % P;
			invf[i] = invf[i - 1] * inv[i] % P;
		}
		return;
	}
	inline ll C (ll n, ll m) {
		return fac[n] * invf[m] % P * invf[n - m] % P;
	}
	inline void PreS (ll n, ll t) { //  Sum of powers of natural numbers.
		s[0] = n + 1;
		_for (i, 1, t) {
			s[i] = 0;
			_for (j, 0, i - 1) s[i] = (s[i] + C (i + 1, j) * s[j]) % P;
			s[i] = (FastPow (n + 1, i + 1) - s[i] + P) * FastPow (i + 1, P - 2) % P;
		}
		return;
	}
	inline void In () {
		n = rnt (), m = rnt (), k = rnt ();
		_for (i, 1, m) U[i] = rnt ();
		_for (i, 1, m) R[i] = rnt ();
		return;
	}
	inline void Solve () {
		PreC (n);
		ll w = 1;
		_for (i, 1, m) {
			PreS (U[i], n);
			ll w = 1;
			for_ (j, R[i] - 1, 0) {
				h[i] = (h[i] + w * C (R[i] - 1, j) * FastPow (U[i], j) % P * s[n - 1 - j]) % P;
				w *= -1;
			}
		}
		_for (i, k, n) {
			ll g = C (n - 1, i);
			_for (j, 1, m) g = g * C (n - i - 1, R[j] - 1) % P * h[j] % P;
			ans = (ans + w * C (i, k) * g % P + P) % P;
			w *= -1;
		}
		return;
	}
	inline void Out () {
		printf ("%lld\n", ans);
		return;
	}
}
int main () {
#ifndef ONLINE_JUDGE
	freopen ("data.in", "r", stdin);
#endif
	SOLVE::In ();
	SOLVE::Solve ();
	SOLVE::Out ();
	return 0;
} /*

*/
```
