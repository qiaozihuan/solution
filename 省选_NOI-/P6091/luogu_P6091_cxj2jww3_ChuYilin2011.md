这道题就记这些：

- 对一正整数 $n$，当且仅当 $n=2,4,p^\alpha,2p^\alpha$（$p$ 为一奇素数，$\alpha$ 是正整数）时，$n$ 有原根。（有题解说 $1$ 也有，但题中已经说 $1\le g\le n-1$ 了，好像不太对。）
- 对一有原根的正整数 $n$，其最小原根不超过 $n^{0.25}$ 级别。
- 对一有原根的正整数 $n$，设最小原根为 $g$，取正整数 $\alpha\ (\gcd(\alpha,\varphi(n))=1)$，那么 $g^\alpha$ 也是 $n$ 的原根。

具体怎么证，楼上 dalao 已经说过了。

所以，先预处理出所有有原根的数，以及 $\varphi$ 值。然后在每一次询问中，先找最小原根，再通过最小原根找所有原根。

对了，最小原根 $g$ 除了要满足 $g^{\varphi(n)}\equiv1\pmod n$ 以外，注意看阶的定义中**最小**二字，所以 $g$ 还要满足对于任意小于 $\varphi(n)$ 的正整数 $k$，有 $g^k\not\equiv1\pmod n$。而我们不可能直接枚举 $k$。

这就牵扯到阶的一个性质：

> 若 $a^n\equiv1\pmod m$，则 $\delta_m(a)|n$。

这里给出证明：令 $n=q\delta_m(a)+r(q,r\in\mathbb{N}^* ,0\le r<\delta_m(a))$（就是带余除法的意思）。采用反证法，若 $r>0$，由 $a^{\delta_m(a)}\equiv1\pmod m$ 得

$$a^r\equiv a^r(a^{\delta_m(a)})^q\equiv a^n\equiv1\pmod p$$

即 $a^r\equiv1\pmod m$。但有 $\delta_m(a)>r$，与阶的最小性矛盾，故 $r=0$，此时 $\delta_m(a)|n$。

又由 $a^{\varphi(m)}\equiv1\pmod m$，则由该性质得 $\delta_m(a)|\varphi(m)$ 恒成立。

回到正题，那么 $\delta_n(g)|\varphi(n)$。于是，我们只需要检验 $\varphi(n)$ 的真因子即可。

再进一步，我们可以得到 $\varphi(n)$ 的标准分解，设其为 $\prod_{i=1}p_i^{\alpha_i}$。那么检验所有的 $\dfrac{\varphi(n)}{p_i}$ 即可，因为其所有真因子的倍数都包含在里面了。

这样就能以 $O(n^{0.25}\log n)$ 的时间复杂度得出最小原根，然后按上面所说的写就行了。总时间 $O(T(n^{0.25}\log n+\varphi(n)\log n))$（第二个 $\log$ 用在求 $\gcd$ 中）。
