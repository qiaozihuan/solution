考虑每行两个炮，看作一条边，建模为计数 $m$ 点 $n$ 边允许重边无自环无向图，使得每个点度数 $\le2$，其中点边均有标号。则有 $m-n$ 个链（孤立点算链），若干个环。

对点和边二元 EGF：
$$
n!m![x^my^n]\frac{\left(x+\sum_{k\ge2}\frac{x^ky^{k-1}}2\right)^{m-n}}{(m-n)!}\exp\left(\frac{-\ln(1-xy)-xy}2\right)
$$
其中：

- $\displaystyle x+\sum_{k\ge2}\frac{x^ky^{k-1}}2$ 为链的 EGF，表示孤立点，或 $k$ 点链。长度为 $k$ 的无向链点标号方案为 $\dfrac{k!}2$，边标号方案 $(k-1)!$。
- $\displaystyle\frac{-\ln(1-xy)-xy}2$ 为无向环的 EGF，由于边区分，$k$ 元环的点标号数为 $\begin{cases}1&k=2\\\frac{(k-1)!}2&k\ge3\end{cases}$，边标号方案数为 $\begin{cases}1&k=2\\k!&k\ge3\end{cases}$，拼起来正好就是都有 $\frac12$。这个式子也即 $\displaystyle\frac12\sum_{k\ge2}\frac{x^ky^k}k$。

$$
\begin{aligned}
&[x^my^n]\left(x+\sum_{k\ge2}\frac{x^ky^{k-1}}2\right)^{m-n}\exp\left(\frac{-\ln(1-xy)-xy}2\right)
\\=\;&[x^my^n]\left(x+\frac{x^2y}{2(1-xy)}\right)^{m-n}(1-xy)^{-\frac12}\exp\left(-\frac{xy}2\right)
\end{aligned}
$$

提取 $m-n\triangleq k$ 个 $x$，换元 $z=xy$：
$$
\begin{aligned}
\\=\;&[z^n]\left(1+\frac z{2(1-z)}\right)^k(1-z)^{-\frac12}e^{-\frac z2}
\\=\;&[z^n]\left(\frac{2-z}{2(1-z)}\right)^k(1-z)^{-\frac12}e^{-\frac z2}
\\=\;&[z^n]\left(1-\frac z2\right)^k(1-z)^{-k-\frac12}e^{-\frac z2}\triangleq F(z)
\end{aligned}
$$
至此可以直接多项式求 $F(z)$，但因为结构比较简单，可以线性递推。
$$
\frac{F'}F=\frac{-\frac12 k}{1-\frac z2}+\frac{k+\frac 12}{1-z}-\frac12
$$
整理得：
$$
(z^2-3z+2)F'(z)=(-\frac{z^2}2+z+k)F(z)
$$
记 $F(z)=\sum f_iz^i$，对比两侧第 $n$ 项系数，有：
$$
f_{n+1}=\frac{(3n+k)f_n+(2-n)f_{n-1}-\frac12 f_{n-2}}{2(n+1)}
$$
边界 $f_0=1,f_{-1}=f_{-2}=0$，答案即为 $\frac{n!m!}{(m-n)!}f_n$。复杂度线性。
