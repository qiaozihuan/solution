[题目链接](https://www.luogu.com.cn/problem/P8594)

这题怎么能没有 GF 大力推导 + 整式递推的做法呢？马上安排！
****
设 $f_{n,m}$ 是用 $m$ 个**横着的**矩形铺满 $2\times n$ 网格的方案数，并设其二元生成函数为 $F$。
枚举用到多少个竖着的 $2\times 1$ 矩形，就能得到实际答案的生成函数为（答案是 $[x^ny^k]G$）：

$$G=\sum_{i\geq 0} x^iy^i F^{i+1}=\frac{F}{1-xy F}$$
枚举上下两行分别用了多少个矩形，就能计算 $f_{n,m}$:

$$\begin{aligned}f_{n,m}&=\sum_{i=0}^m\left( [x^n] \left(\frac{x}{1-x}\right)^i\right)\left( [x^n]\left( \frac{x}{1-x}\right)^{m-i}\right) \\ &= \sum_{i=0}^m \binom{n-1}{i-1}\binom{n-1}{m-i-1}  \end{aligned}$$
然后得到其生成函数：
$$\begin{aligned}F&=\sum_{n=0}^\infty\sum_{m=0}^\infty x^ny^m f_{n,m} \\ &=\sum_{i=0}^\infty\sum_{n=0}^\infty \binom{n-1}{i-1}x^n \sum_{m=i}^\infty y^m \binom{n-1}{m-i-1} \\ &= \sum_{i=0}^\infty\sum_{n=0}^\infty \binom{n-1}{i-1}x^ny^i \sum_{m=0}^\infty y^m\binom{n-1}{m-1}\end{aligned}$$
注意最内层和式在 $n=0$ 时为 $1$，其余情况为 $y(1+y)^{n-1}$，即：

$$\begin{aligned}F&=\sum_{i=0}^\infty y^i\left( \binom{-1}{i-1}+\sum_{n=1}^\infty \binom{n-1}{i-1}x^ny(1+y)^{n-1}\right) \\ &=1+\sum_{i=0}^\infty y^{i+2}\sum_{n=0}^\infty\binom{n}{i}x^{n+1}(1+y)^n \\ &=1+\sum_{n=0}^\infty x^{n+1}(1+y)^ny^2(1+y)^n \\&=1+\frac{xy^2}{1-x(1+y)^2}\end{aligned}$$
由此可见，$F$ 是一个二元有理分式，$G$ 也是一样的。故其任意一条斜线上的值都微分有限，计算答案可以做到 $\Theta(k)$ 或 $\Theta(\sqrt k \log k)$ 的时间复杂度。

下面稍微展开说一下 $G$ 的处理方法。
****

先带入展开一下：
$$G= \frac{1-x-2xy}{1-x(1+3y+y^2)+x^2(y+2y^2)}$$
这个形式真是漂亮滴很啊！

我们要提取其 $[x^ny^k]$ 系数。设 $A_n=[x^n]G$，则 $A_n$ 可以表示为一个简单的二阶递推
$$A_n=(1+3y+y^2)A_{n-1}-(y+2y^2)A_{n-2}$$
这个是可以~~机械化~~处理的 —— 解特征方程、化简出 $A_n$ 的封闭形式、计算 $u^n$（$u$ 为特征根）的 ODE 即可。由于只用求一项系数，并不需要求出完整的 $A_n$ 的 ODE，处理起来会简单一些。

好吧，其实并不是很能机械化。由于递推式的一些奇妙性质，我们需要做一些特殊处理。设特征方程
$$u^2-(1+3y+y^2)u+(y+2y)=0$$
的解分别为 $u_1,u_2$，其中 $u_1$ 的常数项为零，可以算出
$$A_n=\frac 12(u_1^n+u_2^n)+\frac{1+y-y^2}{2\sqrt{1+2y+3y^2+6y^3+y^4}}(u_1^n-u_2^n)$$

经过一些计算可知，对于
$$c_0=2n(n-1)+2n(4n-5)y+7n(n-5)y^2-3n(25+3n)y^3 \\ -5n(7n+13)y^4-2n(14+29n)y^5-20n(1+2n)y^6$$

$$c_1=(1-n)+7(1-n)y+(22-14n)y^2+(53-7n)y^3+(80+14n)y^4 \\ +(33+69n)y^5+(143n-39)y^6+4(28n-9)y^7+8(2n-1)y^8$$

$$c_2=y+5y^2+8y^3+3y^4-12y^5-49y^6-85y^7-58y^8-8y^9$$
是满足 $c_0 (u^n)+c_1(u^n)'+c_2(u^n)''=0$ 的一组解。

到目前为止还没什么问题：$u_1^n$ 的系数很好求，容易知道 $[y^n]u_1^n=1$ 然后从这项开始递推即可。对于 $u_2$ 就出问题了，把 ODE 转化到整式递推就会发现，算 $[y^n]u_2^n$ 这一项时会出现**除以零的问题**。也就是说这一项我们得单独计算：

$$[y^n]u_2^n=[x^n]\left( \frac{1+3x+x^2+\sqrt{1+2x+3x^2+6x^3+x^4}}{2}\right)^n$$
这个用 Lagrange 反演处理一下就行，设
$$F(x)=\frac{1-3x+2x^2-\sqrt{1-6x+9x^2-8x^3+4x^4}}{2x} $$
得到 $[y^n]u_2^n=[x^n] xF'(x)/F(x)$，可以分别求出 $F'(x)$ 和 $x/F(x)$ 的系数然后算卷积的第 $n$ 项。  
补上了 $[y^n]u_2^n$ 之后继续用原来的递推式算后面的项即可。

由于这个问题仅会在 $k\geq n$ 的时候遇到，要多进行总共 $\Theta(n)$ 复杂度的计算，所以时间复杂度还是 $\Theta(k)$ 的。

现在得到了 $u_1^n$ 和 $u_2^n$ 的系数，再递推出 $(1+2y+3y^2+6y^3+y^4)^{-1/2}$ 的前 $k$ 项，就能直接提取 $[y^k]A_n$，也就是答案了。

[AC 代码提交记录](https://www.luogu.com.cn/record/145393847)
