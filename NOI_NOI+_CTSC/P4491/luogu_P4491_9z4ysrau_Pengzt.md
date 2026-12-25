# P4491 [HAOI2018] 染色

### Problem

一个长度为 $N$ 的序列，每个位置都可以被染成 $M$ 种颜色中的某一种。

考虑 $N$ 个位置中出现次数恰好为 $s$ 的颜色种数，如果恰好出现了 $s$ 次的颜色有 $K$ 种，则会产生 $W_k$ 的愉悦度。

求所有可能的染色方案，能获得的愉悦度的和对 $P = 1004535809$ 取模的结果是多少。

$1 \le N \le 10^7$，$1 \le M \le 10^5$，$1 \le s \le 150$，$0 \le W_i < P$。

### Solution

令 $t = \min(m, \lfloor{n / s}\rfloor)$

先考虑怎么统计出现次数没有 $s$ 的方案数。这个可以考虑容斥。

令 $F(n, m, s)$ 表示 $n$ 个位置 $m$ 种颜色出现次数没有为 $s$ 的方案数。则 $F(n, m, s) = \sum_{i\le m \land i \le \lfloor{n/s}\rfloor}(-1)^i\binom{m}{i}\binom{n}{is} \frac{(is)!}{(s!)^i} (m-i)^{n-is}$。

枚举 $i$ 个颜色出现 $s$ 次。答案为：
$$
\sum_{i=0}^{t} W_i\binom mi \binom{n}{is}\frac{(is)!}{(s!)^i}\cdot F(n - is, m - i, s)
$$

$$
=\sum_{i=0}^{t} W_i\binom mi \binom{n}{is}\frac{(is)!}{(s!)^i}\cdot
\sum_{j=0}^{t-i}(-1)^j\binom{m-i}{j}\binom{n-is}{js}\frac{(js)!}{(s!)^j}(m-i-j)^{n-(i+j)s}
$$

$$
=\sum_{j=0}^{t}\sum_{i=0}^{t-j} W_i\binom mi \binom{n}{is}\frac{(is)!}{(s!)^i}\cdot
(-1)^j\binom{m-i}{j}\binom{n-is}{js}\frac{(js)!}{(s!)^j}(m-i-j)^{n-(i+j)s}
$$

发现出现了很多 $i+j$ 的形式，把组合数合并为这个形式：
$$
=\sum_{j=0}^{t}\sum_{i=0}^{t-j} (-1)^jW_i\binom m{i+j}\binom{i+j}i \binom{n}{(i+j)s}\binom{(i+j)s}{is}\frac{(is)!(js)!}{(s!)^{i+j}}\cdot
(m-i-j)^{n-(i+j)s}
$$
令 $k = i + j$。
$$
=\sum_{k=0}^{t} \sum_{i=0}^{k} (-1)^{k-i} W_i \binom mk \binom ki \binom n{ks}\binom{ks}{is} \frac{(is)!((k-i)s)!}{(s!)^k}(m-k)^{n-ks}
$$
把只和 $k$ 相关的提出来，把 $(is)!$ 和 $((k-i)s)!$ 扔进组合数：
$$
=\sum_{k=0}^{t}\frac{\binom mk\binom n{ks}(m-k)^{n-ks}(ks)!}{(s!)^k} \sum_{i=0}^{k} (-1)^{k-i} W_i  \binom ki
$$
令 $F = \sum_{i\ge 0} W_i \frac{x^i}{i!}$，$G = \sum_{i \ge 0} (-1)^i \frac{x^i}{i!}$。

