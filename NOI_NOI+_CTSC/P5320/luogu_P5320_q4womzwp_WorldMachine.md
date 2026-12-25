神奇题。

---

$2$ 行的情况就是斐波那契数列 $f$。而题目要求的是：
$$
\sum_{i=l+1}^{r+1}\binom{f_i}{k}
$$
先做一个差分，考虑如何求解
$$
\sum_{i=1}^n\binom{f_i}{k}
$$
组合数不太好搞，由于 $\dbinom{n}{m}=\dfrac{n^{\underline m}}{m!}$，考虑下降幂转普通幂：
$$
x^{\underline k}=\sum_{i=0}^{k}(-1)^{k-i}{k\brack i}x^i
$$
直接代入：
$$
\dfrac{1}{k!}\sum_{i=1}^n\sum_{j=0}^k(-1)^{k-j}{k\brack j}f_i^j
$$
交换求和符号：
$$
\dfrac{1}{k!}\sum_{i=0}^k(-1)^{k-i}{k\brack i}\sum_{j=1}^nf_j^i
$$
问题转化为求斐波那契数列的 $i$ 次方和。

由斐波那契数列的通项公式：
$$
f_n=\dfrac{1}{\sqrt5}\left(\left(\dfrac{1+\sqrt5}{2}\right)^n-\left(\dfrac{1-\sqrt5}{2}\right)^n\right)
$$
代入得：
$$
\begin{aligned}
\sum_{i=1}^nf_i^k&=\dfrac{1}{\sqrt5^k}\sum_{i=1}^n\sum_{j=0}^k\binom{k}{j}(-1)^{k-j}\left(\left(\dfrac{1+\sqrt5}{2}\right)^j\left(\dfrac{1-\sqrt5}{2}\right)^{k-j}\right)^i\\
&=\dfrac{1}{\sqrt5^k}\sum_{i=0}^k\binom{k}{i}(-1)^{k-i}\sum_{j=1}^n\left(\left(\dfrac{1+\sqrt5}{2}\right)^i\left(\dfrac{1-\sqrt5}{2}\right)^{k-i}\right)^j
\end{aligned}
$$
枚举 $i$，后面那一坨是等比数列求和，扩域直接做即可，不清楚的话可以看 SP31428 这道题。

该部分时间复杂度为 $\mathcal O(k^2\log n)$。

---

$3$ 行的情况就需要自己推递推式了。

如果列数是奇数肯定无解。设 $g_n$ 表示 $3$ 行 $2n$ 列的方案数。除了 $3$ 行 $2$ 列的 $3$ 种情况，还有下面这种形状的东西以及它的上下翻转：

![](https://cdn.luogu.com.cn/upload/image_hosting/agw6j2hp.png)

这种东西可以任意长，枚举其长度，有：
$$
g_n=3g_{n-1}+2\sum_{i=0}^{n-2}g_i
$$
为了得到 $g$ 的简单递推式，考虑 $g_{n-1}$ 的式子：
$$
g_{n-1}=3g_{n-2}+2\sum_{i=0}^{n-3}g_i
$$
两者相减便可得到 $g$ 的递推式：
$$
g_n=4g_{n-1}-g_{n-2}
$$
（话说这个东西有没有直接从组合意义入手不用推式子的推导啊）

考虑如何求出 $g$ 的通项公式。设 $g$ 的生成函数为 $G(x)$，有：
$$
G(x)=4xG(x)-x^2G(x)+1-3x
$$
即：
$$
G(x)=\dfrac{1-3x}{1-4x+x^2}
$$
假设 $g$ 是两个等比数列的线性组合，有：
$$
\dfrac{A}{1-ax}+\dfrac{B}{1-bx}=\dfrac{1-3x}{1-4x+x^2}
$$
通分：
$$
\dfrac{A+B-(Ab+aB)x}{1-(a+b)x+abx^2}=\dfrac{1-3x}{1-4x+x^2}
$$
故：
$$
\left\{
\begin{aligned}
&A+B=1\\
&Ab+aB=3\\
&a+b=4\\
&ab=1
\end{aligned}
\right.
$$
解得：
$$
\left\{
\begin{aligned}
&A=\dfrac{3+\sqrt3}{6}\\
&B=\dfrac{3-\sqrt3}{6}\\
&a=2+\sqrt3\\
&b=2-\sqrt3
\end{aligned}
\right.
$$
故 $g$ 的通项公式为：
$$
g_n=\dfrac{3+\sqrt3}{6}\left(2+\sqrt3\right)^n+\dfrac{3-\sqrt3}{6}\left(2-\sqrt3\right)^n
$$
仍然按照上面的方式，考虑求 $g$ 的 $k$ 次方和：
$$
\sum_{i=1}^ng_i^k=\sum_{i=0}^k\binom ki\left(\dfrac{3+\sqrt3}{6}\right)^i\left(\dfrac{3-\sqrt3}{6}\right)^{k-i}\sum_{j=1}^n\left(\left(2+\sqrt3\right)^i\left(2-\sqrt3\right)^{k-i}\right)^j
$$
扩域，枚举 $i$ 算等比数列即可。

该部分时间复杂度为 $\mathcal O(k^2\log n)$。

---

为数不多的需要求出递推式的通项公式的题，结合了下降幂转普通幂的 Trick，好题。

（话说怎么都在喷拼接啊/jk）

代码太丑了就不放了。
