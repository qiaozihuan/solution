题意：给定多项式 $F(x),G(x)$，求 $G(x),R(x)$ 使得 $F(x)=Q(x)G(x)+R(x)$

这里 $\deg F\le n,\deg G\le m,\deg Q\le n-m,\deg R\le m-1$（输入的最高次系数可能是 $0$）

如果整除，直接 $Q\equiv F*{G^{-1}}\pmod{x^{n-m+1}}$ 即可。

考虑去掉 $R$ 的影响。注意到 $F(x),Q(x)G(x)$ 在 $x^m\sim x^n$ 的系数都是一样的。

考虑**翻转系数**，记 $A_k(x)=x^kA(x^{-1})$ 表示 $A$ 反转 $x^0\sim x^k$ 的系数的结果（要求 $\deg A\le k$。这里强调一下翻转的长度，后面会用）

以 $x^{-1}$ 代 $x$：
$$F(x^{-1})=Q(x^{-1})G(x^{-1})+R(x^{-1})$$
两边乘 $x^n$，按 $F,Q,G,R$ 长度对应分配：
$$x^nF(x^{-1})=x^{n-m}Q(x^{-1})x^mG(x^{-1})+x^{n-m+1}x^{m-1}R(x^{-1})$$
根据 $A_k(x)=x^kA(x^{-1})$ 合并：
$$F_{n}(x)=Q_{n-m}(x)G_m(x)+x^{n-m+1}R_{m-1}(x)$$
在 $x^{n-m+1}$ 处截断 $R$：
$$F_{n}(x)\equiv Q_{n-m}(x)G_m(x)\pmod{x^{n-m+1}}$$

此时已经去掉了 $R$ 的影响，而 $\deg Q\le n-m$，于是在 $\bmod x^{n-m+1}$ 意义下 $Q_{n-m}(x)\equiv \dfrac{F_n(x)}{G_m(x)}$ 是唯一对应的，对 $G_m$ 求逆即可。

然后根据 $R(x)=F(x)-Q(x)G(x)$ 可以求出 $R$。

复杂度 $O(n\log n)$。
