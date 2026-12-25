读完题之后感觉应该是代数最值加物理加最短路。

如果在一条长度为 $l$ 的道路上花费 $x$ 升燃料进行加速和减速，说明加速和减速各 $\frac{x}{2} $ 秒，我选择使用图像法计算时间 $t$ : ![1](https://cdn.luogu.com.cn/upload/image_hosting/6r9loqww.png)

得到两点：

1. $\frac{x^2}{4}+\frac{x}{2}\times(t-x)=l$ ，解得 $t=\frac{2d}{x}+\frac{x}{2} $ 。

2. $\frac{x^2}{4}\le l$ 得 $x\le 2\sqrt{l}$。

设一次任务上会经过很多路线，则一定会有 $\sum t\le T$ （其中 $T$ 为题目中的 $t$）。

贪心地想，当 $\sum t=T$ 时肯定消耗的油量小一点，则得到了一个式子。

而我们要求的答案就是 $\sum x$ 的最小值，很容易想到用拉格朗日乘数法来解决。

那么就对式子进行偏导就行了：

$$\sum x+\lambda(\sum t-T)$$

将 $t$ 的值代入可得：

$$\sum x+\lambda(\sum(\frac{2d}{x}+\frac{x}{2})-T)$$

偏导之后，可以得到很多式子：

$$\sum(\frac{2d}{x}+\frac{x}{2})=T$$

$$1+\frac{\lambda}{2}-\frac{2d\lambda}{x_i^2}=0$$

得 $x_i=2\sqrt{l}\cdot\sqrt{\frac{\lambda}{\lambda+2}}$

记 $y=\frac{\lambda}{\lambda+2}$ ，则 $x_i=2y\sqrt{l}$。

可得目标式子 $\sum x$ 的最小值即为 $2y\sum{\sqrt l}$ 。

只有求出 $y$ 就行了。

将 $x$ 代如很多式子中的第一个式子可得：

$$y+\frac{1}{y}=\frac{T}{\sum{\sqrt l}}$$

由基本不等式知左式大于等于 $2$ 所以当右式小于 $2$ 时无解。

我们已经知道了 $x_i=2y\sqrt{l}$ 和 $x\le 2\sqrt{l}$ ，所以 $y\le1$ 。

显然，如果 $y$ 是符合的解的话则 $\frac{1}{y}$ 也一定是符合的解，当 $y=\frac{1}{y}$ 时，即 $y=1$ 当且仅有这种情况满足 $y$ 只有一个解，而这是符合的，对于有两个解的情况，其中必有一个小于 $1$ 和一个大于 $1$ ，只要选小于 $1$ 的那一个即小一点的那个解即可。

对于怎么求解，直接移项然后解二次方程即可。

对于 $\sum \sqrt l$ ，由于求最小，直接以 $\sqrt l$ 为边权跑最短路即可，然后就愉快的 AC 了。
