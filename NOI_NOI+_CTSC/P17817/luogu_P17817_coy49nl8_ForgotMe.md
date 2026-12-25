显然是让你写 $\mathcal{O}(n+m^{\frac{2}{3}})$ 的做法。

设 $f(t)$ 为 $t$ 的出现次数，$C(t)=\sum_{i=1}^t f(i)$。

答案显然可以写成

$$
\sum_{abk\le m}f(a)f(b)
$$

即可以看成 $f*f*\mathbf1$ 的前缀和，其中 $\mathbf1(t)=1$，$*$ 表示狄利克雷卷积，即 $(u*v)(t)=\sum_{d\mid t}u(d)v(t/d)$。

考虑仿照双曲线求和的方法，讨论三者下标的大小关系，枚举较小的两个。

将 $a,b,k$ 三个数的数值排序为 $x\le y\le z$。由 $xyz\le m$ 可知 $x^3\le m, xy^2\le m$。

于是只需枚举 $ 1\le x\le\lfloor\sqrt[3]m\rfloor,x\le y\le\left\lfloor\sqrt{\dfrac mx}\right\rfloor$。

固定 $x,y$ 后，第三个数的范围是 $y\le z\le T, T=\left\lfloor\dfrac m{xy}\right\rfloor$。

然后只需要讨论 $a,b,k$ 分别对应 $x,y,z$ 中的哪一个，对着列式子就行，注意需要处理一下 $x,y,z$ 有相同的数情况。最好是分成 $x=y=z,x=y<z,x<y=z,x<y<z$ 四种情况来，然后再每一种情况细分。

最后发现需要 $\mathcal{O(1)}$ 查 $C(t)$ 的 $\sqrt{n}$ 个点值，这里要精细实现一下。具体来讲，令 $B=\lfloor\sqrt m\rfloor$，维护以下两个东西：

- $s_t=\sum_{i=1}^t f(i)$，$t\in[0,B]$。
- $g_t=C(\lfloor \dfrac{m}{t}\rfloor)$，其中 $1\le d\le \lfloor \dfrac{m}{B+1}\rfloor$。

如果 $a_i\le B$，就直接加入 $s_{a_i}$ 里，否则加到 $g_{\lfloor \frac{m}{a_i}\rfloor}$ 里，然后对 $s$ 做一个前缀和，对 $g$ 做一个后缀和（注意要把 $s_B$ 的贡献加到所有 $g$ 上）。

最后算下复杂度，令 $K=\lfloor m^{1/3}\rfloor$，枚举量为：

$$
\begin{aligned}
\sum_{x=1}^{K}\left(\left\lfloor\sqrt{\frac mx}\right\rfloor-x+1\right)
&\le\sqrt m\sum_{x=1}^{K}\frac1{\sqrt x}\\
&\le\sqrt m\left(1+\int_1^K t^{-1/2}\,\mathrm dt\right)\\
&=\sqrt m(2\sqrt K-1)
=O(m^{2/3}).
\end{aligned}
$$

写的时候注意常数。此外注意到答案在取模前只有 9e24 大小，所以其实可以先用 __int128 先存下来，中间不取模，最后再取，减少取模次数。当然不这么干的话，被卡常了可以试试 Barrett。另外一个优化的点是，除法可以写成 `(LL)(n*iv[i])`，其中 `iv[i]=(1+1e-15)/i`，也就是把除法转成乘法，两个优化都加上轻松 1s 以内。

放个代码：

https://www.luogu.com.cn/paste/z0m5k9y5
