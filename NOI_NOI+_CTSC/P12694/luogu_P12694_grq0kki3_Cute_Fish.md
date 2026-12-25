十分综合的一道数论题。

下文中默认 $n=2K+1=\prod_{i=1}^{tot} p_i^{c_i}$ 其中 $p_i$ 为互不相同的奇素数，$tot$ 即 $n$ 的不同质因数个数。大写字母 $A,B$ 分别表示题目输入所给出的 $A,B$。

不难发现，每个 $p_i$ 是独立的。那么设 $\operatorname{F}(a,b,p,k)$ 表示同余方程 $x^a\equiv b \pmod {p^k}$ 解的个数。答案即为 $\prod_{i=1}^{tot} \operatorname{F}(A,B,p_i,c_i)$。

问题现在变成了求解 $\operatorname{F}(a,b,p,c)$ 其中 $p$ 是奇素数。

下文默认 $d=\gcd(b,p)$。

## $d=1$

此时，根据裴蜀定理有 $\gcd(x,p^c)=1$。

进一步，设 $p^c$ 的原根为 $g$。那么 $x,b$ 肯定可以用 $g$ 的若干次方表示，不妨设
$x\equiv g^{n}\pmod {p^c}$，$b\equiv g^m \pmod{p^c}$。

对原同余方程两边同时取离散对数：

$$an\equiv m \pmod {\varphi({p^c})}$$

又根据裴蜀定理，设 $D=\gcd(a,\varphi(p^c))$。若 $D\nmid m$ 则 $\operatorname{F}(a,b,p,c)=0$。反之，我们将等式两边再除以 $D$ 有：

$$\frac{a}{D}n\equiv \frac{m}{D} \pmod {\frac{\varphi({p^c})}{D}}$$

那么：

$$n\equiv \frac{m}{D} (\frac{a}{D})^{-1}\pmod {\frac{\varphi({p^c})}{D}}$$

不难得到，此时 $\operatorname{F}(a,b,p,c)=D$。

## $d\ne 1$

此时不妨设 $b=b_0p^{t_0},x=x_0p^{t_1}$。其中 $\gcd(b_0,p)=1,\gcd(x_0,p)=1$，那么仍可以分为两种情况：


+ $c\le t_0$，此时原同余方程即 $x^a \equiv 0 \pmod {p^c}$，那么要求 $t_1a\ge c$，解得 $t\ge\lceil \frac{c}{a} \rceil$。故 $\operatorname{F}(a,b,p,c)=p^{c-\lceil \frac{c}{a} \rceil}$。

+ $c>t_0$，此时 $\gcd(x^a,p^c)=\gcd(b,p^c)=p^{t_0}$，那么 $t_1=\frac{t_0}{a}$。于是我们将同余方程两边同时除以 $p^{t_0}$ 得到 $\frac{x^a}{p^{t_0}} \equiv  \frac{b}{p^{t_0}}\pmod {p^{c-t_0}}$ 即 $(\frac{x}{p^{\frac{t_0}{a}}})^a \equiv  \frac{b}{p^{t_0}}\pmod {p^{c-t_0}}$ 那么有 $x_0^a \equiv  b_0\pmod {p^{c-t_0}}$ 由于 $\gcd(b_0,p)=1$ 就变成了 $d=1$ 的情况。求答案的时候还要注意，我们求得的 $x_0< p^{c-t_0}$ 但实际上 $x_0<p^{c-t_1}$ 故还要乘上 $p^{t_0-t_1}$。


最后来汇总一下要写的东西：

+ 快速幂

+ 求欧拉函数

+ 质因数分解

+ 原根判定

+ BSGS

于是我们就做完了。
