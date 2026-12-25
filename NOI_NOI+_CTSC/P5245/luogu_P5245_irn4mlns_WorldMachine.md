简单推导。
$$
\begin{aligned}
B(x)&\equiv[A(x)]^k&\pmod{x^n}\\
\ln B(x)&\equiv k\ln A(x)&\pmod{x^n}\\
B(x)&\equiv e^{k\ln A(x)}&\pmod{x^n}
\end{aligned}
$$
最重要的一点在于指数 $k$ 在 $a_0=1$ 时为何能直接对模数取模。

由于：
$$
e^{kF(x)}=\sum_{i=0}\dfrac{k^i[F(x)]^i}{i!}
$$
可以展开成一个多项式的形式，取模之后不变。
```cpp
poly pow(const poly &a, int n, int k) {
	poly b = ln(a, n);
	for (int i = 0; i < n; i++) b[i] = (ll)b[i] * k % mod;
	b = exp(b, n);
	return b;
}
```
