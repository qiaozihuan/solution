声明: 写作过程中多次使用 AI 检验并修改病句、斟酌用词与行文,
论证的展开亦有 AI 参与;
思路均出自魔女の理团队的各出题人、验题人及我的个人理解.

**约定.** 根据个人习惯, 所有数组下标从 $0$ 开始.
这可能影响你对**奇数位置**等术语的理解.

**总结.** 先用 Fourier 反演把卷积计数写成 $c(t)^k$ 的加权和, 再由二次 Gauss
和恒等式和 $G$ 的精确值写出显式公式. 文中也给出 Dirichlet 用 Poisson
求和与微积分证明 $G$ 精确值的经典方法.

**题目描述.** 设计算法, 对给定的奇素数 $p, p'$, 多次计算
$$F(x, k) = \sum_{\substack{\sum_{i=0}^{k-1} u_i = x \\ u_i \in \mathbb F_p^{\times 2}}} 1$$
对 $p'$ 取模的值, 其中 $x \in \mathbb F_p$.

本题解用 Gauss 和处理, 重点是证明 Gauss 和公式.

取 $\omega = \mathrm e^{2 \pi \mathrm i / p}$, 定义
$G(x, k) = 2^k F(x, k)$.

先引用 Fourier 反演公式:
$$[z = 0] = \dfrac 1p \sum_{u \in \mathbb F_p} \omega^{uz},$$ 由于
Fourier 变换使卷积对角化, 设 $h(x) = 2[x \in \mathbb F_p^{\times 2}]$,
其 Fourier 变换为
$c(t) = \sum_{y \in \mathbb F_p^\times} \omega^{ty^2}$, 可得
$$p \cdot G(x, k) = \sum_{t \in \mathbb F_p} \omega^{-tx} c(t)^k.$$

设 Legendre 符号 (即二次特征) $$\chi(x) = \begin{cases}
    1, & x \in \mathbb F_{p}^{\times 2}; \\
    0, & x = 0; \\
    -1, & \text{其他情况}.
\end{cases}$$

**定理 C.1 (二次 Gauss 和恒等式).** 当 $t \ne 0$ 时, $c(t) = \chi(t) \cdot G - 1$, 其中
$G$ 是 Gauss 和 $$G = \sum_{t \in \mathbb F_p} \omega^{t^2}.$$

**证明.** 对 $x\ne0$, 对 $\chi$ 的 Fourier 变换作变量替换, 得
$\hat{\chi}(x)=\sum_{t\in\mathbb F_p}\chi(x^{-1}t)\omega^t=\chi(x)\hat{\chi}(1)$.
又因 $\chi(t)+1$ 等于 $t$ 在 $0^2,1^2,\ldots,(p-1)^2$ 中的出现次数, 故
$$\begin{aligned}
\hat{\chi}(1) &= \sum_{t \in \mathbb F_p} (\chi(t) + 1) \omega^t - \sum_{t \in \mathbb F_p} \omega^t \\
&= \sum_{t \in \mathbb F_p} \omega^{t^2} - 0 = G.
\end{aligned}$$ 于是
$$c(x) + 1 = \sum_{u \in \mathbb F_p} (\chi(u) + 1) \omega^{ux} = \hat{\chi}(x) + 0 = \chi(x) \cdot G,$$
即为所要证的恒等式.

又显然 $c(0) = p - 1$.

$\blacksquare$

由此
$$p \cdot G(x,k) = (p-1)^k + \sum_{t \ne 0} \omega^{-tx} \cdot \left(\chi(t) \cdot G -1\right)^k.$$
分别统计 $\alpha = G-1$ 与 $\beta = -G-1$ 的贡献并整理, 可得
$$p \cdot G(x, k) = (p-1)^k + \dfrac{\alpha + \beta}{2} \sum_{t \in \mathbb F_p^\times} \omega^{-tx} + \dfrac{\alpha - \beta}{2} \sum_{t \in \mathbb F_p^\times} \chi(t) \omega^{-tx},$$
即 $$\sum_{t \in \mathbb F_p^\times}\omega^{-tx}=
\begin{cases}
p-1,&x=0,\\
-1,&x\ne0,
\end{cases} \qquad
\sum_{t \in \mathbb F_p^\times}\chi(t)\omega^{-tx}=
\begin{cases}
0,&x=0,\\
\chi(-x)G,&x\ne0.
\end{cases}$$

