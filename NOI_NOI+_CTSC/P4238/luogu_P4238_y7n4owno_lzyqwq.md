选自我的 [多项式与生成函数学习笔记](https://www.luogu.com.cn/article/ismqu7s9)。

> - 对于一个多项式 $A(x)=\sum\limits_{i=0}^na_ix^i$，定义 $A(x)\bmod x^m=\sum\limits_{i=0}^{m-1}a_ix^i$。特殊地，当 $m>n$ 时，$A(x)\bmod x^m=A(x)$。
> - 给出一个 $n-1$ 次多项式 $A(x)$，求出一个多项式 $B(x)$，满足 $A(x)B(x)\bmod x^n=1$。输出 $B(x)\bmod x^n$ 的各次项系数。系数对 $998244353$ 取模。
> - $n\le 10^5$。保证 $a_0\ne 0$。

首先有一些比较显然的事情：

- $(F(x)+G(x))\bmod x^n=F(x)\bmod x^n+G(x)\bmod x^n$。

  考虑和的多项式的系数就是由原来两个多项式相加而来。

- $F(x)G(x)\bmod x^n=(F(x)\bmod x^n)(G(x)\bmod x^n)\bmod x^n$。
  
  考虑 $F(x),G(x)$ 次数不低于 $x^n$ 的项在余数中没有贡献。

当 $n=1$ 时，$B(x)$ 就是一个常数，她等于 $a_0$ 的倒数。

注意到若 $F(x)\bmod x^n=1$，那么对于任意 $m<n$，都有 $F(x)\bmod x^m=1$。记 $2^k$ 为第一个不小于 $n$ 的 $2$ 的幂。考虑求出一个多项式 $B(x)$ 满足 $A(x)B(x)\bmod x^{2^k}=1$。

记 $B_{i}(x)$ 表示 $A(x)$ 在模 $x^{2^i}$ 意义下的逆（同时满足其最高次数低于 $x^{2^i}$，即自动对 $x^{2^i}$ 取模）。那么 $B_0(x)=\dfrac{1}{a_0}$。类似数学归纳法，假设我们已经求出了 $B_i$，考虑 $B_{i+1}$ 怎么求。注意到：

$$A(x)B_i(x)\bmod x^{2^i}=1\\A(x)B_{i+1}(x)\bmod x^{2^i}=1$$

那么 $A(x)(B_{i+1}(x)-B(x))\bmod x^{2^i}=0$。

由于 $A(x)\bmod x^{2^i}$ 中必然有常数项，其不为 $0$。所以 $(B_{i+1}(x)-B(x))\bmod 2^{x^i}=0$。

两边同时平方得：

$$(B_{i+1}^2(x)-2B_{i}(x)B_{i+1}(x)+B^2_{i}(x))\bmod x^{2^{i+1}}=0$$

这里直接把模数改成 $x^{2^{i+1}}$ 是因为 $(B_{i+1}(x)-B_i(x))\bmod x^{2^i}=0$，即不出现次数低于 $x^{2^i}$ 的项，因此平方后最低次项也不会低于 $x^{2^{i+1}}$。

两边再同时乘 $A(x)$，由于 $A(x)B_{i+1}(x)\bmod x^{2^{i+1}}=1$，可得：

$$\left(B_{i+1}(x)-2B_i(x)+A(x)B_i^2(x)\right)\bmod x^{2^{i+1}}=0$$

所以 $B_{i+1}(x)\bmod x^{2^{i+1}}=B_i(x)(2-A(x)B_i(x))\bmod x^{2^{i+1}}$。

那么就可以由上式推出 $B_{i+1}(x)$。NTT 计算即可。

时间复杂度 $T(n)=T\left(\dfrac{n}{2}\right)+\mathcal{O}(n\log n)=\mathcal{O}(n\log n)$。空间线性。

注意到每次递推的时候 $A(x)$ 要对 $x^{2^{i+1}}$ 取模，求出的结果也要取模。不然时间复杂度会退化为 $\mathcal{O}\left(n\log^2n\right)$。


```cpp
#include <bits/stdc++.h>
using namespace std; const int N = 1 << 21;
namespace Poly {
	using ll = long long; using poly = vector<ll>;
	const ll M = 998244353, G = 3; int R[N]; poly get(int n) { return poly(n + 1); }
	ll qp(ll x, ll y) {
		ll r = 1; for (; y; y >>= 1, x = x * x % M) if (y & 1) r = r * x % M;
		return r;
	}
	void init(int n) {
		for (int i = 0; i < n; ++i) {
			R[i] = R[i >> 1] >> 1; if (i & 1) R[i] |= n >> 1;
		}
	}
	void NTT(poly &a, int n, bool o = 0) {
		if (o) init(n);
		for (int i = 0; i < n; ++i) if (i < R[i]) swap(a[i], a[R[i]]);
		for (int i = 2; i <= n; i <<= 1) {
			ll g = qp(G, (M - 1) / i), w, u, v;
			for (int j = 0; j < n; j += i) {
				w = 1;
				for (int k = j; k < j + (i >> 1); ++k, w = w * g % M)
					u = a[k], v = w * a[k + (i >> 1)] % M,
					a[k] = (u + v) % M, a[k + (i >> 1)] = (u - v + M) % M;
			}
		}
	}
	poly operator+(poly a, poly b) {
		int n = max(a.size(), b.size()); a.resize(n); b.resize(n);
		poly c = get(n - 1); for (int i = 0; i < n; ++i) c[i] = (a[i] + b[i]) % M;
		return c;
	}
	poly operator-(poly a, poly b) {
		int n = max(a.size(), b.size()); a.resize(n); b.resize(n);
		poly c = get(n - 1);
		for (int i = 0; i < n; ++i) c[i] = (a[i] - b[i] + M) % M; return c;
	}
	poly operator*(poly a, poly b) {
		int n = a.size(), m = b.size(), L = 1; while (L < n + m - 1) L <<= 1;
		a.resize(L); b.resize(L); NTT(a, L, 1); NTT(b, L);
		for (int i = 0; i < L; ++i) a[i] = a[i] * b[i] % M; NTT(a, L);
		poly c = get(n + m - 2); ll inv = qp(L, M - 2); c[0] = a[0] * inv % M;
		for (int i = 1; i < n + m - 1; ++i) c[i] = a[L - i] * inv % M; return c;
	}
	poly mod(poly a, int n) { a.resize(n, 0); return a; }
	poly inv(poly a) {
		poly c = get(0), d = get(0); c[0] = qp(a[0], M - 2); d[0] = 2;
		for (int i = 1; (1 << i - 1) < a.size(); ++i)
			c = mod(c * (d - mod(a, 1 << i) * c), 1 << i);
		return c;
	}
}
using namespace Poly; int n; poly f, g;
int main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0); cin >> n; f = get(n - 1);
	for (int i = 0; i < n; ++i) cin >> f[i], f[i] %= M; g = inv(f);
	for (int i = 0; i < n; ++i) cout << g[i] << ' '; return 0;
}
```
