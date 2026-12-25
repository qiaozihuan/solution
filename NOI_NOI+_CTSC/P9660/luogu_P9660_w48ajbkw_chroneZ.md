还算典的一道题（？）

将排列按 $i \to p_i$ 连边，最后会形成若干置换环。考虑将询问离线后，对每个置换环计算贡献。

记置换环的大小为 $m$，考虑怎么预处理 $k \in [0, m - 1]$ 的答案。记 $\{s_m\}$ 为一有序序列，满足对于所有 $i \in [1, m - 1]$，置换环上存在一条 $s_{i - 1} \to s_i$ 的边（即从置换环上任意一点出发走 $m - 1$ 步形成的序列）。容易发现，最后需要对每个 $k$ 计算 $\sum \limits_{i = 0} ^ {m - 1} s_i s_{(i + k) \bmod m}$。如果我们断环成链，也即对于所有 $i \in [m, 2m - 1], s_i \gets s_{i - m}$，则这个式子可以化为 $\sum \limits_{i = 0} ^ {m - 1} s_i s_{i + k}$。显然的差卷积形式，因此可以 $\Theta(m \log m)$ 地完成预处理。对于一次询问 $k$，这个置换环的贡献是预处理出来的 $k \bmod m$ 处的点值。

注意预处理过后不要直接 $\mathcal{O}(q)$ 地把这个环的贡献直接加到每个询问上，因为环的数量很多时复杂度就假了。观察到一件事情，本质不同的置换环大小只会有 $\Theta(\sqrt n)$ 种，而相同大小的置换环贡献是可以直接相加的。这启发我们对于同种大小的置换环一并处理后，再将贡献加到答案上。

总时间复杂度 $\Theta(n \log n + q\sqrt n)$。

~~赛时作者因为 FFT 的精度问题吃了七发罚时，所以建议用 NTT + CRT 计算卷积。~~

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;

namespace Polynomial {
	static constexpr int N = 1 << 20; int mod, invg;
	namespace basic {
		inline int add(int x, int y) {return (x + y >= mod ? x + y - mod : x + y);}
		inline int dec(int x, int y) {return (x - y < 0 ? x - y + mod : x - y);}
		inline void ad(int &x, int y) {x = add(x, y);}
		inline void de(int &x, int y) {x = dec(x, y);}

		inline int qpow(int a, int b) {
			int r = 1;
			while(b) {
				if(b & 1) r = 1ll * r * a % mod;
				a = 1ll * a * a % mod; b >>= 1;
			}
			return r;
		}
		inline int inv(int x) {return qpow(x, mod - 2);}

		int fac[N], ifac[N];
		inline void fac_init(int n = N - 1) {
			fac[0] = 1;
			for(int i = 1; i <= n; i++)
				fac[i] = 1ll * fac[i - 1] * i % mod;
			ifac[n] = inv(fac[n]);
			for(int i = n - 1; i >= 0; i--)
				ifac[i] = 1ll * ifac[i + 1] * (i + 1) % mod;
		}
		int invx[N];
		inline void inv_init(int n = N - 1) {
			invx[1] = 1;
			for(int i = 2; i <= n; i++)
				invx[i] = 1ll * (mod - mod / i) * invx[mod % i] % mod;
		}
		inline int binom(int n, int m) {
			if(n < m || m < 0) return 0;
			return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod;
		}

		int rev[N];
		inline void rev_init(int n) {
			for(int i = 1; i < n; i++)
				rev[i] = (rev[i >> 1] >> 1) + (i & 1 ? n >> 1 : 0);
		}
	}
	using namespace basic;

	struct poly {
		vector<int> a;
		inline int size() {return (int)a.size();}
		inline void clear() {a.clear();}
		inline void resize(int n) {a.resize(n);}
		inline void Rev() {reverse(a.begin(), a.end());}
		inline int & operator [] (int x) {assert(x < size()); return a[x];}
		inline int v(int x) {return (x < size() ? a[x] : 0);}

