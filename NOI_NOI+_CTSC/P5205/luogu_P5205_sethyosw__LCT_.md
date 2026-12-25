前置知识：多项式 exp。

## 解法

我们知道一个柿子：$k^{\frac{1}{2}\log_k x}=\sqrt x$。这个柿子对于多项式也是成立的。

因此，我们可以考虑找到一个合适的 $k$ 来使得开根更加方便。找什么 $k$ 呢？当然是 $e$ 了，因为多项式 $\ln$ 和多项式 $\exp$ 都是容易求的东西。故，我们可以得到最终的解式：

$$\sqrt{f}=\exp(\dfrac{1}{2}\ln(f))$$

于是这道题就做完了。

## 代码实现

大部分都是多项式板子。

```cpp
#include <bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;

const int N = 4e5 + 5; 
const int MOD = 998244353, G = 3, Ginv = 332748118;
const int inv2 = 499122177;
int r[N], c[N], tempa[N], tempb[N], l, lim, ta[N];
int ff[N], _f[N], _g[N], lnf[N], mres[N], lnres[N];

inline int rd()
{
	int f = 1, x = 0;
	char ch = getchar();
	for(; !isdigit(ch); ch = getchar()) if(ch == '-') f = -1;
	for(; isdigit(ch); ch = getchar()) x = x * 10 + (ch ^ 48);
	return f * x;
}

inline void wr(int x)
{
	char bf[20], t = 0;
	if(x == 0) { putchar('0'); return; }
	if(x < 0) putchar('-'), x = -x;
	while(x > 0) bf[t ++ ] = x % 10, x /= 10; 
	for(int i = t - 1; i >= 0; i -- ) putchar(bf[i] ^ 48);
}

inline int qpow(int a, int b)
{
	int res = 1;
	for(; b > 0; b >>= 1, a = (a * a) % MOD)
		if(b & 1) res = (res * a) % MOD;
	return res;
}

void NTT(int (&a)[N], int type)
{
	for(int i = 0; i < lim; i ++ )
		if(i < r[i]) swap(a[i], a[r[i]]);
	for(int i = 1; i < lim; i <<= 1)
	{
		int gn = qpow((type == 1) ? G : Ginv, (MOD - 1) / (i << 1));
		for(int j = 0, g = 1; j < lim; j += (i << 1), g = 1)
		{
			for(int k = 0; k < i; k ++, g = g * gn % MOD)
			{
				int x = a[j + k], y = a[i + j + k] * g % MOD;
				a[j + k] = (x + y) % MOD;
				a[i + j + k] = (x - y + MOD) % MOD;
			}
		}
	}
	if(type == 1) return;
	int inv = qpow(lim, MOD - 2);
	for(int i = 0; i < lim; i ++ ) a[i] = a[i] * inv % MOD;
}

void mul(int (&c)[N], int (&a)[N], int (&b)[N], int n, int m) //乘法 
{
  lim = 1, l = 0;
	while(lim <= n + m) lim <<= 1, l ++ ;
	for(int i = 0; i < lim; i ++ )
		r[i] = (r[i >> 1] >> 1) | ((i & 1) << (l - 1));
	memset(tempa, 0, sizeof tempa);
	memset(tempb, 0, sizeof tempb);
	for(int i = 0; i < n; i ++ ) tempa[i] = a[i];
	for(int i = 0; i < m; i ++ ) tempb[i] = b[i];
	NTT(tempa, 1);
	NTT(tempb, 1);
	for(int i = 0; i < lim; i ++ ) c[i] = tempa[i] * tempb[i] % MOD;
	NTT(c, -1);
}

void INV(int (&b)[N], int (&a)[N], int n) //求逆 
{
	if(n == 1) return b[0] = qpow(a[0], MOD - 2), void();
	INV(b, a, (n + 1) >> 1);
	memset(c, 0, sizeof c);
	for(int i = 0; i < n; i ++ ) c[i] = a[i];
	lim = 1, l = 0;
	while(lim <= (n << 1)) lim <<= 1, l ++ ;
	for(int i = 0; i < lim; i ++ )
		r[i] = (r[i >> 1] >> 1) | ((i & 1) << (l - 1));
	NTT(c, 1);
	NTT(b, 1);
	for(int i = 0; i < lim; i ++ )
		b[i] = ((2 - b[i] * c[i]) % MOD + MOD) % MOD * b[i] % MOD;
	NTT(b, -1);
  for(int i = n; i < lim; i ++ ) b[i] = 0, c[i] = 0;
}

void differential(int (&g)[N], int (&f)[N], int n) //求导 
{
	for(int i = 1; i < n; i ++ )
		g[i - 1] = i * f[i] % MOD;
	g[n] = 0;
}

void integral(int (&g)[N], int (&f)[N], int n) //积分 
{
	for(int i = 1; i < n; i ++ )
		g[i] = f[i - 1] * qpow(i, MOD - 2) % MOD;
	g[0] = 0;
}

void ln(int (&g)[N], int (&f)[N], int n) //对数 
{
	memset(ff, 0, sizeof ff);
	memset(_f, 0, sizeof _f);
	memset(_g, 0, sizeof _g); 
	differential(ff, f, n);
	INV(_f, f, n);
	mul(_g, _f, ff, n, n);
	integral(g, _g, n);
}

void exp(int (&g)[N], int (&f)[N], int n) //指数 
{
	if(n == 1) return g[0] = 1, void();
	exp(g, f, (n + 1) >> 1);
	ln(lnf, g, n);
	lim = 1, l = 0;
	while(lim <= (n << 1)) lim <<= 1, l ++ ;
	memset(ta, 0, sizeof ta);
	for(int i = 0; i < n; i ++ ) ta[i] = f[i];
	for(int i = n; i < lim; i ++ ) lnf[i] = ta[i] = 0;
	for(int i = 0; i < lim; i ++ )
		ta[i] = ((ta[i] - lnf[i]) % MOD + MOD) % MOD;
	ta[0] ++ ;
	mul(mres, ta, g, n, n);
	for(int i = 0; i < n; i ++ ) g[i] = mres[i];
}

void sqrt(int (&g)[N], int (&f)[N], int n) //开根 
{
	ln(lnres, f, n);
	for(int i = 0; i < n; i ++ ) lnres[i] = lnres[i] * inv2 % MOD;
	exp(g, lnres, n);
}

int n, a[N], ans[N];

signed main()
{
	n = rd();
	for(int i = 0; i < n; i ++ ) a[i] = rd();
	sqrt(ans, a, n);
	for(int i = 0; i < n; i ++ ) wr(ans[i]), putchar(' ');
	return 0;
}
```
