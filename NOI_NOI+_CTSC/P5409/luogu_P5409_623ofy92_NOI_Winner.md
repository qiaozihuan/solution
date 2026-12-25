前置知识：斯特林数、指数型生成函数、多项式基本操作。

先考虑将 $n$ 个不同元素放到一个非空圆排列的方案数：易得为 $(n-1)!$ 。

则该指数型生成函数即为：
$$
F(x) = \sum_{i >= 1} \frac{(i - 1)! x^i}{i!} = \sum_{i >= 1} \frac{x^i}{i}
$$

进一步的，我们可以得到将若干个**不同**的元素放到 $m$ 个**不同**的非空圆排列的方案数的生成函数即为 $F^m(x)$ 。

由于第一类斯特林数并不区分圆排列，所以答案为：
$$
\begin{bmatrix}
n \\
m \\
\end{bmatrix}
= \frac{n!·[x^n]F^m(x)}{m!}
$$

其中我们只需要 $F(x)$ 的前 $n + 1$ 项， $F^m(x)$ 可以用多项式快速幂求解，请看[P5273 【模板】多项式幂函数（加强版）](https://www.luogu.com.cn/problem/P5273)。

代码示例：
```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>

using namespace std;

const int maxk = 18, maxn = 1 << maxk, mod = 167772161, g = 3;
int a[maxn + 5], b[2][maxn + 5], c[2][maxn + 5], t[maxn + 5];
int x[maxn + 5], y[maxn + 5], z[maxn + 5], fact[maxn + 5];
int val1[maxk + 5], val2[maxk + 5];

inline int qp(int x, int y)
{
	int ans = 1;
	for (; y; y >>= 1)
	{
		if (y & 1)
			ans = 1ll * ans * x % mod;
		x = 1ll * x * x % mod;
	}
	return ans;
}

inline void calc_val()
{
	for (int i = 1; i <= maxk; ++i)
		val1[i] = qp(g, (mod - 1) / (1 << i));
	int inv = qp(g, mod - 2);
	for (int i = 1; i <= maxk; ++i)
		val2[i] = qp(inv, (mod - 1) / (1 << i));
}

void ntt(int* a, int k, int tp)
{
	if (!k)
		return;
	
	for (int i = 0; i < 1 << k; ++i)
		t[i] = a[i];
	for (int i = 0; i < 1 << k; ++i)
		if (i & 1)
			a[(1 << (k - 1)) + (i >> 1)] = t[i];
		else
			a[i >> 1] = t[i];
	ntt(a, k - 1, tp); ntt(a + (1 << (k - 1)), k - 1, tp);
	
	int cur = 1, w = 1 == tp ? val1[k] : val2[k];
	for (int i = 0; i < 1 << k; ++i)
		t[i] = a[i];
	for (int i = 0; i < 1 << (k - 1); ++i, cur = 1ll * cur * w % mod)
	{
		a[i] = (t[i] + 1ll * cur * t[i + (1 << (k - 1))] % mod) % mod;
		a[i + (1 << (k - 1))] = (t[i] - 1ll * cur * t[i + (1 << (k - 1))] % mod + mod) % mod;
	}
}

inline void mul(int* a, const int* b, int k)
{
	memset(x, 0, sizeof(int) * (1 << k));
	memset(y, 0, sizeof(int) * (1 << k));
	for (int i = 0; i < 1 << (k - 1); ++i)
		x[i] = a[i];
	for (int i = 0; i < 1 << (k - 1); ++i)
		y[i] = b[i];
	
	ntt(x, k, 1); ntt(y, k, 1);
	for (int i = 0; i < 1 << k; ++i)
		x[i] = 1ll * x[i] * y[i] % mod;
	ntt(x, k, -1);
	
	int inv = qp(1 << k, mod - 2);
	for (int i = 0; i < 1 << k; ++i)
		a[i] = 1ll * x[i] * inv % mod;
}

inline int get_inv(const int* a, int n)
{
	c[0][0] = qp(a[0], mod - 2);
	int u = 1, k = 0;
	
	for (; 1 << k < n; ++k, u ^= 1)
	{
		memset(c[u], 0, sizeof(int) * (1 << (k + 1)));
		for (int i = 0; i < 1 << k; ++i)
			c[u][i] = (c[u ^ 1][i] << 1) % mod;
		mul(c[u ^ 1], c[u ^ 1], k + 1);
		mul(c[u ^ 1], a, k + 2);
		for (int i = 0; i < 1 << (k + 1); ++i)
			c[u][i] = (c[u][i] - c[u ^ 1][i] + mod) % mod;
	}
	
	u ^= 1;
	for (int i = n; i < 1 << k; ++i)
		c[u][i] = 0;
	
	return u;
}

inline void get_ln(int* a, const int* b, int n)
{
	for (int i = 0; i < n; ++i)
		z[i] = b[i];
	for (int i = 0; i < n - 1; ++i)
		z[i] = 1ll * z[i + 1] * (i + 1) % mod;
	z[n - 1] = 0;
	int u = get_inv(b, n);
	
	int k = 0;
	while (1 << k < n)
		++k;
	
	for (int i = n; i < 1 << k; ++i)
		z[i] = c[u][i] = 0;
	mul(z, c[u], k + 1);
	
	for (int i = n; i < 1 << (k + 1); ++i)
		z[i] = 0;
	for (int i = n - 1; i > 0; --i)
		z[i] = 1ll * qp(i, mod - 2) * z[i - 1] % mod;
	z[0] = 0;
	for (int i = 0; i < n; ++i)
		a[i] = z[i];
}

inline int read()
{
	char ch;
	while ((ch = getchar()) && (ch < '0' || ch > '9'));
	int ans = ch - '0';
	while ((ch = getchar()) && ch >= '0' && ch <= '9')
		ans = (10ll * ans % mod + (ch - '0')) % mod;
	return ans;
}

inline void put(int ans)
{
	if (!ans)
	{ putchar('0'); return; }
	static int num[20], cnt;
	for (; ans; ans /= 10)
		num[++cnt] = ans % 10;
	for (; cnt; --cnt)
		putchar(num[cnt] + '0');
}

int main()
{	
	calc_val();
	int n = read(), m = read();
	fact[0] = 1; ++n;
	for (int i = 1; i < n; ++i)
		fact[i] = 1ll * fact[i - 1] * i % mod;
	for (int i = 0; i < n - 1; ++i)
		a[i] = qp(i + 1, mod - 2);
	get_ln(a, a, n);
	for (int i = 0; i < n; ++i)
		a[i] = 1ll * a[i] * m % mod;
		
	b[0][0] = 1;
	int u = 1, k = 0;
	for (; 1 << k < n; ++k, u ^= 1)
	{
		memset(b[u], 0, sizeof(int) * (1 << (k + 1)));
		for (int i = 0; i < 1 << k; ++i)
			b[u][i] = b[u ^ 1][i];
		get_ln(b[u ^ 1], b[u], 1 << (k + 1));
		for (int i = 1; i < 1 << (k + 1); ++i)
			b[u ^ 1][i] = (mod - b[u ^ 1][i]) % mod;
		b[u ^ 1][0] = (mod + 1 - b[u ^ 1][0]) % mod;
		for (int i = 0; i < 1 << (k + 1); ++i)
			b[u ^ 1][i] = (b[u ^ 1][i] + a[i]) % mod;
		mul(b[u], b[u ^ 1], k + 2);
		for (int i = 1 << (k + 1); i < 1 << (k + 2); ++i)
			b[u][i] = 0;
	}
	
	u ^= 1; --n;
	for (int i = n; i >= m; --i)
		b[u][i] = b[u][i - m];
	for (int i = 0; i <= min(m - 1, n); ++i)
		b[u][i] = 0;
	
	int inv = qp(fact[m], mod - 2);
	for (int i = 0; i <= n; ++i)
	{ put(1ll * b[u][i] * inv % mod * fact[i] % mod); putchar(' '); }
	puts("");
	
	return 0;
}
```
