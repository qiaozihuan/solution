## 题意

给定多项式 $f(x)$，求多项式 $g(x)$，使 $g^2(x)\equiv f(x)\pmod {x^n}$。

## 分析

前置知识：

- [NTT](https://www.luogu.com.cn/problem/P3803)；
- [多项式求逆](https://www.luogu.com.cn/problem/P4238)。

考虑使用类似多项式求逆的思路，假设已经求出了对 $x^{\lceil n/2\rceil}$ 取模的答案，设其为 $g_0(x)$。有

$$g_0^2(x)\equiv f(x)\pmod{x^{\lceil n/2\rceil}}$$

移项，得

$$g_0^2(x)-f(x)\equiv0\pmod{x^{\lceil n/2\rceil}}$$

两边平方，得

$$(g_0^2(x)-f(x))^2\equiv0\pmod{x^n}$$

移项，得

$$(g_0^2(x)+f(x))^2\equiv4g_0^2(x)f(x)\pmod{x^n}$$

$$f(x)\equiv\left(\frac{g_0^2(x)+f(x)}{2g_0(x)}\right)^2\pmod{x^n}$$

两边开方，得

$$g(x)\equiv\frac{g_0^2(x)+f(x)}{2g_0(x)}\pmod{x^n}$$

$$g(x)\equiv2^{-1}g_0(x)+2^{-1}g_0^{-1}(x)f(x)\pmod{x^n}$$

递归或迭代计算。

初始时，有 $g(x)\equiv\sqrt{a_0}\equiv1\pmod x$。

时间复杂度 $T(n)=T\left(\dfrac n 2\right)+\mathcal O(n\log n)=\mathcal O(n\log n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1 << 18, mod = 998244353;
int n, f[N], g[N];
int Pow(ll a, int b)
{
	ll mul = 1;
	while (b)
	{
		if (b & 1) mul = mul * a % mod;
		a = a * a % mod;
		b >>= 1;
	}
	return mul;
}
int inverse(int x)
{
	return Pow(x, mod - 2);
}
int rev[N];
void NTT(int f[], int n, int dir)
{
	for (int i = 1; i < n; i++)
	{
		rev[i] = rev[i >> 1] >> 1;
		if (i & 1) rev[i] |= n >> 1;
	}
	for (int i = 0; i < n; i++)
		if (i < rev[i])
			swap(f[i], f[rev[i]]);
	int inv3 = inverse(3);
	for (int len = 2; len <= n; len *= 2)
	{
		ll g = Pow(dir == 1 ? 3 : inv3, (mod - 1) / len);
		for (int i = 0; i < n; i += len)
			for (int j = i, cur = 1; j < i + len / 2; j++)
			{
				int u = f[j], v = (ll)f[j + len / 2] * cur % mod;
				f[j] = (u + v) % mod;
				f[j + len / 2] = (u - v + mod) % mod;
				cur = cur * g % mod;
			}
	}
	if (dir == -1)
		for (int i = 0, inv = inverse(n); i < n; i++)
			f[i] = (ll)f[i] * inv % mod;
}
int h[N], invg[N];
void Inverse(int g[], int f[], int n)
{
	memset(g, 0, sizeof (int) * n);
	memset(h, 0, sizeof h);
	g[0] = inverse(f[0]);
	for (int len = 2; ; len *= 2)
	{
		memcpy(h, f, sizeof (int) * len);
		NTT(h, len * 2, 1);
		NTT(g, len * 2, 1);
		for (int i = 0; i < len * 2; i++)
			g[i] = (ll)g[i] * (2 - (ll)h[i] * g[i] % mod + mod) % mod;
		NTT(g, len * 2, -1);
		memset(g + len, 0, sizeof (int) * len);
		if (len >= n)
		{
			memset(g + n, 0, sizeof (int) * (len * 2 - n));
			break;
		}
	}
	memset(h, 0, sizeof h);
}
void Sqrt(int g[], int f[], int n)
{
	g[0] = sqrt(f[0]);
	ll inv2 = inverse(2);
	for (int len = 2; ; len *= 2)
	{
		Inverse(invg, g, len);
		memcpy(h, f, sizeof (int) * len);
		NTT(h, len * 2, 1);
		NTT(g, len * 2, 1);
		NTT(invg, len * 2, 1);
		for (int i = 0; i < len * 2; i++)
			g[i] = (inv2 * g[i] % mod + inv2 * invg[i] % mod * h[i] % mod) % mod;
		NTT(g, len * 2, -1);
		memset(g + len, 0, sizeof (int) * len);
		if (len >= n) break;
	}
}
int main()
{
	cin >> n;
	for (int i = 0; i < n; i++)
		cin >> f[i];
	Sqrt(g, f, n);
	for (int i = 0; i < n; i++)
		cout << g[i] << ' ';
	return 0;
}
```
