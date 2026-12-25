看到互质可以考虑欧拉函数。

重要性质：$\gcd(a,b)=\gcd(a+b,b)$。于是我们可以把 $[1,M!]$ 与 $M$ 互质的数扩展到 $[1+k(M!),(k+1)(M!)]$，

> 性质证明：
>
> 设 $\gcd(a,b)=d$，$a=xd$，$b=yd$，$(a,b>0)$
>
> 则 $\gcd(a+b,b)=\gcd((x+y)d,yd)=d\gcd(x+y,y)$，
>
> 接下来只需证 $\gcd(x+y,y)=1$，
>
> 考虑反证，若 $\gcd(x+y,y)=g>1$，设 $y=ng$，$x+y=mg$，则 $x=(m-n)g$，这与 $\gcd(a,b)=d$ 矛盾。
>
> 证毕。

因此答案就是 $\varphi(M!)\times\frac{N!}{M!}$，

化简：

$$
\begin{aligned}
& \varphi(M!)\times\frac{N!}{M!} \\
=&\frac{N!}{M!}\times M!\times\prod\limits_{p\le M,p\in\mathrm{prime}} \frac{p-1}{p} \\
=&N! \times \prod\limits_{p\le M,p\in\mathrm{prime}} \frac{p-1}{p}
\end{aligned}
$$

Corner Case：若直接乘上 $\prod p$ 的逆元，可能会出现 $R\le M$ 的情况，此时 $0$ 不存在逆元，于是会错误地导致答案算成 $0$。正确答案应该是 $R$ 和 $N!$ 中的 $R$ 消掉，然后再进行取模。因此需要判断是否 $N\ge R,M<R$，若是则输出 $0$，否则要提前约分。
