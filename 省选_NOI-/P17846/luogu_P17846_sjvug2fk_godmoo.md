套路题。

可重集没意义，将 $A, B$ 视作不可重集。设 $S$ 为序列内所有数组成的不可重集，再设 $M = \max S, G = \gcd S$，判掉 $\lvert S\rvert = 1$ 的平凡情况后，不难发现一个看着很优秀的平凡构造：令 $A = \{M\}, B = S \setminus A$，这样答案至少是 $M + G$。

不难发现 $\min(\lvert A\rvert, \lvert B\rvert)\ge 2$ 的构造一定不优。

::::info[证明]
由于 $f(A) \mid \max A$，而 $f(A) \le \min A \lt \max A$，故 $f(A)$ 不超过 $\frac{\max A}{2}$。$B$ 同理。于是 $f(A) + f(B)$ 不会超过 $M$，不优于平凡构造。
::::

于是 $A, B$ 中必然有一个仅含一个元素，下面钦定 $A = \{x\}$。此时，令 $B = S \setminus \{x\}$ 不劣，于是答案为：

$$\max_{x \in S} x + \gcd(S \setminus \{x\}).$$

尝试发现难以快速动态维护。考虑进一步去除不优的方案。发现对于 $\gcd(S \setminus \{x\}) = G$ 的情况，其答案不超过 $M + G$，不优于平凡构造。我们声称：满足 $\gcd(S \setminus \{x\}) \gt G$ 的 $x$ 很少。

为什么？设 $S = \{x_1, x_2, \dots, x_k\}$，若 $\gcd(S \setminus \{x_i\}) \gt G$，则存在一个质数 $p$，使得 $\frac{x_i}{G}$ 是 $\frac{x_{1 \sim k}}{G}$ 中唯一不含质因子 $p$ 的。若存在 $t$ 个这样的 $x_i$，那么 $M$ 至少是 $\frac{\mathrm{Primorial}(t)}{2}$，其中 $\mathrm{Primorial}(t)$ 表示前 $t$ 个质数的乘积。手算一下可以发现 $t_{\max} \le 9$。

于是可能更优的方案被压缩到了 $9$ 种，考虑如何快速找到它们。任取 $S$ 中一元素，以 $x_1$ 为例，直接贡献 $x = x_1$ 的方案，对于 $x = x_{2 \sim k}$ 的方案，由前面的分析，其对应的 $p$ 必然满足 $p \mid x_1$。故枚举 $x_1$ 的所有质因子 $p$，若存在唯一元素 $x_t$ 不被 $pG$ 整除，则贡献 $x = x_t$ 的方案。

使用值域线段树维护 $S$，需要支持查询全局最大值和区间 $\gcd$。「存在唯一元素 $x_t$ 不被 $pG$ 整除」的判定及寻找也可以在线段树上完成，找到两个元素时就退出，复杂度就是 $\mathcal O(\log V)$ 的。

寻找 $x_1$ 的质因子（可能）需要 PR 分解。

总复杂度 $\mathcal O(n\log V + q(\log V \cdot 9 + F(V))$，其中 $F(V)$ 是分解质因数的复杂度。

哦对了，其实 Primorial 逆是 $\frac{\ln V}{\ln\ln V}$ 级别的，但是为了方便理解复杂度里就直接写成常数了 $9$ 了。
