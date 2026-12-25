::::info[题意]{open}
[原题](https://www.luogu.com.cn/problem/P13682)

- 对于一个长度为 $n$ 的序列 $a$，将其分割为若干连续段。
- 这一个分割的权值为每个连续段的平均值的平均值。
- 求出权值的期望。
- $2\leq n\leq 10^6$。
::::

个人认为是一道无营养题。然而我好像做繁了。

## Part \#1 $\bm{\mathcal O(n^2)}$ 做法

不妨求出答案的 $2^{n-1}$ 倍。

在下文中，组合数 $\dbinom xy$ 在以下情况下规定为 $0$：

- $x,y<0$；
- $x<y$。

这一部分是关键，考虑固定划分段数 $k$。

考虑给出 $x$ 位置的贡献系数 $c_{x,k}$。

$k=1$ 时，显然有 $c_{x,1}=\dfrac 1n$。

不然，不妨设 $x\leq\left\lceil\dfrac n2\right\rceil$（因为可以对称），分为以下情况（下面的柿子大家自行在前面补上 $\dfrac1k$）：

- 其所在连续段左端点为 $1$ 或右端点为 $n$。

  若左端点为 $1$，答案为 $\sum\limits_{i=x}^n\dfrac1i\dbinom{n-i-1}{k-2}$，表示固定连续段 $[1,i]$，用 stars and bars 技巧求出后半部分的划分方案数。

  若右端点为 $n$，答案为 $\sum\limits_{i=n-x+1}^n\dfrac1i\dbinom{n-i-1}{k-2}$。
- 其所在连续段左端点至少为 $2$，右端点至多为 $n-1$。

  枚举区间 $[l,r]$，答案为

  $$
  \begin{aligned}
  & \sum_{l=2}^{x-1}\sum_{r=x+1}^{n-1}\dfrac{1}{r-l+1}\sum_{t=0}^{k-1}\dbinom{l-2}{t-1}\dbinom{n-r-1}{k-t-1}\\
  = & \sum_{l=2}^{x-1}\sum_{r=x+1}^{n-1}\dfrac{1}{r-l+1}\dbinom{n-(r-l+1)-2}{k-2}
  \end{aligned}
  $$

  等号是因为 Vandermonde 卷积。

  看到这个柿子，自然考虑枚举 $\ell=r-l+1$ 为区间长度。

  $$
  \begin{aligned}
  = & \sum_{\ell=1}^{n-2}\dfrac{s_{\ell}}{\ell}\dbinom{n-\ell-2}{k-2}
  \end{aligned}
  $$

  其中 $s_{\ell}$ 表示区间长度为 $\ell$，且包含 $x$ 的区间数量，慢慢推可以得到这样一个玩意（这里用到 $x\leq\left\lceil\dfrac n2\right\rceil$）：

  $$
  s_\ell=\begin{cases}
  \ell, & \ell<x-1;\\
  x-1, & x-1\leq \ell\leq n-x;\\
  n-\ell-1, & \ell>n-x
  \end{cases}
  $$

  代入之后代换回 $i$，得到这部分的最终结果。

  $$
  \sum_{i=1}^{x-1}\dbinom{n-i-2}{k-3}+(x-1)\sum_{i=x}^{n-x}\dfrac1i\dbinom{n-i-2}{k-3}+(n-1)\sum_{i=n-x+1}^n\dfrac1i\dbinom{n-i-2}{k-3}-\sum_{i=n-x+1}^n\dbinom{n-i-2}{k-3}
  $$

以上这两部分全部可以用前缀和优化掉，加在一起之后就是 $c_{x,k}$，于是我们做完了。

::::info[这部分代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1000010;
const ll mod = 998244353;
int n;
ll fac[N], ifac[N], inv[N], a[N], p[N], q[N], r[N], ans, cof;
int main () {
	scanf ("%d", &n);
	for (int i = 1; i <= n; i++) {
		scanf ("%lld", &a[i]);
		(ans += a[i]) %= mod;
	}
	fac[0] = ifac[0] = inv[0] = fac[1] = ifac[1] = inv[1] = 1;
	for (int i = 2; i <= n; i++) {
		fac[i] = fac[i - 1] * i % mod;
		inv[i] = inv[mod % i] * (mod - mod / i) % mod;
	}
	for (int i = 2; i <= n; i++) {
		ifac[i] = ifac[i - 1] * inv[i] % mod;
	}
	ans *= inv[n];
	cof = 1;
	for (int i = 1; i < n; i++) {
		(cof *= inv[2]) %= mod;
	}
	auto binom = [] (int x, int y) {
		return x < y || x < 0 || y < 0? 0: fac[x] * ifac[y] % mod * ifac[x - y] % mod;
	};
	for (int k = 2; k <= n; k++) {
		for (int i = 1; i <= n; i++) {
			p[i] = binom (n - i - 2, k - 3);
			q[i] = p[i] * inv[i] % mod;
			r[i] = binom (n - i - 1, k - 2) * inv[i] % mod;
		}
		for (int i = 1; i <= n; i++) {
			(p[i] += p[i - 1]) %= mod;
			(q[i] += q[i - 1]) %= mod;
		}
		for (int i = n; i >= 1; i--) {
			(r[i] += r[i + 1]) %= mod;
		}
		for (int i = 1; i <= n; i++) {
			int x = min (i, n - i + 1);
			ll c = 0;
			if (x >= 2) {
				c = (p[x - 1] + ((q[n - x] - q[x - 1]) % mod + mod) * (x - 1) % mod) % mod;
				(c += ((q[n] - q[n - x] + mod) * (n - 1) % mod - p[n] + p[n - x]) % mod + mod) %= mod;
			}
			(c += r[i] + r[n - i + 1]) %= mod;
			(ans += inv[k] * c % mod * a[i] % mod) %= mod;
		}
	}
	printf ("%lld\n", ans * cof % mod);
	return 0;
}
```
::::

## Part \#2 $\bm{\mathcal O(n)}$ 做法

发现我们只需要求出这个玩意：

$$
c_x = \dfrac1n+\sum_{k=2}^n\dfrac1k\left(\sum_{i=x}^n\dfrac1i\dbinom{n-i-1}{k-2}+\sum_{i=n-x+1}^n\dfrac1i\dbinom{n-i-1}{k-2}+\sum_{i=1}^{x-1}\dbinom{n-i-2}{k-3}+(x-1)\sum_{i=x}^{n-x}\dfrac1i\dbinom{n-i-2}{k-3}+(n-1)\sum_{i=n-x+1}^n\dfrac1i\dbinom{n-i-2}{k-3}-\sum_{i=n-x+1}^n\dbinom{n-i-2}{k-3}\right)
$$

这个柿子看似冗长，但是通过交换求和号（懒得写出来）后，发现总共就是这两个玩意要求：

- $p_x=\sum\limits_{i=0}^x\dfrac1{i+3}\dbinom{x}{i}$；
- $q_x=\sum\limits_{i=0}^x\dfrac1{i+2}\dbinom{x}{i}$；

求出来后，直接一波前缀和带走。

快速求这两个序列是这道题唯一让我感叹的一点，需要以下恒等式：

- $\dbinom{x}{i}=\dbinom{x+3}{i+2}-2\dbinom{x+2}{i+2}+\dbinom{x+1}{i+2}$；
- $\dbinom{x}{i}=\dbinom{x+2}{i+1}-\dbinom{x+1}{i+1}$。

搞进去之后，直接把前面的分数吃掉了，然后求和就简单了。

其实并不一定要把最后结果化得很简。

::::info[最后代码]
你会发现，这份代码可能会访问到数组中编号为 $-1$、$-2$ 的位置，这些位置的数值都是 $0$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1000010;
const ll mod = 998244353;
int n;
ll fac[N], ifac[N], inv[N], a[N], pw2[N], p[N], q[N], pi[N], qi[N], c[N], ans, cof;
int main () {
	scanf ("%d", &n);
	for (int i = 1; i <= n; i++) {
		scanf ("%lld", &a[i]);
	}
	fac[0] = ifac[0] = inv[0] = fac[1] = ifac[1] = inv[1] = pw2[0] = 1;
	pw2[1] = 2;
	for (int i = 2; i <= n + 5; i++) {
		fac[i] = fac[i - 1] * i % mod;
		inv[i] = inv[mod % i] * (mod - mod / i) % mod;
		pw2[i] = pw2[i - 1] * 2 % mod;
	}
	for (int i = 2; i <= n + 5; i++) {
		ifac[i] = ifac[i - 1] * inv[i] % mod;
	}
	cof = 1;
	for (int i = 1; i < n; i++) {
		(cof *= inv[2]) %= mod;
	}
	auto binom = [] (int x, int y) {
		return x < y || x < 0 || y < 0? 0: fac[x] * ifac[y] % mod * ifac[x - y] % mod;
	};
	auto threes = [&] (int x) {
		return inv[x] * (pw2[x] - binom (x, 0) - binom (x, 1) - binom (x, 2) + mod * 3) % mod;
	};
	auto twos = [&] (int x) {
		return inv[x] * (pw2[x] - binom (x, 0) - binom (x, 1) + mod * 2) % mod;
	};
	for (int i = 0; i <= n; i++) {
		p[i] = (threes (i + 3) - 2 * threes (i + 2) + threes (i + 1) + mod * 2) % mod;
		q[i] = (twos (i + 2) - twos (i + 1) + mod) % mod;
	}
	pi[0] = inv[n - 2] * p[0] % mod;
	qi[0] = inv[n - 1] * q[0] % mod;
	for (int i = 1; i <= n; i++) {
		pi[i] = (pi[i - 1] + (inv[n - 2 - i] * p[i]) % mod) % mod;
		qi[i] = (qi[i - 1] + (inv[n - 1 - i] * q[i]) % mod) % mod;
	}
	for (int i = 1; i <= n; i++) {
		(p[i] += p[i - 1]) %= mod;
		c[i] = inv[n];
	}
	for (int i = 1; i <= (n + 1) / 2; i++) {
		(c[i] += qi[n - i - 1] % mod) %= mod;
		(c[i] += qi[i - 2] % mod) %= mod;
		(c[i] += p[n - 3] - p[n - i - 2] + mod) %= mod;
		(c[i] += (i - 1) * (pi[n - i - 2] - pi[i - 3] + mod)) %= mod;
		(c[i] += (n - 1) * pi[i - 3]) %= mod;
		(c[i] += mod - p[i - 3]) %= mod;
	}
	for (int i = 1; i <= n; i++) {
		c[n - i + 1] = c[i];
	}
	for (int i = 1; i <= n; i++) {
		(ans += c[i] * a[i] % mod) %= mod;
	}
	printf ("%lld\n", ans * cof % mod);
	return 0;
}
```
::::