问题归结为计算 $G$, 为此下面罗列几个经典结论.

**定理 C.2 (Gauss 和, I).** $$G^2 = \begin{cases}
p, & p \equiv 1 \pmod 4, \\
-p, & p \equiv 3 \pmod 4.
\end{cases}$$

**证明.** 先将 $G^2$ 展开为
$$G^2 = \sum_{x, y \in \mathbb F_p^{\times}} \chi(x/y) \omega^{x+y},$$
令 $t=\dfrac xy$, 则
$$G^2 = \sum_{t \in \mathbb F_p^\times} \chi(t) \sum_{x \in \mathbb F_p^{\times}} \omega^{x(1+t)}.$$
内层和分两种情况:

- 当 $t = -1$ 时, 和为 $p-1$;

- 当 $t \ne -1$ 时, 由 Fourier 反演公式
  $\sum_{x \in \mathbb F_p} \omega^{x(1+t)} = 0$, 故在
  $\mathbb F_p^{\times}$ 上求和得 $-1$.

于是
$$G^{2} = (p-1)\chi(-1) - \sum_{t \in \mathbb F_p \setminus \{-1\}} \chi(t),$$
再由 $\sum_{t \in \mathbb F_p} \chi(t) = 0$ 得
$\sum_{t \in \mathbb F_p \setminus \{-1\}} \chi(t) = -\chi(-1)$, 故
$G^2 = p \chi(-1)$.

$\blacksquare$

**定理 C.3 (Gauss 和, II).** $$G = \begin{cases}
\sqrt p, & p \equiv 1 \pmod 4, \\
\mathrm i \sqrt p, & p \equiv 3 \pmod 4.
\end{cases}$$

**证明.** 此证明用到微积分. 先陈述 Poisson 求和公式的不连续版本: 若
$g(x)=\dfrac{f(x^+)+f(x^-)}2$, 则
$$\sum_{x \in \mathbb Z} g(x) = \sum_{x \in \mathbb Z} \hat f(x).$$

考虑 $e(x) = \exp (2 \pi \mathrm i x)$, 构造函数 $$f(x) = \begin{cases}
    e(x^2 / p), & x \in [0, p]; \\
    0, & \mathrm{otherwise}.
\end{cases}$$ 套用 Poisson 求和公式, 得
$$G = \sum_{x \in \mathbb Z} f(x) = \sum_{x \in \mathbb Z} \hat f(x) = \sum_{x \in \mathbb Z} \int_0^p e\left(\dfrac{t^2}{p}-tx\right) \mathrm dt.$$
对 $\dfrac {t^2}{p} - tx$ 配方并换元, 得
$$G = \sum_{k \in \mathbb Z} e\left(-\dfrac{pk^2}{4}\right) \sqrt p \cdot \int_{-k\sqrt p/2}^{(1-k/2) \sqrt p} e(u^2) \mathrm du.$$
令 $I_k=[-k\sqrt p/2,(1-k/2)\sqrt p)$, 则
$$\bigsqcup_{k \in \mathbb Z} I_{2k} = \bigsqcup_{k \in \mathbb Z} I_{2k+1} = \mathbb R.$$
遂得
$$G = (1 + e\left(-\dfrac p4\right)) \sqrt p \int_\mathbb R e(u^2) \mathrm du.$$

再算积分 $I=\int_\mathbb R e(u^2)\,\mathrm du$. 在上述论证中取 $p=3$,
直接算得 $G(3)=\sqrt3\,\mathrm i$. 又
$\sqrt3\,\mathrm i=(1+\mathrm i)\sqrt3\,I$, 故
$I=\dfrac{1+\mathrm i}{2}$. 分别代入 $p\equiv1\pmod4$ 与
$p\equiv3\pmod4$, 即得 $G$ 的值.

$\blacksquare$
