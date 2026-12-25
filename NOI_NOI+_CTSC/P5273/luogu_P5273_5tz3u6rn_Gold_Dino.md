# 题解

## Part1 普通版

考虑求多项式 $g(x)\equiv f^k(x)$

等式两边同取 $\ln$

$\ln g(x)\equiv k\ln f(x)$

求完 $\ln f(x)$ 再 $\exp$ 回来

## Part2 加强版

对于一个多项式能够 $\ln$，当且仅当常数项为 $1$

然而本题没有这个性质

事实上可以令 $f(x)=dx^nf_0(x)$，满足 $f_0$ 常数项为 $1$

则 $f^k(n)=d^kx^{nk}f_0^k(x)$
