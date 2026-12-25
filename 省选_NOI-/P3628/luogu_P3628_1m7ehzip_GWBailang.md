题解区几乎全都用斜率优化做的，这里给出一个[四边形不等式](https://blog.galno.top/dp-quadrangle/)的做法。

一个区间的**价值**函数 $w(l,r)=a\cdot S(l,r)^2+b\cdot S(l,r)+c$，其中 $S(l,r)=\sum\limits_{i=l}^{r}x_i$。

令 $f_i$ 表示只考虑前 $i$ 个士兵的最大价值，则有 DP 转移方程：

$$
f_i=\max\limits_{0\le j\le i-1}f_j+w(j+1,i)
$$

由于 $a\lt 0$，价值函数显然满足四边形不等式。

::::info[证明]
对于任意的 $1\le a\le b\le c\le d\le n$，设 $S_1=S(a,b-1),S_2=S(b,c),S_3=S(c+1,d)$，则：

$$
\begin{align*}
w(a,c)+w(b,d)&=a(S_1+S_2)^2+b(S_1+S_2)+c+a(S_2+S_3)^2+b(S_2+S_3)+c\\
&=a(S_1^2+2S_2^2+S_3^2+2S_1S_2+2S_2S_3)+b(S_1+2S_2+S_3)+2c\\
w(a,d)+w(b,c)&=a(S_1+S_2+S_3)^2+b(S_1+S_2+S_3)+c+aS_3^2+bS_3+c\\
&=a(S_1^2+2S_2^2+S_3^2+2S_1S_2+2S_2S_3+2S_1S_3)+b(S_1+2S_2+S_3)+2c
\end{align*}
$$

两式作差得：

$$
w(a,c)+w(b,d)-w(a,d)-w(b,c)=2aS_1S_3
$$

因为 $x_i\ge 1$，所以 $S_1,S_3\gt 0$。又因 $a\lt 0$，所以 $2aS_1S_3\lt 0$，即：

$$
w(a,c)+w(b,d)\ge w(a,d)+w(b,c)
$$

::::

默写模板即可，注意大小于号：[AC 记录](https://www.luogu.com.cn/record/296551804)。
