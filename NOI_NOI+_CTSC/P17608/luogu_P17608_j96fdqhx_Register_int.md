先来看原问题怎么做。有一个重要观察是最短距离不会超过 $2$。具体地：

- 若能一步到达，则答案为 $1$。
- 否则，若 $v$ 在 $u$ 子树内且 $u$ 子树外存在 $w$ 使得 $a_u>a_w>a_v$，则答案为 $2$。
- 否则不可达，答案为 $0$。

答案为 $2$ 时可以进行一个小容斥，计算所有满足 $a_u>a_w>a_v$ 的 $w$ 都在 $u$ 子树内的情况。那么我们的瓶颈在于求出：

- 对于 $n,m$，满足 $u$ 子树内包含 $v$ 与给定的 $m$ 个点的 $n$ 点有标号有根树个数。

考虑枚举 $u$ 子树的大小 $i$，将该子树的形态确定，钦定其为叶子，再用 prufer 序列挂点，可以得到答案为：

$$g_m=\sum^n_{i=m+2}\dbinom{n-m-2}{i-m-2}i^{i-2}(n-i)^{n-i}$$

设 $f_i=i^{i-2}(n-i)^{n-i}$，则答案为：

$$
\begin{aligned}
g_m&=\sum^n_{i=m+2}\dbinom{n-m-2}{i-m-2}f_i\\
&=\sum^{n-m-2}_i\dbinom{n-m-2}{i}f_{i+m+2}
\end{aligned}
$$

因此：

$$
\begin{aligned}
g_{n-m-2}&=\sum^m_i\dbinom{m}if_{n+i-m}\\
&=m!\sum^m_i\frac1{i!}\frac{f_{n-(m-i)}}{(m-i)!}
\end{aligned}
$$

一次卷积即可。这部分时间复杂度 $\mathcal{O}(n\log n)$。

考虑求答案。先朴素枚举 $a_u>a_v$，设有 $t$ 个 $w$ 满足 $a_u>a_w>a_v$，则答案为：

$$(n^{n-1}-g_0)+2(g_0-g_t)=n^{n-1}+g_0-2g_t$$

我们需要对于每个 $t$ 算出相应的对数 $c_t$。对 $a$ 排序后，我们把 $a$ 按压缩成若干个同色段，长度为 $b_1,b_2,\cdots,b_k$。那么 $c_t$ 的计算是标准的差卷积，同样一次卷积即可。总时间复杂度 $\mathcal{O}(n\log n)$。
:::info[std]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 2e5 + 10;
const int mod = 998244353, rt = 3;

inline 
int qpow(int b, int p) {
	int res = 1;
	for (; p; p >>= 1, b = (ll)b * b % mod) if (p & 1) res = (ll)res * b % mod;
	return res;
}

inline int getlen(int n) { int len = 1; for (; len < n; len <<= 1); return len; }

int urt[1 << 19];

inline 
void init_rt(int l) {
	urt[l >> 1] = 1; int x = qpow(rt, (mod - 1) / l);
	for (int i = (l >> 1) + 1; i < l; i++) urt[i] = (ll)urt[i - 1] * x % mod;
	for (int i = (l >> 1) - 1; i > 0; i--) urt[i] = urt[i << 1];
} 

inline 
void dft(vector<int> &f, int l) {
	for (int i = l >> 1; i; i >>= 1) {
		for (int j = 0; j < l; j += i << 1) {
			for (int k = j; k < j + i; k++) {
				int x = f[i + k];
				f[i + k] = (ll)(f[k] - x + mod) * urt[i + k - j] % mod;
				f[k] += x, f[k] < mod || (f[k] -= mod);
			}
		}
	}
}

inline 
void idft(vector<int> &f, int l) {
	for (int i = 1; i < l; i <<= 1) {
		for (int j = 0; j < l; j += i << 1) {
			for (int k = j; k < j + i; k++) {
				int x = (ll)f[i + k] * urt[i + k - j] % mod;
				f[i + k] = f[k] - x, f[i + k] < 0 && (f[i + k] += mod);
				f[k] += x, f[k] < mod || (f[k] -= mod);
			}
		}
	}
	int x = mod - mod / l;
	for(int i = 0; i < l; i++) f[i] = (ll)f[i] * x % mod;
	reverse(f.begin() + 1, f.end());
}

int n, a[MAXN], fac[MAXN], ifac[MAXN];

int F[MAXN], G[MAXN];

int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%d", &a[i]);
	*fac = 1;
	for (int i = 1; i <= n; i++) fac[i] = (ll)fac[i - 1] * i % mod;
	ifac[n] = qpow(fac[n], mod - 2);
	for (int i = n; i; i--) ifac[i - 1] = (ll)ifac[i] * i % mod;
	int l = getlen(n << 1); init_rt(l); vector<int> f(l), g(l);
	for (int i = 0; i < n - 1; i++) f[i] = ifac[i]; g[0] = qpow(n, n - 2);
	for (int i = 1; i < n - 1; i++) g[i] = (ll)qpow(n - i, n - i - 2) * qpow(i, i) % mod * ifac[i] % mod;
	dft(f, l), dft(g, l);
	for (int i = 0; i < l; i++) f[i] = (ll)f[i] * g[i] % mod;
	idft(f, l);
	for (int i = 0; i < n - 1; i++) F[n - i - 2] = (ll)fac[i] * f[i] % mod;
	for (int i = 0; i < l; i++) f[i] = g[i] = 0;
	sort(a + 1, a + n + 1); vector<int> b; b.emplace_back(0);
	for (int i = 1, j = 1; i <= n; i = j) {
		for (j = i; a[j] == a[i]; j++);
		b.emplace_back(j - i);
	}
	vector<int> c(b);
	for (int i = 1; i < c.size(); i++) c[i] += c[i - 1];
	for (int i = 1; i < c.size(); i++) f[n - c[i]] += b[i], f[n - c[i]] < mod || (f[n - c[i]] -= mod);
	for (int i = 1; i < c.size(); i++) g[c[i - 1]] += b[i], g[c[i - 1]] < mod || (g[c[i - 1]] -= mod);
	dft(f, l), dft(g, l);
	for (int i = 0; i < l; i++) f[i] = (ll)f[i] * g[i] % mod;
	idft(f, l);
	for (int i = 0; i < n - 1; i++) G[i] = f[n + i];
	int x = qpow(n, n - 1) + F[0], ans = 0; x < mod || (x -= mod);
	for (int i = 0; i < n - 1; i++) {
		int y = F[i] << 1; y < mod || (y -= mod);
		ans = (ans + (ll)G[i] * (x - y + mod)) % mod;
	}
	printf("%d", ans);
}
```
:::
