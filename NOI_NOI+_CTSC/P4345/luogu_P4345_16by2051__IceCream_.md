# Content

$t$ 次询问，每次给出两个整数 $n, k$，求 $\sum _ {i = 0} ^ k \binom {n}{i} \bmod p$。

$p = 2333, t = 10^5, n,k \le 10^{18}$。

# Solution

令答案 $f (n, k) = \sum _ {i = 0} ^ k \binom {n}{i} \bmod p$。

用 Lucas 定理推一下式子。

$$\sum _ {i = 0} ^ k \binom {n}{i} \bmod p \\ = \sum _ {i = 0} ^ k\binom{\lfloor \frac{n}{p} \rfloor}{\lfloor \frac{i}{p} \rfloor}\cdot\binom{n\bmod p}{i\bmod p}\bmod p \\$$

因为 $p = 2333$，取余一下最多只有 $2332$ 个，所以改成枚举 $i \bmod p$。

$$= \sum _ {i = 0} ^ {p - 1} \binom {n \bmod p}{i} \sum _ {j = 0} ^ k \binom{\lfloor \frac{n}{p} \rfloor}{\lfloor \frac{j}{p} \rfloor} \\ = \sum _ {i = 0} ^ {p - 1} \binom {n \bmod p}{i} \sum _ {j = 0} ^ {\lfloor\frac{k}{p} \rfloor} \binom{\lfloor \frac{n}{p} \rfloor}{j}$$

我们将它按照整块散块拆开。

$$ = \sum _ {i = 0} ^ {p - 1} \binom {n \bmod p}{i} \sum _ {j = 0} ^ {\lfloor\frac{k}{p} \rfloor - 1} \binom{\lfloor \frac{n}{p} \rfloor}{j} + \binom {\lfloor \frac{n}{p} \rfloor}{\lfloor\frac{k}{p} \rfloor} \sum _ {j = 0} ^ {k \bmod p} \binom{n \bmod p}{j} \\ = f(n \bmod p, p - 1) f ({\lfloor \frac{n}{p} \rfloor}, {\lfloor\frac{k}{p} \rfloor - 1}) + \binom {\lfloor \frac{n}{p} \rfloor}{\lfloor\frac{k}{p} \rfloor}f(n \bmod p, k \bmod p)$$

中间那个组合数再用 Lucas 跑一次，剩下 $f (n \bmod p, p - 1)$ 和 $f (n \bmod p, k \bmod p)$ 用 $O(p ^ 2)$ 预处理即可。剩下一个 $f ({\lfloor \frac{n}{p} \rfloor}, {\lfloor\frac{k}{p} \rfloor - 1})$ 递归即可。

$\dfrac{10^{18}}{{2333}^5} \le 2333$，也就是递归最多跑 $5$ 遍，除了栈空间外基本可以当常数看。

那么总时间复杂度 $O(p ^ 2 + \log n)$，瓶颈在预处理。

如果你是 $O(\log n)$ 求组合数，那么复杂度是 $O(p ^ 2 + \log ^ 2 n)$。

# Code
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const ll mod = 2333, N = 2333 + 5;

ll fst (ll x, ll y) {
	ll base = x, ans = 1;
	while (y) {
		if (y & 1) ans = ans * base % mod;
		base = base * base % mod;
		y >>= 1;
	}
	return ans;
}

ll fac[N];
ll f[N][N];
ll C (ll n, ll m) {
	if (n < m) return 0;
	if (n == m) return 1;
	return fac[n] * fst (fac[m], mod - 2) % mod * fst (fac[n - m], mod - 2) % mod; 
}

void init (ll x) {
	fac[0] = 1;
	for (ll i = 1; i <= x; ++i) fac[i] = fac[i - 1] * i % mod;
	
	f[0][0] = 1LL;
	for (ll i = 1; i <= x; ++i) f[i][0] = 1LL;
	for (ll i = 0; i <= x; ++i)
		for (ll j = 1; j <= x; ++j) 
			f[i][j] = (C (i, j) + f[i][j - 1]) % mod; // 直接加前缀和 
}

ll lucas (ll n, ll m) {
	if (m == 0) return 1;
	return lucas (n / mod, m / mod) * C (n % mod, m % mod) % mod;
}

ll F (ll n, ll k) {
	if (k < 0) return 0;
	if (n == 0 || k == 0) return 1;
	if (n < mod && k < mod) return f[n][k];
	return (F (n / mod, k / mod - 1) * f[n % mod][mod - 1] % mod + lucas (n / mod, k / mod) * f[n % mod][k % mod] % mod) % mod; // 套公式 
}

int t;
ll n, k;

int main () {
	
	init (mod);
	scanf ("%d", &t);
	while (t--) {
		scanf ("%lld%lld", &n, &k);
		printf ("%lld\n", F (n, k));
	}
	
	return 0;
}
```
