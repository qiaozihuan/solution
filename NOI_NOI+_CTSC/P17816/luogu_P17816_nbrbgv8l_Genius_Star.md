宝宝题。

### 思路：

首先有 $s(n)$ 表示 $\bigoplus\limits_{i \le n} i$，容易得到：

$$s(n) = \begin{cases} n & n \bmod 4 = 0 \\ 1 & n \bmod 4 = 1 \\ n + 1 & n \bmod 4 = 2 \\ 0 & n \bmod 4 = 3\end{cases}$$

再设：

$$F(t, r) = \sum_{1 \le k \le t} \sum_{i \le r} s(i^k)$$

于是答案就是 $F(t, y) - F(t, x - 1)$，考虑怎么求 $F(t, r)$，显然是对 $i \bmod 4$ 进行分讨：

- 当 $i \bmod 4 = 0$ 时，显然 $i^k \bmod 4 = 0$，于是贡献是：

$$\sum_{1 \le k \le t} \sum_{0 \le i \le \lfloor \frac{r}{4} \rfloor} (4i)^k$$

- 当 $i \bmod 4 = 1$ 时，显然 $i^k \bmod 4 = 1$，于是贡献是：

$$t(\lfloor \frac{r - 1}{4} \rfloor + [r \ge 1])$$

- 当 $i \bmod 4 = 2$ 时，显然 $i^k \bmod 4 = 0(k \ge 2)$，于是贡献是：

$$\sum_{0 \le k \le t} \sum_{0 \le i \le \lfloor \frac{r - 2}{4} \rfloor} (4i + 2)^k$$

- 当 $i \bmod 4 = 3$ 时，有 $i^{2k} \bmod 4 = 1, i^{2k + 1} \bmod 4 = 3$，于是只有 $k$ 是偶数有贡献：

$$\lfloor \frac{t}{2} \rfloor (\lfloor \frac{r - 3}{4} \rfloor + [r \ge 3])$$

于是只需要考虑求 $f_k = \sum_{0 \le i \le R} (4i + w)^k$ 这种形式的，考虑生成函数，定义：

$$\begin{aligned} F(x) &= \sum_{k \ge 0} \left(\sum_{0 \le i \le R} (4i + w)^k \right)\frac{x^k}{k!} \\ &= \sum_{0 \le i \le R} \left(\sum_{k \ge 0} \frac{((4i + w)x)^k}{k!}\right) \\ &= \sum_{0 \le i \le R} e^{(4i + w)x} \\ &= e^{wx} \frac{e^{4x(R + 1)} - 1}{e^{4x} - 1} \\ &= e^{wx} \frac{e^{4x(R + 1)} - 1}{4x}\frac{1}{\frac{e^{4x - 1}}{4x}}\end{aligned}$$

直接上任意模数 FFT 即可（即 MTT），三模 NTT 会被卡常，时间复杂度为 $O(n \log n)$。

