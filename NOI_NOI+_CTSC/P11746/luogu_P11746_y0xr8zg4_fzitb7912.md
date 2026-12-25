## 分析

首先 $n+m$ 是偶数答案一定是 $0$。

容斥。记 $g(x,y)$ 为钦定 $x$ 行 $y$ 列颜色完全相同的方案数，$f(x,y)$ 为恰好。

那么 $g(x,y) = \sum\limits_{X\ge x}^{}\sum\limits_{Y\ge y}^{}\binom{X}{x}\binom{Y}{y}f(X,Y)$。

有 $f(x,y) = \sum\limits_{X\ge x}^{}\sum\limits_{Y\ge y}^{}(-1)^{X-x+Y-y}\binom{X}{x}\binom{Y}{y}g(X,Y)$。

显然，$g(x,y)$ 是可以直接算出来的，有：

1. $x =0,y = 0$。$g(x,y)=2^{nm}$。
2. $x=0,y\ne 0$。$g(x,y) = \binom{m}{y}2^{y + n(m-y)}$。
3. $x\ne 0,y=0$。$g(x,y) = \binom{n}{x}2^{x + m(n-x)}$。
4. $x\ne 0, y\ne 0$。$g(x,y) = \binom{n}{x}\binom{m}{y}2^{(n-x)(m-y)+1}$。

答案为：
$$
\begin{aligned}\\
&\sum\limits_{x}^{}\sum\limits_{y}^{}[2\mid (x+y)]f(x,y)\\
&=\sum\limits_{x}^{}\sum\limits_{y}^{}[2\mid (x+y)]\sum\limits_{X\ge x}^{}\sum\limits_{Y\ge y}^{}(-1)^{X-x+Y-y}\binom{X}{x}\binom{Y}{y}g(X,Y)\\
&=\sum\limits_{X}^{}\sum\limits_{Y}^{}(-1)^{X+Y}g(X,Y)\sum\limits_{x\le X}^{}\sum\limits_{y\le Y}^{}[2\mid (x+y)](-1)^{-x-y}\binom{X}{x}\binom{Y}{y}\\
\end{aligned}
$$
那么对 $X,Y$ 的四种情况分类讨论。

---

$X=0,Y=0$。原式等于：
$$
\begin{aligned}\\
(-1)^{0+0}2^{nm}[2\mid (0 + 0)](-1)^{-0-0}\binom{0}{0}\binom{0}{0}
\end{aligned}
$$

---

$X=0,Y\ne 0$ 或 $X \ne 0,Y =0 $。以前者举例，原式等于：
$$
\begin{aligned}
&\sum\limits_{Y\ge 1}^{}(-1)^Y\binom{m}{Y}2^{Y + n(m-Y)}\sum\limits_{y\le Y}^{}[2\mid y](-1)^{-y}\binom{Y}{y}\\
&=\sum\limits_{Y\ge 1}^{}(-1)^Y\binom{m}{Y}2^{Y + n(m-Y)}\sum\limits_{y\le Y}^{}[2\mid y]\binom{Y}{y}\\
&=\sum\limits_{Y\ge 1}^{}(-1)^Y\binom{m}{Y}2^{Y + n(m-Y)}\frac{(1+1)^Y + (1-1)^Y}{2}\\
&=\sum\limits_{Y\ge 1}^{}(-1)^Y\binom{m}{Y}2^{Y + n(m-Y)}2^{Y-1}\\
\end{aligned}
$$

---

$X \ne 0,Y\ne 0$。原式等于：
$$
\begin{aligned}\\
&\sum\limits_{X\ge 1}^{}\sum\limits_{Y\ge 1}^{}(-1)^{X+Y}\binom{n}{X}\binom{m}{Y}2^{(n-X)(m-Y)+1}\sum\limits_{x\le X}^{}\sum\limits_{y\le Y}^{}[2\mid (x+y)]\binom{X}{x}\binom{Y}{y}\\
&=\sum\limits_{X\ge 1}^{}\sum\limits_{Y\ge 1}^{}(-1)^{X+Y}\binom{n}{X}\binom{m}{Y}2^{(n-X)(m-Y)+1}(\sum\limits_{x\le X}^{}\sum\limits_{y\le Y}^{}[2 \mid x \land 2\mid y]\binom{X}{x}\binom{Y}{y} + \sum\limits_{x\le X}^{}\sum\limits_{y\le Y}^{}[2 \nmid x \land 2 \nmid y]\binom{X}{x}\binom{Y}{y})\\
&=\sum\limits_{X\ge 1}^{}\sum\limits_{Y\ge 1}^{}(-1)^{X+Y}\binom{n}{X}\binom{m}{Y}2^{(n-X)(m-Y)+1}(2^{X-1}2^{Y-1}+2^{X-1}2^{Y-1})\\
&=\sum\limits_{X\ge 1}^{}\sum\limits_{Y\ge 1}^{}(-1)^{X+Y}\binom{n}{X}\binom{m}{Y}2^{(n-X)(m-Y)+1}2^{X+Y-1}\\
&=\sum\limits_{X\ge 1}^{}(-1)^{X}2^x\binom{n}{X}\sum\limits_{Y\ge 1}^{}(-1)^Y\binom{m}{Y}(2^{n-X})^{m-Y}2^Y\\
&=\sum\limits_{X\ge 1}^{}(-1)^{X}2^x\binom{n}{X}\sum\limits_{Y\ge 1}^{}(-2)^Y(2^{n-X})^{m-Y}\binom{m}{Y}\\
&=\sum\limits_{X\ge 1}^{}(-1)^{X}2^x\binom{n}{X}((2^{n-X}-2)^m-(2^{n-X})^{m})\\
\end{aligned}
$$

---

整体时间复杂度 $O(Tn\log n)$。

## 代码

```cpp
const int N = 2e6 + 10, mod = 998244353;
int n, m;
int fac[N], inv[N], __[N];

il void add(int &x, int y){ x = (x + y) % mod; }
il void init(){
	fac[0] = 1;
	UU(i, 1, N) fac[i] = fac[i - 1] * i % mod;
	UU(i, 0, N) inv[i] = qmi(fac[i], mod - 2, mod);
	__[0] = 1;
	UU(i, 1, N) __[i] = __[i - 1] * 2 % mod;
	return ;
}
il int C(int n, int m){
	if(n < m || m < 0) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}

il void solve(){ 
	n = rd, m = rd;
	if((n + m) % 2 == 0) return puts("0"), void(0);
	int res = qmi(2, n * m, mod);
	U(y, 1, m){
		int D = ((y & 1) ? mod - 1 : 1) * C(m, y) % mod * qmi(2, y + n * (m - y), mod) % mod * __[y - 1] % mod;
		add(res, D);
	}
	U(x, 1, n){
		int D = ((x & 1) ? mod - 1 : 1) * C(n, x) % mod * qmi(2, x + m * (n - x), mod) % mod * __[x - 1] % mod;
		add(res, D);
	}
	U(x, 1, n){
		int D = ((x & 1) ? mod - 1 : 1) * __[x] % mod * C(n, x) % mod;
		int V = (qmi((__[n - x] - 2 + mod) % mod, m, mod) - qmi(__[n - x], m, mod) + mod) % mod;
		add(res, D * V % mod);
	}
	cout << res << "\n";
	return ;
}
```