		poly(int n = 0) {resize(n);}
		poly(vector<int> o) {a = o;}
		poly(const poly &o) {a = o.a;}

		friend poly operator * (poly x, int y) {
			vector<int> res(x.size());
			for(int i = 0; i < x.size(); i++)
				res[i] = 1ll * x[i] * y % mod;
			return poly(res);
		}
		friend poly operator + (poly x, poly y) {
			vector<int> res(max(x.size(), y.size()));
			for(int i = 0; i < res.size(); i++) 
				res[i] = add(x.v(i), y.v(i));
			return poly(res);
		}
		friend poly operator - (poly x, poly y) {
			vector<int> res(max(x.size(), y.size()));
			for(int i = 0; i < res.size(); i++) 
				res[i] = dec(x.v(i), y.v(i));
			return poly(res);
		}
		poly & operator += (poly o) {
			resize(max(size(), o.size()));
			for(int i = 0; i < size(); i++)
				ad(a[i], o.v(i));
			return (*this);
		}
		poly & operator -= (poly o) {
			resize(max(size(), o.size()));
			for(int i = 0; i < size(); i++)
				de(a[i], o.v(i));
			return (*this);
		}
		poly & operator *= (int x) {
			for(int i = 0; i < size(); i++)
				a[i] = 1ll * a[i] * x % mod;
			return (*this);
		}

		using f64 = double;
		using comp = complex<f64>;
		static void FFT(vector<comp> &f, int type) {	
			int n = f.size(); rev_init(n);
			for(int i = 1; i < n; i++)
				if(i < rev[i]) swap(f[i], f[rev[i]]);
			constexpr f64 PI = acos(-1);
			static comp wr[N]; wr[0] = {1, 0};
			for(int d = 1; d < n; d <<= 1) {
				comp wd = {cos(PI / d), type * sin(PI / d)};
				for(int i = 1; i < d; i++)
					wr[i] = wr[i - 1] * wd;
				for(int i = 0; i < n; i += d << 1) {
					for(int j = 0; j < d; j++) {
						comp x = f[i + j], y = wr[j] * f[i + j + d];
						f[i + j] = x + y, f[i + j + d] = x - y;
					}
				}
			}
			if(type == -1) 
				for(int i = 0; i < n; i++)
					f[i] /= n;
		}

		inline void NTT(int type) {
			int n = size(); rev_init(n);
			for(int i = 1; i < n; i++)
				if(i < rev[i]) swap(a[i], a[rev[i]]);
			static int gr[N]; gr[0] = 1;
			for(int d = 1; d < n; d <<= 1) {
				int gd = qpow(type == 1 ? 3 : invg, (mod - 1) / (d << 1));
				for(int i = 1; i < d; i++) gr[i] = 1ll * gr[i - 1] * gd % mod;
				for(int i = 0; i < n; i += d << 1) {
					for(int j = 0; j < d; j++) {
						int x = a[i + j], y = 1ll * gr[j] * a[i + j + d] % mod;
						a[i + j] = add(x, y), a[i + j + d] = dec(x, y);
					}
				}
			}
			if(type == -1) 
				for(int i = 0, invn = qpow(n, mod - 2); i < n; i++)
					a[i] = 1ll * a[i] * invn % mod;
		}

