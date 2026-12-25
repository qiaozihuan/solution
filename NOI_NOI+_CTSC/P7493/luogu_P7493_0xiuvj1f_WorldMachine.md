题解区怎么都在多项式快速幂啊，其实这个题可以线性的（

设 $F(x)=\displaystyle\sum_{i=1}^mx^i$，要求的就是：
$$
\sum_{i=0}^kF(x)^i=\dfrac{1-F(x)^{k+1}}{1-F(x)}=\dfrac{(1-F(x)^{k+1})(1-x)}{1-2x+x^{m+1}}
$$
对于分子上的 $F(x)^{k+1}$，使用 [P16782](https://www.luogu.com.cn/article/2c0272yx) 的方法即可；得到分子 $P(x)$ 后，对于答案 $G(x)$，有 $g_n=p_n+2g_{n-1}-g_{n-m-1}$，可以 $\mathcal O(n)$ 递推。

代码有点难看。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll; const int N = 1e5 + 5, P = 998244353; char buf[N], *p1, *p2;
#define gc (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, N, stdin), p1 == p2) ? EOF : *p1++)
il void rd(int &x) { x = 0; char c = 0; while (c < '0' || c > '9') c = gc; while (c >= '0' && c <= '9') x = x * 10 - '0' + c, c = gc; }
int n, m, k, q, a[N], iv[N], f[N], sf[N], sif[N];
int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	rd(n), rd(m), rd(k), rd(q), k++, f[0] = sf[0] = 1;
	for (int i = 1, Sf, Sif; i <= n; i++) {
		iv[i] = i == 1 ? 1 : ll(P - P / i) * iv[P % i] % P;
		Sf = sf[i - 1] - (i >= m ? sf[i - m] : 0) + P;
		Sif = sif[i - 1] - (i >= m ? sif[i - m] : 0) + P;
		f[i] = (((ll)k * i % P * Sf - (k + 1ll) * Sif) % P + P) * iv[i] % P;
		sf[i] = sf[i - 1] + f[i], sf[i] -= sf[i] >= P ? P : 0;
		sif[i] = (sif[i - 1] + (ll)i * f[i]) % P;
	}
	for (int i = n; i; i--) f[i] = i >= k && f[i - k] ? P - f[i - k] : 0;
	f[0] = 1; for (int i = n; i; i--) f[i] -= f[i - 1], f[i] += f[i] < 0 ? P : 0;
	for (int i = 1; i <= n; i++) f[i] = (f[i] + 2ll * f[i - 1] - (i > m ? f[i - m - 1] : 0) + P) % P;
	while (q--) { int u, v; rd(u), rd(v), cout << f[abs(u - v)] << '\n'; }
}
```
