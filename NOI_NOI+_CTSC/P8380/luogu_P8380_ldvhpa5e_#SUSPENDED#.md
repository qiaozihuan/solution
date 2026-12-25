[题目传送门](https://www.luogu.com.cn/problem/P8380)。

## 思路

容易得到 $x=t^a,y=t^b,(\gcd(a,b)=1)$，否则一定不满足条件，继续推导有 $t^{bt^a}=t^{az}$，即 $bt^a=az$，我们可以得到 $z=\dfrac{bt^a}{a}$，由于 $a,b$ 互质，那么 $a\mid t^a$。

接下来枚举 $t,a,b$。

$$
\begin{aligned}
&\ \ \ \ \ C+\sum_{t\ge 2}\sum_{a= 1}^{\log_t A}\sum_{b= 1}^{\log_t B}[a\bot b][a\mid t^a][\frac{bt^a}{a}\le C]\\
&=C+\sum_{a\ge 1}\sum_{b\ge 1}[a\bot b]\sum_{t\ge 2}[a\mid t^a][t^a\le A][t^b\le B][\frac{bt^a}{a}\le C]\\
&=C+\sum_{a\ge 1}\sum_{b\ge 1}[a\bot b]\biggl\lfloor \dfrac{\min(\sqrt[a]{Ca/b},\sqrt[a]{A},\sqrt[b]{B})}{f(a)} \biggl\rfloor
\end{aligned}
$$

其中 $f(a)=\prod_{p\in\mathbb{P},p\mid a}p$。

注意 $a=1$ 的情况要特判。

时间复杂度可以做到 $\mathcal O (T\log^2 n)$。