		friend poly operator * (poly x, poly y) {
			int L = 1, all = x.size() + y.size() - 1;
			while(L < all) L <<= 1;
			x.resize(L), y.resize(L);

			x.NTT(1); y.NTT(1);
			for(int i = 0; i < L; i++)
				x[i] = 1ll * x[i] * y[i] % mod;
			x.NTT(-1); x.resize(all);
			return x;
			/* Fast-Fourier-Transform Version:
			vector<comp> t(L);
			for(int i = 0; i < L; i++)
				t[i] = {x[i], y[i]};
			FFT(t, 1);
			for(int i = 0; i < L; i++)
				t[i] *= t[i];
			FFT(t, -1);
			poly res(all);
			for(int i = 0; i < all; i++)
				res[i] = (int)(t[i].imag() / 2 + 0.5);
			return res; */
		}
		poly & operator *= (poly x) {
			return (*this) = (*this) * x;
		}
		poly Deriv() {
			if(!size()) return poly();
			poly res(size() - 1);
			for(int i = 0; i < res.size(); i++)
				res[i] = 1ll * a[i + 1] * (i + 1) % mod;
			return res;
		}
		poly Integ() {
			if(!size()) return poly();
			poly res(size() + 1); inv_init(size());
			for(int i = 1; i < res.size(); i++)
				res[i] = 1ll * a[i - 1] * invx[i] % mod;
			return res;
		}
		poly Inv() {
			// H <- H * (2 - F * H)
			poly f, h;
			h.resize(1); h[0] = inv(a[0]);
			for(int d = 2; d < size() << 1; d <<= 1) {
				f.resize(d << 1), h.resize(d << 1);
				for(int i = 0; i < d; i++) f[i] = (*this).v(i);
				for(int i = d; i < d << 1; i++) f[i] = 0;
				f.NTT(1), h.NTT(1);
				for(int i = 0; i < d << 1; i++) h[i] = 1ll * h[i] * dec(2, 1ll * f[i] * h[i] % mod) % mod;
				h.NTT(-1);
				for(int i = d; i < d << 1; i++) h[i] = 0;
			}
			h.resize(size()); return h;
		}
		poly Ln() {
			assert(a[0] == 1);
			poly g = ((*this).Inv() * (*this).Deriv()).Integ();
			g.resize(size()); return g;
		}
	};
}
using namespace Polynomial;

constexpr int mod1 = 998244353, mod2 = 1004535809;

i64 n, q, p[N], qr[N];

int vis[N]; 
i64 res[N], ans[N];
vector<vector<int>> rec[N];

inline i64 mul(i64 x, i64 y, i64 p) {
	i64 r = 0;
	while(y) {
		if(y & 1) r = (r + x) % p;
		x = (x + x) % p, y >>= 1;
	}
	return r;
}

void solve(vector<int> s) {
	int m = s.size();
	poly f(m * 2), g(m);
	for(int i = 0; i < m; i++) {
		f[i] = f[i + m] = g[i] = s[i];
	}
	g.Rev();
	mod = mod1, invg = (mod + 1) / 3;
	poly r = f * g;
	mod = mod2, invg = (mod + 1) / 3;
	poly r2 = f * g;
	for(int i = 0; i < m; i++) {
		i64 x = r[m - 1 + i], y = r2[m - 1 + i];
		mod = mod1; i64 I1 = inv(mod2);
		mod = mod2; i64 I2 = inv(mod1);
		i64 mall = 1ll * mod1 * mod2;
		i64 z = mul(mul(x, mod2, mall), I1, mall);
		i64 w = mul(mul(y, mod1, mall), I2, mall);
		res[i] += (z + w) % mall;
	}
}

int main() {
	ios::sync_with_stdio(false); 
	cin.tie(nullptr); cout.tie(nullptr);
	
	cin >> n >> q;
	for(int i = 1; i <= n; i++) {
		cin >> p[i];
	}
	for(int i = 1; i <= q; i++) {
		cin >> qr[i];
	}
	for(int i = 1; i <= n; i++) {
		if(vis[i]) continue;
		vector<int> s; s.push_back(i); vis[i] = 1;
		int cur = p[i];
		while(cur != i) {
			s.push_back(cur); vis[cur] = 1;
			cur = p[cur];
		}
		rec[s.size()].push_back(s);
	}
	for(int i = 1; i <= n; i++) {
		if(rec[i].empty()) continue;
		for(int j = 0; j < i; j++) {
			res[j] = 0;
		}
		for(auto s : rec[i]) {
			solve(s);
		}
		for(int j = 1; j <= q; j++) {
			i64 p = qr[j]; p %= i;
			ans[j] += res[p];
		}
	}
	for(int i = 1; i <= q; i++) {
		cout << ans[i] << "\n";
	}
}
```
