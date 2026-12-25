> 题目大意：求 $\displaystyle \prod _ {a_1 = 1} ^ m\prod _ {a_2 = 1} ^ m \dots \prod _ {a_n = 1} ^ m \text{lcm}(f_{a_1}, f_{a_2}, \cdots, f_{a_n})$，$f_i$ 为斐波那契数列的第 $i$ 项。

听说这题很有意思，过来做做。发现不会，现学的 min-max 容斥……

> 莫反、二项式反演、min-max 容斥

$$
\text{lcm}_{i = 1} ^ n a_{i} = \prod_{T \subseteq [1, n]]} \left(\gcd_{a_x \in T} x\right) ^ {(-1) ^ {|T| + 1}}
$$

这是 min-max 容斥得出来的一坨东西，我也不会证。

$$
\begin{align*}
&= \prod _ {a_1 = 1} ^ m\prod _ {a_2 = 1} ^ m \dots \prod _ {a_n = 1} ^ m \prod_{T \subseteq [1, n]} \left(\gcd_{x \in T} f_x\right) ^ {(-1) ^ {|T| + 1}} \\ &=  \prod _ {a_1 = 1} ^ m\prod _ {a_2 = 1} ^ m \dots \prod _ {a_n = 1} ^ m \prod_{T \subseteq [1, n]} f_{\left(\gcd_{x \in T} x\right)} ^ {(-1) ^ {|T| + 1}}\\
&= \prod_{d = 1} f_d ^ {\displaystyle \sum_ {a_1 = 1} ^ m \sum_ {a_2 = 1} ^ m\cdots\sum_ {a_n = 1} ^ m\sum_{T \subseteq [1, n]}\left[\gcd_{x \in T} x = d\right](-1) ^ {|T| + 1}}\\
&= \prod_{d = 1} f_d ^ {\displaystyle \sum_{i = 1} ^ n(-1) ^ {i + 1}\binom{n}{i}m^{n - i}\sum_ {a_1 = 1} ^ m \sum_ {a_2 = 1} ^ m\cdots\sum_ {a_i = 1} ^ m\left[\gcd_{j = 1} ^ {i} a_x = d\right]}\\
&= \prod_{d = 1} f_d ^ {\displaystyle \sum_{i = 1} ^ n(-1) ^ {i + 1}\binom{n}{i}m^{n - i}\sum_ {a_1 = 1} ^ {\frac{m}{d}} \sum_ {a_2 = 1} ^ {\frac{m}{d}}\cdots\sum_ {a_i = 1} ^ {\frac{m}{d}}\left[\gcd_{j = 1} ^ {i} a_x = 1\right]}\\
&= \prod_{d = 1} f_d ^ {\displaystyle \sum_{i = 1} ^ n(-1) ^ {i + 1}\binom{n}{i}m^{n - i}\sum_{e = 1} ^ {\frac{m}{d}}\mu(t)\sum_ {a_1 = 1} ^ {\frac{m}{ed}} \sum_ {a_2 = 1} ^ {\frac{m}{ed}}\cdots\sum_ {a_i = 1} ^ {\frac{m}{ed}}  1}\\
&= \prod_{d = 1} \prod_{e = 1} ^ {\frac{m}{d}} f_d ^ {\displaystyle\mu(t) \sum_{i = 1} ^ n(-1) ^ {i + 1}\binom{n}{i}m^{n - i}\left(\frac{m}{de}\right) ^ i}\\
&= \prod_{d = 1} \left(\prod_{e \mid d} f_d ^ {\mu(t)}\right) ^ {\displaystyle \sum_{i = 1} ^ n(-1) ^ {i + 1}\binom{n}{i}m^{n - i}\left(\frac{m}{d}\right) ^ i}\\
&= \prod_{d = 1} \left(\prod_{e \mid d} f_d ^ {\mu(t)}\right) ^ {m^n - \left(m - \frac{m}{d}\right)^n}\\
\end{align*}
$$

愉快啊，可以直接预处理然后数论分块就过了啊。

提一嘴，上面用到了一个 $f_{\gcd(x, y)} = \gcd(f_x, f_y)$ 的比较广为人知的结论，不会证。

这题，黑吧，莫比乌斯反演、二项式反演、最值反演（即 min-max 容斥）凑不出来一道黑嘛。

- 时间复杂度：$\mathcal{O}(P + T\sqrt{m}\log n)$，十分危险，但是时限 3s 卡卡还是能过的，$P = 37426667$。
- 空间复杂度：$\mathcal{O}(m + P)$，其实这个挺卡的，不能全开 `long long` 会超空间。