该做法可以做每个 $t$ 求出答案！如果不要求这个只求单个 $t$ 的话，可以直接拉插 $O(n)$ 解决。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcountll(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define mkp(x, y) make_pair(x, y)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef long double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 4e5 + 10, mod = 1e9 + 7, inv4 = 250000002;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
inline int add(int x, int y){
    return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getadd(int &x, int y){
    x = (x + y >= mod) ? (x + y - mod) : (x + y);;
}
inline int dec(int x, int y){
    return (x < y) ? (x - y + mod) : (x - y);
}
inline void getdec(int &x, int y){
    x = (x < y) ? (x - y + mod) : (x - y);
}
inline int qpow(ll a, ll b, int mod){
	a %= mod;
	int ans = 1;
	while(b){
		if(b & 1)
		  ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
const lb Pi = acos(-1.0);
class Complex{
public:
	db a, b;
	inline Complex(){
		a = b = 0;
	}
	inline Complex(db _a, db _b){
		a = _a, b = _b;
	}
	inline void Omega(int n, int k){
		a = cos(2 * Pi / n * k);
		b = sin(2 * Pi / n * k);
	}
	inline Complex operator=(const pair<db, db> &rhs){
		a = rhs.fi, b = rhs.se;
		return (*this);
	}
	inline friend Complex operator+(const Complex &A, const Complex &B){
		Complex X;
		X = mkp(A.a + B.a, A.b + B.b);
		return X;
	}
	inline friend Complex operator-(const Complex &A, const Complex &B){
		Complex X;
		X = mkp(A.a - B.a, A.b - B.b);
		return X;
	}
	inline friend Complex operator*(const Complex &A, const Complex &B){
		Complex X;
		X = mkp(A.a * B.a - A.b * B.b, A.a * B.b + A.b * B.a);
		return X;
	}
	inline Complex operator+=(const Complex &rhs){
		(*this) = (*this) + rhs;
		return (*this);
	}
	inline Complex operator*=(const Complex &rhs){
		(*this) = (*this) * rhs;
		return (*this);
	}
	inline Complex operator-=(const Complex &rhs){
		(*this) = (*this) - rhs;
		return (*this);
	}
};
namespace FFT{
	Complex Fc[N], Gc[N];
	int R[N];
	inline void tidy(Complex *A, int l, int r){
		for(int i = l; i <= r; ++i)
		  A[i].a = A[i].b = 0;
	}
	inline void copy(Complex *F, Complex *G, int n, int f){
		for(int i = 0; i < n; ++i){
			if(f & 1)
			  Fc[i] = F[i];
			if(f & 2)
			  Gc[i] = G[i];
		} 
	}
	inline void back(Complex *F, Complex *G, int n, int f){
		for(int i = 0; i < n; ++i){
			if(f & 1)
			  F[i] = Fc[i];
			if(f & 2)
			  G[i] = Gc[i];
		}
	}
	inline void FFT(Complex* A, int n){
		for(int i = 0; i < n; ++i)
		  if(i < R[i])
		    swap(A[i], A[R[i]]);
		for(int siz = 2; siz <= n; siz <<= 1){
			Complex base;
			base.Omega(siz, 1);
			for(int l = 0; l < n; l += siz){
				Complex now(1, 0);
				for(int i = 0; i < (siz >> 1); ++i){
					auto x = A[l + i], y = A[l + i + (siz >> 1)] * now;
					A[l + i] = x + y;
					A[l + i + (siz >> 1)] = x - y;
					now *= base;
				}
			}
		}
	}
	inline void IFFT(Complex* A, int n){
		FFT(A, n);
		reverse(A + 1, A + n);
		for(int i = 0; i < n; ++i)
		  A[i].a /= (db)n, A[i].b /= (db)n;
	}
	inline int getinit(int n, int m){
		int lim = 1;
		while(lim <= n + m)
		  lim <<= 1;
		for(int i = 0; i < lim; ++i)
		  R[i] = (R[i >> 1] >> 1) + (i & 1) * (lim >> 1);
		return lim;		
	}
	inline void solve(Complex* F, int n, Complex* G, int m, db* ans, int f = 0){
		int lim = getinit(n, m);
		copy(F, G, lim, f);
		tidy(F, n + 1, lim - 1), tidy(G, m + 1, lim - 1);
		FFT(F, lim);
		FFT(G, lim);
		for(int i = 0; i < lim; ++i)
		  F[i] *= G[i];
		IFFT(F, lim);
		for(int i = 0; i < lim; ++i)
		  ans[i] = F[i].a;
		back(F, G, lim, f);
	}
	inline Complex conj(const Complex &A) {
		return Complex(A.a, -A.b);
	}
	Complex A[N], B[N], P[N], Q[N], T[N];
	inline void Solve(int* F, int n, int* G, int m, int* ans){
		int w = (1 << 15);
		int lim = getinit(n, m);
		for(int i = 0; i < lim; ++i)
		  A[i] = B[i] = P[i] = Q[i] = T[i] = Complex(0, 0);
		for(int i = 0; i <= n; ++i)
		  A[i] = Complex(F[i] % w, F[i] / w);
		for(int i = 0; i <= m; ++i)
		  B[i] = Complex(G[i] % w, G[i] / w);
		FFT(A, lim), FFT(B, lim);
		for(int i = 0; i < lim; ++i){
			int j = (lim - i) & (lim - 1);
			Complex a0 = (A[i] + conj(A[j])) * Complex(0.5, 0);
			Complex a1 = (A[i] - conj(A[j])) * Complex(0, -0.5);
			Complex b0 = (B[i] + conj(B[j])) * Complex(0.5, 0);
			Complex b1 = (B[i] - conj(B[j])) * Complex(0, -0.5);
			P[i] = a0 * b0;
			Q[i] = a0 * b1 + a1 * b0;
			T[i] = a1 * b1;
		}
		IFFT(P, lim), IFFT(Q, lim), IFFT(T, lim);
		for(int i = 0; i <= n + m; ++i){
			ll c0 = (ll)(P[i].a + 0.5) % mod;
			ll c1 = (ll)(Q[i].a + 0.5) % mod;
			ll c2 = (ll)(T[i].a + 0.5) % mod;
			ans[i] = (c0 + c1 * w % mod + c2 * w % mod * w % mod) % mod;
		}
	}
	int C[N];
	inline void INV(int *F, int* G, int n){
		if(n == 1){
			G[0] = qpow(F[0], mod - 2, mod);
			return ;
		}
		INV(F, G, (n + 1) >> 1);
		int lenG = (n + 1) >> 1;
		Solve(F, n - 1, G, lenG - 1, C);
		for(int i = 0; i < n; ++i) 
		  C[i] = dec(0, C[i]);
		getadd(C[0], 2);
		Solve(G, lenG - 1, C, n - 1, G);
	}
};
ll t, x, y;
int fac[N], ifac[N], poww[N];
int X[N], T[N], iT[N], Ans[N];
// int dp[N];
inline void init(){
	fac[0] = poww[0] = 1;
	for(int i = 1; i < N; ++i){
		fac[i] = 1ll * i * fac[i - 1] % mod;
		poww[i] = 4ll * poww[i - 1] % mod;
	}
	ifac[N - 1] = qpow(fac[N - 1], mod - 2, mod);
	for(int i = N - 2; i >= 0; --i)
	  ifac[i] = 1ll * (i + 1) * ifac[i + 1] % mod;
}
inline int f(int t, ll r){
	int sum = 0;
	getadd(sum, (((r - 1) / 4) + (r >= 1)) % mod * t % mod);
	// getadd(sum, (((r - 2) / 4) + (r >= 2)) % mod);
	getadd(sum, (((r - 3) / 4) + (r >= 3)) % mod * (t >> 1) % mod);
	getdec(sum, (r / 4) % mod);
	// for(int k = 0; k <= t; ++k){
	// 	dp[k] = 0;
	// 	for(ll i = 0; i <= (r / 4); ++i)
	// 	  getadd(dp[k], qpow(4 * i, k, mod));
	// 	if(r >= 2){
	// 		for(ll i = 0; i <= ((r - 2) / 4); ++i)
	// 		  getadd(dp[k], qpow(4 * i + 2, k, mod));			
	// 	}
	// }
	int R1 = (r / 4) % mod, R2 = ((r - 2) / 4) % mod;
	int now1 = 1, base1 = (4ll * R1 % mod + 4) % mod, now2 = 1, base2 = (4ll * R2 % mod + 6) % mod;
	int now = 1;
	for(int i = 0; i <= t; ++i){
		now1 = 1ll * now1 * base1 % mod;
		if(r >= 2)
		  now2 = 1ll * now2 * base2 % mod, now = 2ll * now % mod;
		if(r >= 2)
		  X[i] = 1ll * dec(add(now1, now2), now) * inv4 % mod * ifac[i + 1] % mod;
		else
		  X[i] = 1ll * now1 * inv4 % mod * ifac[i + 1] % mod;
	}
	FFT::Solve(X, t, iT, t, Ans);
	for(int i = 0; i <= t; ++i){
		getadd(sum, 1ll * fac[i] * Ans[i] % mod);
		// cerr << 1ll * X[i] % mod << ' ' << T[i] << '\n';
	}
	return sum;
}
int main(){
	init();
	t = read(), x = read(), y = read();
	for(int i = 0; i <= t; ++i){
		T[i] = 1ll * poww[i] * ifac[i + 1] % mod;
		// cerr << i << ' ' << poww[i + 1] << '\n';
	}
	FFT::INV(T, iT, t + 1);
	write(dec(f(t, y), f(t, x - 1)));
	return 0;
}

```
