不要矩阵，朴素的小朋友推法。

先发掘 $f$ 的性质，有 $(e_n+\sqrt2f_n)(1+\sqrt2)=(e_n+2f_n)+(e_n+f_n)\sqrt2$，即 $e_{n+1}=e_n+2f_n,f_{n+1}=e_n+f_n$，作差得到 $e_{n+1}=f_{n+1}+f_n$，代入 $f$ 的递推式中可得 $f_{n+1}=2f_n+f_{n-1}$。

现在要求 $g_i=\mathop{\text{lcm}}\limits_{j=1}^i(f_j)$，直接做很烦，考虑使用 **gcd-lcm 反演**，设 $U=\{1,2,\dots,n\}$，那么有：
$$
g_i=\prod_{S\subseteq U\land S\neq\varnothing}\gcd_{j\in S}(f_j)^{(-1)^{|S|-1}}
$$
现在有两个任务：求出若干个 $f$ 的 $\gcd$，以及快速求解上式。

$f$ 是二阶常系数齐次线性递推，猜测其和斐波那契数列类似具有性质 $\gcd(f_n,f_m)=f_{\gcd(n,m)}$，考虑证明。

首先有 $\gcd(f_n,f_{n-1})=\gcd(2f_{n-1}+f_{n-2},f_{n-1})=\gcd(f_{n-1},f_{n-2})$，而 $\gcd(f_1,f_0)=\gcd(1,0)=1$，因此 $f_n\perp f_{n-1}$。

然后需要证明 $f_{n+m}=f_{n+1}f_m+f_nf_{m-1}$，考虑归纳法。对于 $m=1,2$ 显然成立，考虑由 $m-1$ 和 $m$ 推到 $m+1$：
$$
\begin{aligned}
f_{n+m+1}&=2f_{n+m}+f_{n+m-1}\\
&=2(f_{n+1}f_m+f_nf_{m-1})+(f_{n+1}f_{m-1}+f_nf_{m-2})\\
&=f_{n+1}(2f_m+f_{m-1})+f_n(2f_{m-1}+f_{m-2})\\
&=f_{n+1}f_{m+1}+f_nf_m\qquad\square
\end{aligned}
$$
现在来证明上面的性质。有 $\gcd(f_{n+m},f_n)=\gcd(f_{n+1}f_m+f_nf_{m-1},f_n)=\gcd(f_{n+1}f_m,f_n)$，由于 $f_{n+1}\perp f_n$，故原式等于 $\gcd(f_m,f_n)$，这和辗转相除法的形式相同，故可以递归下去直到 $\gcd(f_{\gcd(n,m)},f_0)=f_{\gcd(n,m)}$，得证。

因此有：
$$
g_i=\prod_{S\subseteq U\land S\neq\varnothing}f_{\gcd(S)}^{(-1)^{|S|-1}}
$$
转而枚举 $j=\gcd(S)$：
$$
g_i=\prod_{j=1}^nf_j^{\sum_{\gcd(S)=j}(-1)^{|S|-1}}
$$
考虑指数上那一坨玩意，设其为 $c_j$，套路地使用莫比乌斯反演，有 $\sum\limits_{i\mid j}c_i=\sum\limits_{i\mid\gcd(S)}(-1)^{|S|-1}=-\sum\limits_{i\mid\gcd(S)}(-1)^{|S|}$，而合法的 $S$ 是 $\left\{i,2i,\dots,\left\lfloor\dfrac ni\right\rfloor i\right\}$ 的**非空**子集，故原式即为 $-((1+(-1))^{\lfloor n/i\rfloor}-1)=1$，由反演得 $c_i=\sum\limits_{i\mid j}\mu\left(\dfrac ji\right)$。

代回原式：
$$
g_i=\prod_{j=1}^nf_j^{\sum_{j\mid k}\mu(\frac kj)}=\prod_{k=1}^n\prod_{j\mid k}f_j^{\mu(\frac kj)}
$$
设 $G_i=\prod\limits_{d\mid i}f_d^{\mu(\frac id)}$，这个可以 $\mathcal O(n\log n)$ 枚举倍数求出，也可以用 Dirichlet 差分的方式做到 $\mathcal O(n\log\log n)$，$g$ 就是 $G$ 的前缀积。

只写了 $\log$ 做法。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il __always_inline
typedef long long ll;
const int N = 1e6 + 5;
int T, n, p, tot, pri[N], fac[N], mu[N], f[N], g[N];
struct { ll p, m; void init(int P) { p = P, m = ((__int128)1 << 64) / p; } il ll operator()(ll x) { return x - ((__int128)x * m >> 64) * p; } } mod;
il int qpow(int a, int b) { int c = 1; while (b) { if (b & 1) c = mod((ll)c * a); a = mod((ll)a * a), b >>= 1; } return c; }
void sieve(int n) {
	mu[1] = 1;
	for (int i = 2; i <= n; i++) {
		if (!fac[i]) pri[++tot] = fac[i] = i, mu[i] = -1;
		for (int j = 1, k; j <= tot && (k = i * pri[j]) <= n; j++) {
			fac[k] = pri[j]; if (fac[i] == pri[j]) { mu[k] = 0; break; } mu[k] = -mu[i];
		}
	}
}
void solve() {
	cin >> n >> p, mod.init(p), f[1] = 1;
	for (int i = 2; i <= n; i++) f[i] = mod(f[i - 1] * 2ll + f[i - 2]);
	for (int i = 0; i <= n; i++) g[i] = 1;
	for (int i = 1; i <= n; i++) {
		int iv = qpow(f[i], p - 2);
		for (int j = i, k = 1; j <= n; j += i, k++) {
			if (mu[k] == 1) g[j] = mod((ll)g[j] * f[i]);
			else if (mu[k] == -1) g[j] = mod((ll)g[j] * iv);
		}
	}
	int ans = 0;
	for (int i = 1; i <= n; i++) ans = mod(ans + (ll)i * (g[i] = mod((ll)g[i] * g[i - 1])));
	cout << ans % p << '\n';
}
int main() { sieve(1e6), ios::sync_with_stdio(0), cin.tie(0), cout.tie(0), cin >> T; while (T--) solve(); }
```