则答案可以化为：
$$
=\sum_{k=0}^{t}\frac{\binom mk\binom n{ks}(m-k)^{n-ks}(ks)!}{(s!)^k} [x^k/k!](F\cdot G)
$$
于是我们在 $O(n \log n)$ 内解决此题。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
mt19937_64 eng(569490);
typedef long long ll;
ll rnd(ll l, ll r) {
	return eng() % (r - l + 1) + l;
}
const int P = 1004535809;
namespace POLY {
	ll QPow(ll a, ll b) {
		ll res = 1;
		for (; b; b >>= 1, a = a * a % P)
			if (b & 1)
				res = res * a % P;
		return res;
	}
	int len, r[(1 << 20) + 5];
	ll pG[(1 << 20) + 5], inv[(1 << 20) + 5];
	void Init(int n = (1 << 20)) {
		ll unt = QPow(3, (P - 1) / n);
		for (int i = n >> 1; i; i >>= 1) {
			ll mul = 1;
			for (int j = 0; j < i; j++)
				pG[i | j] = mul, mul = mul * unt % P;
			unt = unt * unt % P;
		}
		inv[1] = 1;
		for (int i = 2; i <= n; i++)
			inv[i] = (P - P / i) * inv[P % i] % P;
	}
	void SetLim(int sz) {
		int l = __lg(sz) + 1;
		len = 1 << l;
		for (int i = 0; i < len; i++)
			r[i] = (r[i >> 1] >> 1) | ((i & 1) << (l - 1));
	}
	struct Poly {
		vector<ll> f;
		Poly() : f(1, 0) {}
		Poly(int sz) : f(sz, 0) {}
		Poly(const vector<ll> &vec) : f(vec) {}
		size_t size() const& { return f.size(); }
		void resize(int sz) { f.resize(sz); }
		ll &operator[](size_t x) { return f[x]; }
		const ll &operator[](size_t x) const { return f[x]; }
		Poly Reverse() const {
			Poly res(*this);
			reverse(res.f.begin(), res.f.end());
			return res;
		}
		Poly Trunc(int n) const& {
			Poly res(*this);
			res.resize(n);
			return res;
		}
		Poly &operator<<=(const size_t n) {
			f.insert(f.begin(), n, (ll) 0);
			return *this;
		}
		friend Poly operator<<(Poly a, const size_t n) { return a <<= n; }
		Poly &operator>>=(const size_t n) {
			if (n >= f.size())
				return *this = Poly();
			f.erase(f.begin(), f.begin() + n);
			return *this;
		}
		friend Poly operator>>(Poly a, const size_t n) { return a >>= n; }
		Poly Deri() {
			if ((int) f.size() == 1 && !f[0])
				return f;
			Poly res(max((int) f.size() - 1, 1));
			for (int i = 0; i < (int) f.size() - 1; i++)
				res[i] = (i + 1) * 1ll * f[i + 1] % P;
			return res;
		}
		Poly Inte() {
			Poly res(f.size() + 1);
			for (int i = 1; i < (int) f.size(); i++)
				res[i] = f[i - 1] * inv[i] % P;
			return res;
		}
		friend Poly &operator*=(Poly &a, const ll b) {
			for (auto &i : a.f)
				(i *= b) %= P;
			return a;
		}
		friend Poly operator*(Poly a, const ll b) { return a *= b; }
		friend Poly &operator+=(Poly &a, const Poly &b) {
			a.resize(max(a.size(), b.size()));
			for (int i = 0; i < (int) b.size(); i++)
				(a[i] += b[i]) >= P && (a[i] -= P);
			return a;
		}
		friend Poly operator+(Poly a, const Poly &b) { return a += b; }
		friend Poly &operator-=(Poly &a, const Poly &b) {
			a.resize(max(a.size(), b.size()));
			for (int i = 0; i < (int) b.size(); i++)
				(a[i] += P - b[i]) >= P && (a[i] -= P);
			return a;
		}
		friend Poly operator-(Poly a, const Poly &b) { return a -= b; }
		void DFT(int coef) {
			if ((int) f.size() < len)
				f.resize(len);
			for (int i = 0; i < len; i++)
				if (i < r[i])
					swap(f[i], f[r[i]]);
			for (int w = 1; w < len; w <<= 1) {
				for (int i = 0; i < len; i += w << 1) {
					for (int j = 0; j < w; j++) {
						ll x = f[i + j], y = pG[j | w] * f[i + j + w] % P;
						f[i + j] = (x + y) % P, f[i + j + w] = (x + P - y) % P;
					}
				}
			}
			if (coef == -1) {
				reverse(f.begin() + 1, f.end());
				ll inv = QPow(len, P - 2);
				for (int i = 0; i < len; i++)
					(f[i] *= inv) %= P;
			}
		}
		friend Poly &operator*=(Poly &a, Poly b) {
			int sz = a.size() + b.size() - 1;
			SetLim(sz);
			a.DFT(1), b.DFT(1);
			for (int i = 0; i < len; i++)
				(a[i] *= b[i]) %= P;
			a.DFT(-1);
			a.resize(sz);
			return a;
		}
		friend Poly operator*(Poly a, const Poly &b) { return a *= b; }
		Poly Inv(int n) const& {
			Poly res(vector<ll>{ (ll) QPow(f[0], P - 2) });
			int k = 1;
			while (k < n) {
				k <<= 1;
				res = res * (Poly(vector<ll>{ 2 }) - Trunc(k) * res).Trunc(k);
			}
			return res.Trunc(n);
		}
		Poly Sqrt(int n) {
			Poly res(vector<ll>{ (ll) 1 });
			int k = 1;
			while (k < n) {
				k <<= 1;
				res = (res + Trunc(k) * res.Inv(k)).Trunc(k) * QPow(2, P - 2);
			}
			return res.Trunc(n);
		}
		Poly Ln(int n) { return (Deri() * Inv(n)).Inte().Trunc(n); }
		Poly Exp(int n) {
			Poly res(vector<ll> { (ll) 1 });
			int k = 1;
			while (k < n) {
				k <<= 1;
				(res *= Poly(vector<ll>{ (ll) 1 }) - res.Ln(k) + Trunc(k)).Trunc(k);
			}
			assert(res[0] == 1);
			return res.Trunc(n);
		}
		friend Poly operator/(Poly f, const Poly &g) {
			Poly f_R = f.Reverse(), g_R = g.Reverse();
			Poly q = (f_R * g_R.Inv((int) f.size() - (int) g.size() + 1)).Trunc((int) f.size() - (int) g.size() + 1).Reverse();
			return q;
		}
		friend Poly operator%(Poly f, const Poly g) { return (f - (f / g) * g).Trunc((int) g.size() - 1); }
	};
}
using POLY::Poly;
const int N = 1e5 + 10, M = 1e7 + 10;
ll QPow(ll a, ll b) {
	ll res = 1;
	for (; b; b >>= 1, a = a * a % P) {
		if (b & 1) {
			res = res * a % P;
		}
	}
	return res;
}
int n, m, s;
int a[N];
ll fac[M], inv[M], ifac[M];
void Init(int n) {
	fac[0] = inv[1] = fac[1] = ifac[0] = ifac[1] = 1;
	for (int i = 2; i <= n; i++) {
		fac[i] = fac[i - 1] * i % P;
		inv[i] = (P - P / i) * inv[P % i] % P;
		ifac[i] = ifac[i - 1] * inv[i] % P;
	}
}
ll C(int n, int m) {
	return fac[n] * ifac[m] % P * ifac[n - m] % P;
}
int main() {
	POLY::Init();
	scanf("%d%d%d", &n, &m, &s);
	Init(max(m, n));
	for (int i = 0; i <= m; i++) {
		scanf("%d", a + i);
	}
	int t = min(m, n / s);
	Poly f(t + 1), g(t + 1);
	for (int i = 0; i <= t; i++) {
		f[i] = a[i] * ifac[i] % P;
		g[i] = (i & 1) ? P - ifac[i] : ifac[i];
	}
	Poly h = f * g;
	ll iv = 1, ans = 0;
	for (int i = 0, j = 0; i <= t; i++, iv = iv * ifac[s] % P, j += s) {
		(ans += C(m, i) * C(n, j) % P * QPow(m - i, n - j) % P * fac[j] % P * iv % P * fac[i] % P * h[i]) %= P;
	}
	printf("%lld\n", ans);
	return 0;
}
```
