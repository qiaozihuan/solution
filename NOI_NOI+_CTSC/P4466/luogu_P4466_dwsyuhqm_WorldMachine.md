![](https://cdn.luogu.com.cn/upload/image_hosting/q1k3kpv2.webp?x-oss-process=image/resize,m_lfit,h_170,w_225,limit_0)

$\mathcal O(n^{5/9})$，目前最优解，不过这似乎已经成为一个典典 Trick 了来着是不是。

首先快速过一下原题的推导：
$$
\begin{aligned}
\sum_{i=1}^n\sum_{j=1}^{i-1}[(i+j)\mid ij]&=\sum_{k=1}^n\sum_{i=1}^{\lfloor n/k\rfloor}\sum_{j=1}^{i-1}[i\perp j][k(i+j)\mid k^2ij]\\
&=\sum_{k=1}^n\sum_{i=1}^{\lfloor n/k\rfloor}\sum_{j=1}^{i-1}[i\perp j][(i+j)\mid k]\\
&=\sum_{i=1}^n\sum_{j=1}^{i-1}\sum_{k=1}^{\lfloor n/i\rfloor}[i\perp j][(i+j)\mid k]\\
&=\sum_{i=1}^n\sum_{j=1}^{i-1}[i\perp j]\left\lfloor\dfrac{\lfloor n/i\rfloor}{i+j}\right\rfloor\\
&=\sum_{i=1}^{\lfloor\sqrt n\rfloor}\sum_{j=1}^{i-1}\left\lfloor\dfrac{\lfloor n/i\rfloor}{i+j}\right\rfloor\sum_{d\mid i\land d\mid j}\mu(d)\\
&=\sum_{d=1}^{\lfloor\sqrt n\rfloor}\mu(d)\sum_{i=1}^{\lfloor\sqrt n/d\rfloor}\sum_{j=1}^{i-1}\left\lfloor\dfrac{\lfloor n/id^2\rfloor}{i+j}\right\rfloor
\end{aligned}
$$
大多数题解声称直接整除分块是 $\mathcal O(n^{3/4})$ 的，不过这一算法本身就能分析到更优。

固定 $d,i$ 后，内层循环对 $l=i+j\in[i+1,2i-1]$ 整除分块，块数是 $\mathcal O\left(1+\min\left(i,\dfrac{n}{(id)^2}\right)\right)$ 的，对于固定的 $d$ 取分界点 $i_0=\left(\dfrac{n}{d^2}\right)^{1/3}$，可得复杂度为 $\mathcal O\left(\dfrac{\sqrt n}{d}+\left(\dfrac{n}{d^2}\right)^{2/3}\right)$，再对 $d\in[1,\sqrt n]$ 求和，注意 $\sum d^{-4/3}$ 收敛，可得复杂度 $\mathcal O(\sqrt n\log n+n^{2/3})$。

观察固定 $d$ 后的内层 $i,j$ 的求和，令 $m=\left\lfloor\dfrac{n}{d^2}\right\rfloor,k=i+j$，要算的是：
$$
F(m)=\sum_{i=1}^{\lfloor\sqrt m\rfloor}\sum_{k=i+1}^{2i-1}\left\lfloor\dfrac m{ik}\right\rfloor
$$
组合意义是统计满足 $1\le i<k<2i$ 且 $ikc\le m$ 的正整数三元组 $(i,k,c)$ 的个数，原本的算法相当于先枚举 $i$，再用整除分块统计 $(k,c)$。

类似 Dirichlet 双曲线法，如果先固定 $c$，令 $X=\left\lfloor\dfrac mc\right\rfloor$，那么满足 $1\le i<k<2i$ 且 $ik\le X$ 的 $(i,k)$ 个数为：
$$
G(X)=\sum_{i=1}^{\lfloor\sqrt X\rfloor}\max\left(0,\min\left(2i-1,\left\lfloor\dfrac Xi\right\rfloor\right)-i\right)
$$
当 $i(2i-1)\le X$，即 $i\le i_0:=\left\lfloor\dfrac{1+\sqrt{1+8X}}{4}\right\rfloor\approx\sqrt{\dfrac X2}$ 时，每一项的值就是 $(2i-1)-i=i-1$，可以直接 $\mathcal O(1)$ 等差数列求和。

当 $i_0<i\le i_1:=\lfloor\sqrt X\rfloor$ 时，每一项的值是 $\left\lfloor\dfrac Xi\right\rfloor-i$，于是有：
$$
G(x)=\dfrac12(i_0(i_0-1)-(i_0+i_1+1)(i_1-i_0))+\sum_{i=i_0+1}^{i_1}\left\lfloor\dfrac Xi\right\rfloor
$$
而 $F(m)=\displaystyle\sum_{c=1}^mG\left(\left\lfloor\dfrac mc\right\rfloor\right)$，这样当 $i\le m^{1/3}$ 时枚举 $i$，$i>m^{1/3}$ 时 $c\le m/(2i^2)<m^{1/3}$，此时枚举 $c$，这样也能得到一个 $\mathcal O(n^{1/3})$ 的算法，且常数更小。

同时注意到朴素枚举 $(i,k)$ 预处理出 $G(1\cdots Y)$ 的复杂度就是 $\mathcal O\left(\displaystyle\sum_{i=1}^{\lfloor\sqrt Y\rfloor}i^2\right)=\mathcal O(Y)$ 的。

考虑用 DIVCNT1 中的双曲线拟合法进一步优化复杂度，这里要求和的区间都满足 $L\ge i_0\approx(X/2)^{1/2}>X^{1/3}$，因此省去了 $i\le X^{1/3}$ 的朴素遍历部分，且步数的渐进级别为：
$$
\mathcal O\left(\int_L^R\left(\dfrac X{t^3}\right)^{1/3}\text{d}t\right)=\mathcal O\left(X^{1/3}\ln\dfrac RL\right)
$$
而在上面的算法中可以看到，在需要调用双曲线拟合法时，传入的区间 $[L,R]$ 都满足 $R\le 2L$，因此 $\ln\dfrac RL$ 是常数，复杂度是严格的 $\mathcal O(X^{1/3})$。

设定阈值 $Y$，$\mathcal O(Y)$ 预处理出 $G(1\cdots Y)$，计算 $F(m)$ 时，若 $X=\left\lfloor\dfrac mc\right\rfloor\le Y$，直接查表返回，这部分所有 $d$ 的整除分块耗时 $\mathcal O(\sqrt n\log n)$；否则 $X>Y$，此时有 $d^2c\le n/Y$，用双曲线拟合法计算 $G(X)$，这部分时间复杂度为：
$$
\begin{aligned}
\mathcal O\left(\sum_{d^2c\le n/Y}\left(\dfrac n{d^2c}\right)^{1/3}\right)&=\mathcal O\left(\sum_{d=1}^{\sqrt{n/Y}}\left(\dfrac n{d^2}\right)^{1/3}\sum_{c=1}^{n/d^2Y}c^{-1/3}\right)\\
&=\mathcal O\left(\dfrac n{Y^{2/3}}\sum_{d\ge 1}\dfrac1{d^2}\right)=\mathcal O\left(\dfrac n{Y^{2/3}}\right)
\end{aligned}
$$
故总复杂度为 $\mathcal O\left(Y+\dfrac n{Y^{2/3}}\right)$，取 $Y=\mathcal O(n^{3/5})$ 可得最优复杂度 $\mathcal O(n^{3/5})$。

还能不能更给力一点？

重新考察固定 $d$ 后的三元组计数 $1\le i<k<2i\land ikc\le m$，取分界点 $B=\lfloor m^{1/3}\rfloor$，把所有合法三元组按照 $i\le B$ 和 $i>B$ 拆成两部分。

对于 $i\le B$，要计算 $\displaystyle{\sum_{i=1}^B\sum_{k=i+1}^{2i-1}\left\lfloor\dfrac{\lfloor m/i\rfloor}{k}\right\rfloor}$，固定 $i$，令 $v=\left\lfloor\dfrac mi\right\rfloor$，内层是对 $k\in[i+1,2i-1]$ 求 $\left\lfloor\dfrac vk\right\rfloor$ 之和，注意到当 $i\ge m^{1/4}$ 时，必然有 $k>i\ge(m/i)^{1/3}=v^{1/3}$，那么对于 $i<m^{1/4}$ 朴素枚举 $k$，耗时 $\mathcal O(m^{1/2})$；对于 $m^{1/3}\le i\le m^{1/3}$，区间 $[i+1,2i-1]$ 完全在 $v^{1/3}$ 的右侧，调用一次双曲线拟合法，单次耗时 $\mathcal O(v^{1/3})$，对所有 $i\le m^{1/3}$ 求和：
$$
\mathcal O\left(\sum_{i=m^{1/4}}^{m^{1/3}}\left(\dfrac mi\right)^{1/3}\right)=\mathcal O(m^{1/3}\cdot(m^{1/3})^{2/3})=\mathcal O(m^{5/9})
$$
对于 $i>B$，因为 $k>i>B$，所以 $c\le\left\lfloor\dfrac{m}{(B+1)(B+2)}\right\rfloor<m^{1/3}$，改为枚举 $c\in[1,m^{1/3}]$，令 $X=\left\lfloor\dfrac mc\right\rfloor$，用 $G(X)$ 的式子（这里下界要和 $B+1$ 取 $\max$）统计满足 $i>B$ 的 $(i,k)$ 个数。

此时求和区间内的 $i>B\approx m^{1/3}\ge X^{1/3}$，同样完全在 $X^{1/3}$ 的右侧，对每个 $c$ 调用双曲线拟合法耗时 $\mathcal O((m/c)^{1/3})$，对所有 $c\le m^{1/3}$ 求和：
$$
\mathcal O\left(\sum_{c=1}^{m^{1/3}}\left(\dfrac mc\right)^{1/3}\right)=\mathcal O(m^{1/3}\cdot(m^{1/3})^{2/3})=\mathcal O(m^{5/9})
$$
综上所述，单次计算 $F(m)$ 的时间复杂度做到了 $\mathcal O(m^{5/9})$，再对最外层的 $d\in[1,\sqrt n]$ 求和：
$$
\sum_{d=1}^{\sqrt n}\mathcal O\left(\left(\dfrac n{d^2}\right)^{5/9}\right)=\mathcal O\left(n^{5/9}\sum_{d=1}^{\sqrt n}d^{-10/9}\right)=\mathcal O(n^{5/9})
$$
因此总时间复杂度 $\mathcal O(n^{5/9})$，空间复杂度为线性筛 $\mu(d)$ 所需的 $\mathcal O(\sqrt n)$。

代码写出来带个十几倍常数的样子，毕竟有个 $\zeta\left(\dfrac{10}9\right)$ 摆在这里。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int N = 46345;
int n, B, fc[N], mu[N]; ll ans;
void sieve(int n) {
	mu[1] = 1; basic_string<int> p;
	for (int i = 2, k; i <= n; i++) {
		!fc[i] && (p += (fc[i] = i), mu[i] = -1);
		for (int x : p)
			if ((k = i * x) > n) break;
			else if (x == fc[i]) { fc[k] = x; break; }
			else fc[k] = x, mu[k] = -mu[i];
	}
}
il ll flos(int X, int L, int R) {
	if (L > R) return 0; ll ret = 0;
	int x = R, y = X / x + 1, cut = max(L, (int)cbrt(2.0 * X));
	if (x <= cut) { for (int i = L; i <= R; i++) ret += X / i; return ret; }
	static pair<int, int> st[128];
	int tp = 0, s = max(0, (X / (x - 1)) - y);
	st[++tp] = {1, 0}, st[++tp] = {s, 1};
	while (x > cut) {
		int ry = 0, rx = 1;
		while (tp > 1 && ll(y + st[tp].first) * (x - st[tp].second) <= X)
			ry = st[tp].first, rx = st[tp].second, tp--;
		int ly = st[tp].first, lx = st[tp].second;
		while (1) {
			int my = ly + ry, mx = lx + rx;
			if (x <= mx) break;
			if (ll(y + my) * (x - mx) > X) st[++tp] = {ly = my, lx = mx};
			else if ((ll)X * lx <= ll(x - mx) * (x - mx) * ly) ry = my, rx = mx;
			else break;
		}
		if (x < cut + lx) break;
		ret += (ll)lx * y - 1 + (ll(lx - 1) * (ly - 1) >> 1);
		y += ly, x -= lx, st[++tp] = {ry, rx};
	}
	while (x >= L) ret += X / x, x--; return ret;
}
il ll calc(int m) {
	if (m < 2) return 0; ll ret = 0;
	int b = cbrt(0.25 * m) + 3; while (4ll * b * b * b > m) b--;
	for (int i = 1; i <= b; i++) ret += flos(m / i, i + 1, (i << 1) - 1);
	for (int c = 1, lc = m / ((b + 1) * (b + 2)); c <= lc; c++) {
		int X = m / c, i0 = sqrt(0.5 * X) + 2, i1 = sqrt(X) + 2;
		while ((ll)i0 * ((i0 << 1) - 1) > X) i0--;
		while ((ll)i1 * (i1 + 1) > X) i1--;
		if (b < i0) ret += ll(b + i0 - 1) * (i0 - b) >> 1;
		int L = max(b, i0) + 1, R = i1;
		if (L <= R) ret += flos(X, L, R) - (ll(L + R) * (R - L + 1) >> 1);
	}
	return ret;
}
int main() {
	cin >> n, B = sqrt(n) + 2;
	while ((ll)B * B > n) B--; sieve(B);
	for (int d = 1; d <= B; d++) mu[d] && (ans += mu[d] * calc(n / (d * d)));
	cout << ans;
}
```

事已至此，还是去整点薯条吧，嘻嘻。
