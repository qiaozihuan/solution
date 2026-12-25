喜提你谷最劣解。

注意到 $22309287 = 3 \times 7 \times 11 \times 13 \times 17 \times 19 \times 23$，分别求解再 CRT 合并即可。

设第 $i$ 个操作使用 $k_i$ 次，则根据 Lucas 定理

$$\binom{S}{k_1,k_2,\dots,k_n} = \prod_{j=0}^{\infty} \binom{S_j}{k_{1,j},k_{2,j},\dots,k_{n,j}}$$

其中 $S$ 为总操作次数，$x_j$ 表示 $x$ 在 $p$ 进制下第 $j$ 位。

此外容易证明，$k_1+k_2+\dots+k_n$ 在 $p$ 进制下不能产生进位。

这是因为根据勒让德定理，有

$$\begin{aligned} v_p\left(\dfrac{S!}{\prod_i k_i!}\right) &= v_p(S!)-v_p\left(\prod_i k_i!\right) \\&= \sum_{j=1}^{\infty} \left( \lfloor \dfrac{S}{p^j} \rfloor -\sum_i \lfloor  \dfrac{k_i}{p^j} \rfloor \right) \\&= \sum_{j=1}^{\infty} \left( \dfrac{S-S_{\bar j}}{p^j} -\sum_i \dfrac{k_i-k_{i,\bar{j}}}{p^j}\right) \\&= \sum_{j=1}^{\infty} \left( \dfrac{\sum_i k_{i,\bar j}-S_{\bar j}}{p^j} \right) \end{aligned}$$

其中 $x_{\bar j} = \sum\limits_{q<j} x_{q}p^q$ 是 $x$ 在 $p$ 进制下低 $j$ 位的截取。

当没有进位的时候 $\sum_i k_{i,\bar j}=S_{\bar j}$ 原式为 $0$；当 $j \to j+1$ 有进位的时候，会且只会影响 $j$ 对应的和式，综上没有进位。

我们从高到低设计数位 dp，设

$$f_{\text{pos},\text{rcx},\text{rcy},\text{tk},\text{tr}}$$

表示：

+ 当前枚举到第 $\text{pos}$ 位；
+ 需要在 $x$ 轴方向有 $\text{rcx}$ 的进位；
+ 需要在 $y$ 轴方向有 $\text{rcy}$ 的进位；
+ 是否紧逼 $c_i$ 上界（$n$ 位二进制数 $\text{tk}$）；
+ 是否紧逼矩形边界（$4$ 位，分别表示矩形 $x$ 轴方向上界、下界，以及 $y$ 轴方向）；

对于 $\text{tk}=\text{tr}=0$ 的转移我们可以预处理出来，这样会更快。

:::info[时间复杂度如何分析？多变量预警]

记 $M=7$ 表示原模数的质因子个数、$p_{\max}$ 表示最大质数 $23$、$D$ 表示 $p$ 进制下最大数位长度 $42$（这是因为 $3^{42}>4 \times 10^{18}$）、$C$ 表示最大进位范围 $5$（因为 $[0,4]$）、$K,R$ 分别表示 $\text{tk},\text{tr}$ 状态数 $16$。

对于预处理，时间

$$\mathcal O\left(M \cdot C^2 \cdot \binom{p_{\max}+3}{4}\right)$$

大约是 $2.6 \times 10^6$ 次运算。

对于数位 dp，考虑 $\text{tk}=\text{tr}=0$ 只需要 $\mathcal O(D \cdot C^2) \times \mathcal O(C^2)$ 进行 $2.6 \times 10^4$ 次运算；否则，大概有 $V=\mathcal O(D \cdot C^2 \cdot (K+R))$ 数量级的状态，综上

$$\mathcal O\left(Q \cdot M \cdot \left( D \cdot C^4 + V \cdot \binom{p_{\max}+3}{4} \right)\right)$$

我们量化为 $10^5 \sim 10^6$ 数量级。

最后 CRT 是平凡的，可忽略不计：

$$\mathcal O(Q \cdot M \cdot \log(\text{mod}))$$

实际运行速度还是比较快的。

:::
