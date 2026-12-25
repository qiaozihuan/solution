很好的数学题，这里发一篇详细一点的题解方便大家理解。

记 $\deg f$ 为 $f$ 的最高非零项的次数，$\operatorname{ord}f$ 为 $f$ 的最低非零项的次数。

首先，我们发现题目中的二元多项式 $f(x,y)$ 和 $g(x,y)$ 都是齐次的，就是说所有项的 $x$ 的次数和 $y$ 的次数之和是定值。

于是我们想把 $f$ 和 $g$ 化成一元多项式，令 $t=\frac yx$，可以得到 $f(t)=x^n\sum\limits_{i=0}^na_it^i$（大家可以把 $t$ 代入看看为什么）。同理得到 $g(t)=x^m\sum\limits_{i=0}^{m}b_it^i$。现在 $f$ 和 $g$ 就都是一元多项式了，考虑如何比大小。

题中说 $x^nf(t)\ge A\times(x^mg(t))^r$，展开得 $x^nf(t)\ge x^{mr}Ag(t)^r$，现在分析 $r$ 的取值范围。当 $x$ 趋近于正无穷时，则 $n$ 要大于等于 $mr$（指数越大值越大）。当 $x$ 趋近于 $0$ 时，则 $n$ 要小于等于 $mr$（指数越小值越大）。综上，$r$ 只能等于 $\frac nm$。

现在考虑变量 $t$ 的影响，我们不妨设 $x=1$，得 $f(t)\ge Ag(t)^r$。当 $t$ 趋近于正无穷时，$f$ 和 $g$ 的最高次项起主导作用，那么 $f(t)$ 的最高次项就不能比 $g(t)^r$ 的最高次项低，得到 $\deg f\ge r\deg g$。当 $t$ 趋近于 $0$ 时，$f$ 和 $g$ 的最低次项在起主要作用，且最低次项次数越高值越小，得到 $\operatorname{ord} f\le r\operatorname{ord} g$（注意比较的是 $g(t)^r$，不要把 $r$ 忘了）。

最终我们只需要判断 $m\operatorname{ord}f\le n\operatorname{ord}g$ 和 $n\deg g\le m\deg f$ 是否都成立即可。

代码很简单，只要别像我一样把 $\deg$ 和 $\operatorname{ord}$ 求错了就行。