:::info[code]
```cpp
#include <bits/stdc++.h>
#define fastio
#define i64 long long
#define bw(x) (1 << x)
#define eb emplace_back
#define pii pair<int, int>
#define inf 0x3f3f3f3f3f3f3f3f
#define F(x, v) for (auto x : (v))
#define ALL(x) (x).begin(), (x).end()
#define L(i, a, b) for (register int i = (a); i <= (b); ++i)
#define R(i, a, b) for (register int i = (a); i >= (b); --i)
#define FRE(i, o) freopen(i, "r", stdin), freopen(o, "w", stdout)
using namespace std; bool bgmem;
#ifdef fastio
struct IO {
	#define ion bw(20)
	char i[ion], o[ion], *icl = i, *icr = i, *oc = o;
	__inline char gc() { return (icl == icr && (icr = (icl = i) + fread(i, 1, ion, stdin), icl == icr)) ? EOF : *icl++; }
	__inline void pc(char c) { if (oc - o == ion) fwrite(o, 1, ion, stdout), oc = o; *oc++ = c; }
	__inline void rd(auto &x) { char c; int f = 1; x = 0; while (c = gc(), c < '0' || c > '9') if (c == '-') f = -1; while ('0' <= c && c <= '9') x = (x << 1) + (x << 3) + (c ^ 48), c = gc(); x *= f; }
	__inline void pr(auto x) { int a[64], p = 0; if (x < 0) x = -x, pc('-'); do a[p++] = x % 10; while (x /= 10); while (p--) pc(a[p] + '0'); }
	IO& operator>>(char &c) { return c = gc(), *this; }
	IO& operator<<(char c) { return pc(c), *this; }
	IO& operator<<(const char *c) { while (*c) pc(*c++); return *this; }
	IO& operator>>(auto &x) { return rd(x), *this; }
	IO& operator<<(auto x) { return pr(x), *this; }
} io;
#define cin io
#define cout io
#endif
const int N = 2e7 + 1, P = 37426667;
__inline int cmax(int& x, int c) { return x = max(x, c); }
__inline int cmin(int& x, int c) { return x = min(x, c); }
int tes = 1, cas;
namespace zrh {
	i64 n; bool ip[N]; short mu[N]; int p[N], f[N], F[N], inv[P + 1], m, cnt; 
	__inline i64 fpw(i64 x, i64 y, i64 p) { 
		i64 ans = 1; 
		for (; y; y >>= 1, x = x * x % p) if (y & 1) ans = ans * x % p; 
		return ans; 
	}
    void init() {
    	mu[1] = inv[1] = f[0] = f[1] = f[2] = F[0] = 1;
    	L(i, 2, N - 1) { 
			if (!ip[i]) p[++cnt] = i, mu[i] = -1;
    		for (int j = 1; j <= cnt && i * p[j] <= N - 1; ++j) {
    			ip[i * p[j]] = 1;
    			if (i % p[j] == 0) break;
    			mu[i * p[j]] = -mu[i];
			}
		}
    	L(i, 2, P - 1) inv[i] = P - 1ll * (P / i) * inv[P % i] % P;
    	L(i, 3, N - 1) f[i] = (f[i - 1] + f[i - 2]) % P;
		L(i, 1, N - 1) F[i] = f[i];
		L(i, 1, cnt) for (int t = (N - 1) / p[i], j = t * p[i]; j >= p[i]; j -= p[i], --t) F[j] = 1ll * F[j] * inv[F[t]] % P; 
		F[0] = 1; L(i, 1, N - 1) F[i] = 1ll * F[i - 1] * F[i] % P;
	}
    void clear() {}
    void solve() {
    	cin >> n >> m;
    	i64 ans = 1, q = fpw(m, n, (P - 1));
		L(l, 1, m) {
			int t = m / l, r = m / t;
			ans = ans * fpw(F[r] * 1ll * inv[F[l - 1]] % P, q - fpw(m - t, n, (P - 1)) + (P - 1), P) % P; // 费马小定理优化指数
			l = r;
		} 
		cout << ans << "\n";
	}
}  // namespace zrh
bool edmem; signed main() {
#ifndef fastio
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#endif
	cin >> tes;
    zrh::init(); while (++cas <= tes) zrh::clear(), zrh::solve();
#ifdef fastio
	fwrite(io.o, 1, io.oc - io.o, stdout);
#endif
    cerr << "time  : " << (double)clock() / CLOCKS_PER_SEC * 1000 << "ms\n";
    cerr << "memory: " << fabs(&edmem - &bgmem) / 1024 / 1024 << "mb\n";
    return 0;
}
```
:::
