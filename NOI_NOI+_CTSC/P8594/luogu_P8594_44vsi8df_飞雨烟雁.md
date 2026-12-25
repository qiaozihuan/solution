原题链接：[P8594 「KDOI-02」一个仇的复](https://www.luogu.com.cn/problem/P8594)。

关于这道题 GF 的代数推导，可以看 NaCly_Fish 的[这篇 blog](https://www.luogu.com.cn/article/95toziix)。本题解主要提供两种「提取多元有理分式的系数」的方法。

根据链接里的推导可知，答案等于：

$$[x^ny^k]\dfrac{1-x-2xy}{1-x(1+3y+y^2)+x^2(y+2y^2)}$$

下面介绍两种系数提取的方法。

------------

### 法一：矩阵快速幂

我们设：

$$\dfrac{1-x-2xy}{1-x(1+3y+y^2)+x^2(y+2y^2)}=\sum_{n=0}^\infty F_n(y)x^n$$

则有如下递推式：

$$F_n=\begin{cases}1&n=0\\
y^2+y&n=1\\
(1+3y+y^2)F_{n-1}-(y+2y^2)F_{n-2}&n\ge 2\end{cases}$$

可以写出如下矩阵形式：

$$\begin{bmatrix}F_{n+1}\\ F_{n}\end{bmatrix}=\begin{bmatrix}1+3y+y^2&-(y+2y^2)\\ 1&0\end{bmatrix}\begin{bmatrix}F_n\\ F_{n-1}\end{bmatrix}$$

我们想要计算的是 $[y^k]F_n(y)$，则需求：

$$\begin{bmatrix}F_{n}\\ F_{n-1}\end{bmatrix}=\begin{bmatrix}1+3y+y^2&-(y+2y^2)\\ 1&0\end{bmatrix}^{n-1}\begin{bmatrix}y^2+y\\1\end{bmatrix}$$

由于我们最后想要的是 $F_n$，而不是 $F_{n-1}$，所以快速幂时只需维护 $6$ 个多项式。

在进行矩阵乘法时，会出现某个多项式的最高次数大于 $k$。因为高于 $k$ 次的部分对答案没有影响，所以可以舍去。总时间复杂度为 $\Theta(k\log k\log n)$。

代码如下：

```cpp
Poly F1, F2, F5, F6, F7, F8;
int MatrixFastPow(int n, int k){
	F1.F[0] = 1, F7.F[0] = 1, --n;
	F5.F[0] = 1, F5.F[1] = 3, F5.F[2] = 1;
	F6.F[0] = 0, F6.F[1] = -1, F6.F[2] = -2;
	int Len = 4;
	while(Len <= k) Len <<= 1;
	Len <<= 1;
	while(n){
		F5.DFT(Len), F6.DFT(Len), F7.DFT(Len), F8.DFT(Len);
		if(n & 1){
			F1.DFT(Len), F2.DFT(Len);
			for(int i = 0; i < Len; ++i){
				int tmp = F1.F[i];
				F1.F[i] = (1ll * tmp * F5.F[i] + 1ll * F2.F[i] * F7.F[i]) % Mod;
				F2.F[i] = (1ll * tmp * F6.F[i] + 1ll * F2.F[i] * F8.F[i]) % Mod;
			}
			F1.IDFT(Len), F2.IDFT(Len);
			for(int i = k + 1; i < Len; ++i) F1.F[i] = F2.F[i] = 0;
		}
		for(int i = 0; i < Len; ++i){
			int tmp1 = F5.F[i], tmp2 = F8.F[i];
			F5.F[i] = (1ll * F5.F[i] * F5.F[i] + 1ll * F6.F[i] * F7.F[i]) % Mod;
			F8.F[i] = (1ll * F6.F[i] * F7.F[i] + 1ll * F8.F[i] * F8.F[i]) % Mod;
			F6.F[i] = 1ll * F6.F[i] * (tmp1 + tmp2) % Mod;
			F7.F[i] = 1ll * F7.F[i] * (tmp1 + tmp2) % Mod;
		}
		F5.IDFT(Len), F6.IDFT(Len), F7.IDFT(Len), F8.IDFT(Len);
		for(int i = k + 1; i < Len; ++i) F5.F[i] = F6.F[i] = F7.F[i] = F8.F[i] = 0;
		n >>= 1;
	}
	int Ans = F2.F[k];
	if(k > 0) Ans = (Ans + F1.F[k - 1]) % Mod;
	if(k > 1) Ans = (Ans + F1.F[k - 2]) % Mod;
	return Ans < 0 ? Ans + Mod : Ans;
}
```
------------

### 法二：Bostan-Mori 算法

noshi91 关于多项式复合的[新算法](https://noshi91.hatenablog.com/entry/2024/03/16/224034)启发我们将 Bostan-Mori 算法应用到多元情况下。我们希望计算：

$$[x^ny^k]\dfrac{P_0(x,y)}{Q_0(x,y)}$$

其中 $k$ 是个比较小的值。我们对 $x$ 用 Bostan-Mori 算法：

$$\begin{aligned}[x^ny^k]\dfrac{P(x,y)}{Q(x,y)}
&=[x^ny^k]\dfrac{P(x,y)Q(-x,y)}{Q(x,y)Q(-x,y)}\\
&=[x^ny^k]\dfrac{R_0(x^2,y)+xR_1(x^2,y)}{Q'(x^2,y)}\\
&=[x^{\lfloor n/2\rfloor}y^k]\dfrac{R_{n\!\bmod\! 2}(x,y)}{Q'(x,y)}\\
\end{aligned}$$

递归至 $n=0$ 后，对分母做多项式求逆，乘起来即可。

整个过程中，$P,Q$ 中 $x$ 的最高次数基本保持不变，可视为常数。而 $P,Q$ 中 $y$ 的最高次数虽然会在每次迭代中倍增，但超过 $k$ 次的同样对答案没有影响，可以舍去。综上，该算法的总时间复杂度仍为 $\Theta(k\log k\log n)$。

具体到这道题，因为 $[x^0]Q_0=1$，所以最后无需多项式求逆。此外，$P,Q$ 中 $x$ 的最高次数很低，我们没有必要真的上二维 FFT，可以参考  [OI Wiki](https://oi-wiki.org/math/number-theory/quad-residue/#bostanmori-%E7%AE%97%E6%B3%95) 这里的式子，分别维护 $x$ 不同次数下关于 $y$ 的多项式即可。

代码如下：


```cpp
Poly F0, F1, F2, F3;
Poly BM;
int BostanMori(int n, int k){
	F0.F[0] = 1, F1.F[0] = -1, F1.F[1] = -2;
	F2.F[0] = -1, F2.F[1] = -3, F2.F[2] = -1;
	F3.F[0] = 0, F3.F[1] = 1, F3.F[2] = 2;
	int Len = 4;
	while(Len <= k) Len <<= 1;
	Len <<= 1;
	while(n){
		F2.DFT(Len), F3.DFT(Len);
		if(n & 1){
			F0.DFT(Len), F1.DFT(Len);
			for(int i = 0; i < Len; ++i){
				F0.F[i] = (F1.F[i] - 1ll * F0.F[i] * F2.F[i]) % Mod;
				F1.F[i] = 1ll * F1.F[i] * F3.F[i] % Mod;
			}
			F0.IDFT(Len), F1.IDFT(Len);
			for(int i = k + 1; i < Len; ++i) F0.F[i] = F1.F[i] = 0;
		}
		else{
			for(int i = 0; i < Len; ++i) BM.F[i] = F0.F[i];
			BM.DFT(Len), F1.DFT(Len);
			for(int i = 0; i < Len; ++i) F1.F[i] = (1ll * BM.F[i] * F3.F[i] - 1ll * F1.F[i] * F2.F[i]) % Mod;
			F1.IDFT(Len);
			for(int i = k + 1; i < Len; ++i) F1.F[i] = 0;
		}
		for(int i = 0; i < Len; ++i){
			F2.F[i] = (2 * F3.F[i] - 1ll * F2.F[i] * F2.F[i]) % Mod;
			F3.F[i] = 1ll * F3.F[i] * F3.F[i] % Mod;
		}
		F2.IDFT(Len), F3.IDFT(Len);
		for(int i = k + 1; i < Len; ++i) F2.F[i] = F3.F[i] = 0;
		n >>= 1;
	}
	return F0.F[k] < 0 ? F0.F[k] + Mod : F0.F[k];
}
```




------------

### Remark

1. 这两种方法都可以在单次内求出 $[x^ny^i],i=0,1,\cdots ,k$ 的系数；

2. 法二维护的多项式个数更少，所以常数也更小，更推荐法二；

3. 法二可以很轻松地推广到多元情况，即提取 $[x_0^nx_1^{k_1}\cdots x_m^{k_m}]$ 的系数，且保证 $k_1,k_2,\cdots, k_m$ 较小；


4. 这两种方法都必须要求 $k$ 的值较小，那是否有一种算法可以摆脱这种限制呢？
