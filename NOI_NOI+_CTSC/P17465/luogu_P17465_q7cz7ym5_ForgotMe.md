首先显然不可能每次修改后重新去筛，考虑能否快速通过旧的块筛直接推出新的块筛。

设修改前后分别为 $a_j = f_{\text{old}}(p^j), b_j = f_{\text{new}}(p^j)$，$a_0=b_0=1$，令 $E=\lfloor \log_p N \rfloor$。

考虑拟合一个系数 $c_0,\ldots,c_E$，使得

$$b_e = \sum_{j=0}^e c_j a_{e-j}$$

其中 $c_0=1$，$c$ 可以通过递推在 $\mathcal{O}(E^2)$ 的复杂度求出：

$$c_e = b_e - \sum_{j=0}^{e-1} c_j a_{e-j}$$

对于任意 $n=p^e t$，其中 $p\nmid t$，由积性可得

$$
\begin{aligned}
f_{\text{new}}(n) &= f(t)b_e \\
&= \sum_{j=0}^e c_j f(t)a_{e-j} \\
&= \sum_{j=0}^e c_j f_{\text{old}}(n/p^j)
\end{aligned}
$$

对 $n\le x$ 求和，得到：

$$
F_{\text{new}}(x) = F_{\text{old}}(x) + \sum_{j=1}^E c_j F_{\text{old}}\left(\left\lfloor \frac{x}{p^j}\right\rfloor\right)
$$

如果对 $\mathcal{D}(N)$ 中的每个元素直接暴力更新，复杂度最坏是 $\mathcal{O}(Q\sqrt{N}\log N)$ 的，会 tle。

令 $S = \lfloor \sqrt{N} \rfloor,K = \left\lfloor \frac{N}{S+1} \right\rfloor$，那么 $\mathcal{D}(N)$ 恰好由下面两部分构成，且没有重复：
- 小值：$1,2,\ldots,S$
- 大值：$\lfloor \dfrac{N}{i} \rfloor$，其中 $1\le i\le K$。

现在固定一个幂 $d=p^j$，需要给每个 $F(x)$ 加上 $c_j F_{\mathrm{old}}(\lfloor x/d \rfloor)$。

对于小值部分，$\lfloor x/d \rfloor = t$ 对应区间 $td \le x \le \min(S, (t+1)d - 1)$，使用差分实现区间加即可。

算一下复杂度为

$$\sum_{j\ge 1} \left\lfloor \frac{S}{p^j} \right\rfloor \le \frac{S}{p-1} = O(\sqrt{N})$$

对于大值部分，设 $H(i) = F\left(\left\lfloor \frac{N}{i} \right\rfloor\right)$，需要加上的值是 $c_j F_{\mathrm{old}} \left( \left\lfloor \frac{N}{id} \right\rfloor \right)$。

令 $M = \lfloor N/d \rfloor$，对 $\lfloor M/i \rfloor$ 做一次整除分块即可，注意整除分块的范围只需要到 $K$。

同样算一下复杂度为：

$$\sum_{j \ge 1} O \left( \sqrt{\frac{N}{p^j}} \right) = O \left( \frac{\sqrt{N}}{\sqrt{p} - 1} \right) = O(\sqrt{N})$$

于是本题就可以做到 $\mathcal{O}(N+Q(\sqrt{N}+\log^2N))$。
