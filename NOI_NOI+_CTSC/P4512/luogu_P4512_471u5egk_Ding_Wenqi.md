## 题意

给定 $n$ 次多项式 $f(x)$ 和 $m$ 次多项式 $g(x)$（$m<n$），求两个多项式 $Q(x)$ 和 $R(x)$，使得 $Q(x)$ 次数为 $n-m$，$R(x)$ 次数小于 $m$，且 $f(x)=g(x)Q(x)+R(x)$。

## 分析

不难发现，如果可以消除 $R(x)$ 的影响，就可以用多项式求逆解决。

考虑构造变换 $$f^R(x)=x^nf\left(\dfrac 1 x\right)$$。这实质就是翻转 $f(x)$ 的系数。

:::info[证明]
设 $f(x)=\sum\limits_{i=0}^na_ix^i$，则

$$f^R(x)=x^n\sum_{i=0}^na_ix^{-i}=\sum_{i=0}^na_ix^{n-i}=\sum_{i=0}^na_{n-i}x^i$$
:::

将 $f(x)=g(x)Q(x)+R(x)$ 中的 $x$ 全部替换为 $\dfrac 1 x$，并在两边同乘 $x^n$，得

$$x^nf\left(\frac 1 x\right)=x^mg\left(\frac 1 x\right)x^{n-m}Q\left(\frac 1 x\right)+x^{n-m+1}x^{m-1}R\left(\frac 1 x\right)$$

$$f^R(x)=g^R(x)Q^R(x)+x^{n-m+1}R^R(x)$$

由于 $R^R(x)$ 前有系数 $x^{n-m+1}$，那么两边同时对 $x^{n-m+1}$ 取模即可消除 $R(x)$ 的影响。由于 $Q^R(x)$ 的次数为 $n-m$，所以 $Q(x)$ 不会受到影响。

$$f^R(x)\equiv g^R(x)Q^R(x)\pmod{x^{n-m+1}}$$

$$Q^R(x)\equiv f^R(x)(g^R)^{-1}(x)\pmod{x^{n-m+1}}$$

用多项式求逆解决。求出 $Q(x)$ 后代回原式，得

$$R(x)=f(x)-g(x)Q(x)$$

时间复杂度 $\mathcal O(n\log n)$。

## 代码

```cpp line-numbers
void Div(int q[], int r[], int f[], int n, int g[], int m)
{
	reverse(f, f + n + 1);
	reverse(g, g + m + 1);
	Inverse(q, g, n - m + 1);
	int len = 1 << 32 - __builtin_clz(n * 2 - m + 1);
	NTT(f, len, 1);
	NTT(q, len, 1);
	for (int i = 0; i < len; i++)
		q[i] = (ll)q[i] * f[i] % mod;
	NTT(f, len, -1);
	NTT(q, len, -1);
	memset(q + n - m + 1, 0, sizeof (int) * n);
	reverse(q, q + n - m + 1);
	reverse(f, f + n + 1);
	reverse(g, g + m + 1);
	len = 1 << 32 - __builtin_clz(n + 1);
	NTT(q, len, 1);
	NTT(g, len, 1);
	for (int i = 0; i < len; i++)
		r[i] = (ll)q[i] * g[i] % mod;
	NTT(r, len, -1);
	NTT(g, len, -1);
	NTT(q, len, -1);
	for (int i = 0; i <= n; i++)
		r[i] = (f[i] - r[i] + mod) % mod;
}
```
