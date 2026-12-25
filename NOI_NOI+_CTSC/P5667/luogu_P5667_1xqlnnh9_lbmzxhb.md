[题目传送门](/problem/P5667)

# 思路：

先推一波式子：

$$\begin{aligned}
f(m)&=\sum_{i=0}^nf(i)\prod_{j=0,j\neq i}^n\frac{m-j}{i-j}\\
&=\sum_{i=0}^nf(i)\prod_{j=0,j\neq i}^n\frac{1}{i-j}\prod_{j=0,j\neq i}^n(m-j)\\
&=\sum_{i=0}^nf(i)(-1)^{n-i}\frac{1}{i!(n-i)!}\prod_{j=0,j\neq i}^n(m-j)
\end{aligned}$$

令 $k_i=f(i)(-1)^{n-i}\frac{1}{i!(n-i)!}$，则

$$f(m)=\sum_{i=0}^nk_i\prod_{j=0,j\neq i}^n\left(m-j\right)$$

容易发现 $\prod\limits_{j=0,j\neq i}^n\left(m-j\right)=\frac{\prod\limits_{j=0}^n\left(m-j\right)}{m-i}$，所以

$$\begin{aligned}
f(m)&=\sum_{i=0}^n\frac{k_i}{m-i}\prod_{j=0}^n\left(m-j\right)\\
&=\prod_{j=0}^n\left(m-j\right)\sum_{i=0}^n\frac{k_i}{m-i}
\end{aligned}$$

令 $g(m)=\sum\limits_{i=0}^n\frac{k_i}{m-i}$，则

$$f(m)=g(m)\prod_{j=0}^n(m-j)$$

因为 $\prod\limits_{j=0}^n(m-j)$ 可以在输出时再计算，因此考虑如何计算 $g(m)$。

令 $m_i=\frac{1}{m-n+i}$，则

$$\begin{aligned}
g(m)&=\sum_{i=0}^nk_i\cdot m_{n-i}\\
&=\sum_{i+j=n}k_i\cdot m_j
\end{aligned}$$

此时 $g(m)$ 就被化成了卷积的形式。

不过本题还要求 $f(m+t)(1\le t\le n)$ 的值，将其转化为 $g(m+t)$ 后，则

$$\begin{aligned}
g(m+t)&=\sum_{i=0}^nk_i\cdot m_{n-i+t}\\
&=\sum_{i+j=n+t}k_i\cdot m_j
\end{aligned}$$

此时也可用卷积求解。

时间复杂度 $\mathcal{O}(n\log n)$。

# 代码：

```cpp
#include <iostream>
#define int long long
#define rep(x, y, z) for (int x = (y); x <= (z); ++x)
using namespace std;
const int P(998244353), G(3), GI((P + 1) / G), N((1 << 20) + 5);
int mi[N], ki[N], fac[N], rev[N];
int n, m, f[N];
inline int upd(int x) {return (x%P+P)%P;}
inline int qpow(int x, int p) {
	int res(1); x %= P;
	while (p) {
		if (p & 1) res = res * x % P;
		x = x * x % P;
		p >>= 1;
	}
	return res;
}
void NTT(int *a, int len, bool inv) {
	rep (i, 0, len - 1) if (rev[i] < i) swap(a[i], a[rev[i]]);
	for (int h = 1; h < len; h <<= 1) {
		int gn(qpow(inv ? GI : G, (P - 1) / (h << 1)));
		for (int i = 0; i < len; i += h << 1) {
			int g0(1);
			for (int j = i; j < i + h; j++, g0 = upd(g0 * gn)) {
				int x(a[j]), y(upd(g0 * a[j + h]));
				a[j] = upd(x + y), a[j + h] = upd(x - y);
			}
		}
	}
	if (inv) {
		int mul(qpow(len, P - 2));
		rep (i, 0, len - 1) a[i] = upd(a[i] * mul);
	}
}
signed main() {
	cin.tie(0), cout.tie(0)->sync_with_stdio(0);
	cin >> n >> m;
	rep (i, 0, n) cin >> f[i];
	rep (i, 0, n << 1) mi[i] = qpow(m - n + i, P - 2);//预处理mi
	fac[0] = 1; rep (i, 1, n) fac[i] = upd(fac[i - 1] * i);
	rep (i, 0, n) {
	    ki[i] = qpow(fac[i] * fac[n - i], P - 2);
	    if ((n - i) & 1) ki[i] = upd(-ki[i]);
	    ki[i] = upd(ki[i] * f[i]);
	    //预处理ki
	}
	int len(1), t(-1);
	while (len < 3 * n/*这里怕炸掉，可能不用3n*/) len <<= 1, t++;
	rep (i, 0, len) rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << t);
	NTT(ki, len, 0); NTT(mi, len, 0);
	rep (i, 0, len - 1) ki[i] = upd(ki[i] * mi[i]);//做卷积
	NTT(ki, len, 1); NTT(mi, len, 1);//mi转换回来为了重复利用
	for (int i = 0, t = 1; i <= 2 * n; i++) {
		t = upd(t * (m - n + i));
		if (i >= n) cout << upd(ki[i] * t) << ' ', t = upd(t * mi[i - n]); 
	}
}
```

~~点个赞再走罢QWQ~~
