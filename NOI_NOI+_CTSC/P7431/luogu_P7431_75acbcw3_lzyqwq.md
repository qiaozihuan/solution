选自我的 [多项式与生成函数学习笔记](https://www.luogu.com.cn/article/ismqu7s9)。

> - 现有一个长度为 $n$ 的非负整数数组 $\{a_i\}$。定义：
> $$f_k=\left(\sum_{i=1}^na_i^k\right)\bmod 998244353$$
> - 计算出 $f_1,\dots,f_n$。
> - 多测，$n\le 2\times 10^5$，$\sum n\le 4\times 10^5$。



$k=0$ 是容易的，而且我们不需要算。所以考虑写出 $k\ge 1$ 时每个 $a_i$ 的若干次方的 OGF：

$$F_i(x)=\sum\limits_{k=1}^{+\infty}a_i^kx^k=\dfrac{a_ix}{1-a_ix}$$

那么 $k$ 次方和答案就是：

$$\left[x^k\right]\sum\limits_{i=1}^{n}F_i(x)=\left[x^k\right]x\sum\limits_{i=1}^n\dfrac{a_i}{1-a_ix}$$

接下来是让人惊掉下巴的操作，注意到：

$$\dfrac{a_i}{1-a_ix}=-\ln'(1-a_ix)$$

那么：

$$\begin{aligned}\sum\limits_{i=1}^n\dfrac{a_i}{1-a_ix}&=-\sum\limits_{i=1}^n\ln'(1-a_ix)\\&=-\left(\sum\limits_{i=1}^n\ln(1-a_ix)\right)'\\&=-\ln'\left(\prod\limits_{i=1}^n(1-a_ix)\right)\end{aligned}$$

$\prod\limits_{i=1}^n(1-a_ix)$ 可以用分治 + NTT 计算，设为 $G(x)$，那么：

$$\ln' G(x)=\dfrac{G'(x)}{G(x)}$$

那么答案的 OGF 就是 $H(x)=-\dfrac{xG'(x)}{G(x)}$。由于我们只需要知道不超过 $n$ 次项，所以求出 $G(x)$ 模 $x^{n+1}$ 意义下的逆后再 NTT 计算即可。

代码里面是求出 $\dfrac{G'(x)}{G(x)}$，然后利用 $\left[x^k\right]H(x)=-\left[x^{k-1}\right]\dfrac{G'(x)}{G(x)}$。

时间复杂度 $\mathcal{O}\left(\sum n\log^2 n\right)$，空间复杂度 $\mathcal{O}(n)$。


```cpp
#include <bits/stdc++.h>
using namespace std; const int N = 1 << 21;
namespace Poly {
	using ll = long long; using poly = vector<ll>;
	const ll G = 3, M = 998244353; int R[N]; poly get(int n) { return poly(n + 1); }
	int dg(poly &a) { return a.size() - 1; }
	ll qp(ll x, ll y = M - 2) {
		ll r = 1; for (; y; y >>= 1, x = x * x % M) if (y & 1) r = r * x % M;
		return r;
	}
	void I(int n) {
		for (int i = 0; i < n; ++i) {
			R[i] = R[i >> 1] >> 1; if (i & 1) R[i] |= n >> 1;
		}
	}
	void NTT(poly &a, int n, bool o = 0) {
		if (o) I(n); for (int i = 0; i < n; ++i) if (i < R[i]) swap(a[i], a[R[i]]);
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
	poly operator-(poly a, poly b) {
		poly c;
		if (dg(a) < dg(b)) {
			c = get(dg(b));
			for (int i = 0; i <= dg(a); ++i) c[i] = (a[i] - b[i] + M) % M;
			for (int i = dg(a) + 1; i <= dg(b); ++i) c[i] = (M - b[i]) % M;
		} else {
			c = a; for (int i = 0; i <= dg(b); ++i) c[i] = (c[i] - b[i] + M) % M;
		}
		return c;
	}
	poly mod(poly a, int n) { a.resize(n); return a; }
	poly operator*(poly a, poly b) {
		int n = dg(a), m = dg(b), L = 1; while (L <= n + m) L <<= 1;
		a.resize(L); b.resize(L); NTT(a, L, 1); NTT(b, L);
		for (int i = 0; i < L; ++i) a[i] = a[i] * b[i] % M; NTT(a, L);
		poly c = get(n + m); ll iv = qp(L); c[0] = a[0] * iv % M;
		for (int i = 1; i <= n + m; ++i) c[i] = a[L - i] * iv % M; return c;
	}
	poly inv(poly a, int n) {
		poly r, c; r = c = get(0); r[0] = qp(a[0]); c[0] = 2;
		for (int i = 1; (1 << i - 1) <= n; ++i)
			r = mod(r * (c - mod(mod(a, 1 << i) * r, 1 << i)), 1 << i);
		return mod(r, n);
	}
	poly dao(poly a) {
		poly b = poly(dg(a));
		for (ll i = 0; i < dg(a); ++i) b[i] = (i + 1) * a[i + 1] % M; return b;
	}
}
using namespace Poly; ll T, n, a[N], ans; poly t;
poly F(int l, int r) {
	if (l == r) {
		poly c = get(1); c[0] = 1; c[1] = (M - a[l]) % M; return c;
	}
	int m = l + r >> 1; return F(l, m) * F(m + 1, r);
}
int main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0);
	for (cin >> T; T--;) {
		cin >> n; for (int i = 1; i <= n; ++i) cin >> a[i];
		t = F(1, n); t = mod(dao(t) * inv(t, n), n); ans = 0;
		for (int i = 1; i <= n; ++i) ans ^= (M - t[i - 1]) % M; cout << ans << '\n';
	}
	return 0;
}
```
