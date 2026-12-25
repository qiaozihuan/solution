根据插值公式，易得出每一个值的求值公式：
$$ f(m+i)=\sum_{k=0}^{n} f_k\prod_{j\neq k} \dfrac{m+i-j}{k-j}$$

发现对于每一个 $k$ 来讲，$\prod_{j\neq k} \dfrac{1}{k-j}$ 是和 $i$ 无关的，所以令 $g_k=f_k\prod_{j\neq k} \dfrac{1}{k-j}$。

化简为：
$$ f(m+i)=\sum_{k=0}^{n} g(k)\prod_{j\neq k} (m+i-j)$$

对于每一个 $i$ 来讲，$\prod_{j\neq k} (m+i-j)$ 的值又差不太多，不妨令 $sum(m+i)=\prod_{j=0}^{n} (m+i-j)$。

化简为：
$$ f(m+i)=sum(m+i)\sum_{k=0}^{n} \dfrac {g(k)}{m+i-k}$$

式子化简到这，做法就已经很明朗了。$sum$ 明显可以在输出答案的时候再乘上去，而后面那一部分又是一个卷积的形式，所以我们只需要一次ntt就能算出来这个东西了。

代码：
```cpp
#include <bits/stdc++.h>
#define clr(f,n) memset(f,0,sizeof(int)*(n))
#define cpy(f,g,n) memcpy(f,g,sizeof(int)*(n))
using namespace std;
const int mod = 998244353, g = 3, MAXN = 282144;
inline int ksm(int p, int q = mod - 2) {
	int base = 1;
	while (q) {
		if (q & 1) base = 1ll * base * p % mod;
		q >>= 1;
		p = 1ll * p * p % mod;
	}
	return base;
}
const int gg = ksm(g, mod - 2);
int n, f[MAXN << 1], r[MAXN << 1], tr[MAXN << 1], jie[MAXN << 1], m, inv[MAXN << 1], jjie[MAXN << 1];
inline void ntt(int*f, bool flg, int n) {
	tr[0] = 0;
	for (int i = 1; i < n; i++) {
		tr[i] = (tr[i >> 1] >> 1) | ((i & 1) ? n >> 1 : 0);
		if (i < tr[i]) swap(f[i], f[tr[i]]);
	}
	static int w[MAXN << 1];
	w[0] = 1;
	for (int p = 2; p <= n; p <<= 1) {
		int len = (p >> 1);
		int tG = ksm(flg ? g : gg, (mod - 1) / p);
		for (int i = 1; i <= len; i++) {
			w[i] = 1ll * w[i - 1] * tG % mod;
		}
		for (int k = 0; k < n; k += p) {
			for (int j = k; j < k + len; j++) {
				int tt = 1ll * w[j - k] * f[len + j] % mod;
				f[j + len] = f[j] - tt;
				if (f[len + j] < 0)f[len + j] += mod;
				f[j] = f[j] + tt;
				if (f[j] > mod)f[j] -= mod;
			}
		}
	}
}
inline void px(int *f, int *g, int n) {
	for (int i = 0; i < n; i++) {
		f[i] = 1ll * f[i] * g[i] % mod;
	}
}
inline void mul(int*f, int *g, int n, int m) {
	int nn = 1;
	while (nn < (n + m - 1)) nn <<= 1;
	static int ff[MAXN << 1], gg[MAXN << 1];
	for (int i = 0; i < n; i++) {
		ff[i] = f[i];
	}
	for (int i = 0; i < m; i++) {
		gg[i] = g[i];
	}
	for (int i = n; i < nn; i++) {
		ff[i] = 0;
	}
	for (int i = m; i < nn; i++) {
		gg[i] = 0;
	}
	ntt(ff, 1, nn);
	ntt(gg, 1, nn);
	px(ff, gg, nn);
	ntt(ff, 0, nn);
	int op = ksm(nn, mod - 2);
	for (int i = 0; i < nn; i++) {
		f[i] = (1ll * ff[i] * op) % mod;
	}
}
inline int gets(int l, int r) {
	return 1ll * jjie[r + 1 + n - m] * ksm(jjie[l + n - m]) % mod;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for (int i = 0; i <= n; i++) {
		cin >> f[i];
	}
	jie[0] = 1;
	for (int i = 1; i <= n; i++) {
		jie[i] = 1ll * jie[i - 1] * i % mod;
	}
	inv[n] = ksm(jie[n ]);
	for (int i = n - 1; i >= 0; i--) {
		inv[i] = 1ll * (i + 1) * inv[i + 1] % mod;
	}
	for (int i = 0; i <= n; i++) {
		f[i] = 1ll * f[i] * inv[i] % mod * inv[n  - i] % mod;
		if ((n - i) & 1) {
			f[i] = mod - f[i];
		}
	}
	for (int i = 0; i <= 2 * n; i++) {
		r[i] = ksm( m - n + i);
	}
	jjie[0] = 1;
	for (int i = -n; i <= n; i++) {
		jjie[i + n + 1] = 1ll * jjie[i + n] * (m + i) % mod;
	}
	mul(f, r, n + 1, 2 * n + 1);
	for (int i = 0; i <= n; i++) {
		cout << 1ll * f[i + n]*gets(m + i - n, m + i) % mod << ' ' ;
	}
}
```
