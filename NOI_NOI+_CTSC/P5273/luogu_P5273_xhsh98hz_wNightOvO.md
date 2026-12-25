# 多项式快速幂

[P5245 【模板】多项式快速幂](https://www.luogu.com.cn/problem/P5245)。

[P5273 【模板】多项式幂函数（加强版）](https://www.luogu.com.cn/problem/P5273)。

给出一个多项式 $f(x)$ 和一个数 $k \le 10^{10^5}$，求 $g(x)$ 满足 $g(x) \equiv f^k(x) \pmod{x^n}$，系数对 $p=998244353$ 取模。

$f^k(x)\equiv e^{k\times \ln f(x)}\pmod{x^n}$，但是由于 $k$ 非常大，我们要将 $k$ 取模后再运算。

考虑一个恒等式 $(a+b)^p\equiv a^p+b^p\pmod{p}$，其中 $p$ 为质数，$a,b$ 均为整数。证明：考虑二项式定理 $(a+b)^p=\sum_{k=0}^p \binom{p}{k}a^kb^{p-k}$，$\binom{p}{k} = \frac{p!}{k!(p-k)!}$ 为整数，又因为 $p$ 为质数，对于 $0\lt k\lt p$ 有 $k\lt p,p-k\lt p$，故 $p\mid \binom{p}{k},0\lt k\lt p$，故 $(a+b)^p\equiv a^p+b^p\pmod{p}$。

则 $f^p(x)\equiv (\sum_{i=0}^{+\infty} f[i]x^i)^p\equiv \sum_{i=0}^{+\infty} (f[i]^px^{ip})\pmod {x^n}$，由于通常有 $p\ge n$，则对于 $i \ge 1$，有 $ip\ge n$，故 $f^p(x)\equiv f[0]^p\equiv f[0]\pmod{x^n}$，最后一步由费马小定理得到。

由上面的推论可以知道当 $f[0]=1$ 的时候 $k$ 直接对 $p$ 取模就行，那 $f[0]\ne 1$ 的时候呢？我们知道多项式自然对数（多项式 $\ln$）只在 $f[0]=1$ 的时候有定义，所以我们要想办法转换成 $f[0]=1$ 的形式。

如果 $f[0]\ne 0$，我们可以把多项式的每一项都除以 $f[0]$，即 $f^k(x)=(\frac{f(x)}{f[0]})^kf[0]^k$。但是 $f[0]=0$ 不就炸了吗，我们不妨找到最小的 $t$ 使得 $f[t]\ne 0$，那么此时对于 $0\le i\le t-1$，$f[i]=0$，则也有 $f^k[i]=0$，所以我们可以先降幂，把这一项挪到 $f[0]$ 的位置，处理完之后再挪回去就行，则

$$
\Large{
f^k(x)=(\frac{f(x)}{x^tf[t]})^kx^{kt}f[t]^k
}
$$

注意当 $f[0]=0$ 且 $k \ge n$ 时要特判，此时全部都是 $0$。

其它情况下，$f[t]^k$ 中的 $k$ 运用费马小定理应该对 $p-1$ 取模，其它 $k$ 对 $p$ 取模。

时间复杂度 $O(n\log n)$。

#### 代码实现

```cpp
void move (int n, const LL *A, LL *B, LL x) {
	for(int i = 0; i <= n-1; i ++) {
		if(0 <= i-x && i-x <= n-1) B[i] = A[i-x];
		else B[i] = 0;
	}
}
void power (int n, const LL *A, LL *po, const LL k_p, const LL k_p_1) {
	int t = 0;
	while(t < n-1 && A[t] == 0) ++ t;
	const LL inv_t = get_pow(A[t], MOD-2), tk = get_pow(A[t], k_p_1);
	move(n, A, po, -t);
	LL lis1[MAX_2_S*2] = {}, lis2[MAX_2_S*2] = {};
	for(int i = 0; i <= n-1; i ++) {
		po[i] = po[i] * inv_t % MOD;
	}
	ln(n, po, lis1);
	for(int i = 0; i <= n-1; i ++) {
		lis1[i] = lis1[i] * k_p % MOD;
	}
	exp(n, lis1, lis2);
	for(int i = 0; i <= n-1; i ++) {
		lis2[i] = lis2[i] * tk % MOD;
	}
	move(n, lis2, po, k_p*t);
}
```
