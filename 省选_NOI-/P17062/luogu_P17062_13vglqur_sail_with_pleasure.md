### Subtask 1：
只要第一个人的骰子两面点数分别为最大点数和最小点数，这样无论第二个人的骰子投出什么点数都没有意义，胜负完全取决于第一个人的骰子投出的点数。

### Subtask 2：
可以在区间范围里进行暴力枚举。时间复杂度取决于具体暴力方式。

### Subtask 3：
允许各种较为复杂的构造通过，

### Subtask 4：

首先考虑一种 $n = \frac{k(k+1)}{2}$ 的构造方案。我们可以想一下如何从 $k$ 的构造方案过渡到
 $k+1$ 的构造方案，从而完成递归构造。
 
 假如现在 $k$ 个人的获胜概率均 $\frac{1}{k}$，我们现在想让它们的获胜概率全变为 $\frac{1}{k+1}$ 且引入一个新骰子，那么我可以让这个新骰子的 $k$ 个面的点数完全小于原来所有骰子的所有点数，且让一个面的点数完全大于原来所有骰子的所有面数。这样就构造出了一个 $k+1$ 面的骰子且不影响原来骰子的点数分配。

有了这种构造方案之后，$n>\frac{k(k+1)}{2}$ 的构造方案就也很显然了。我们只需要把递归构造的最中间的，也就是第一个骰子的面数一直增大，点数也一直放正中间的点数即可，显然不影响最终构造。

 
**必要性的证明：$n\ge \frac{k(k+1)}{2}$**

假设存在合法方案，且每人获胜概率相等。因为每次投掷恰有一个最大值，故每人获胜概率均为 $\frac{1}{k}$。

将骰子按各自最大点数从大到小排序（数字 $1\sim n$ 各出现一次，最大点数两两不同）。设排序后各骰子面数为 $b_1,b_2,\dots,b_k$。

考虑前 $r$ 个骰子（$1\le r\le k-1$）。若前 $r$ 个骰子中至少有一颗投出自身的最大点数，则胜者必属于前 $r$ 个骰子，因此

$$
\Pr(\text{前 }r\text{ 个骰子中至少一颗投出自身最大点数})
\le \Pr(\text{胜者属于前 }r\text{ 个骰子}) = \frac{r}{k}.
$$

左边等于 $\displaystyle 1-\prod_{i=1}^r\left(1-\frac1{b_i}\right)$，于是

$$
1-\prod_{i=1}^r\left(1-\frac1{b_i}\right) \le \frac{r}{k}
\quad\Longrightarrow\quad
\prod_{i=1}^r\left(1-\frac1{b_i}\right) \ge \frac{k-r}{k}. \qquad (1)
$$

定义 $P_0=1$，$P_i=\prod_{j=1}^i\left(1-\frac1{b_j}\right)$，再令 $x_i=kP_i$。由 $(1)$ 知 $x_i\ge k-i$，且 $x_0=k$。

令 $d_i=x_{i-1}-x_i$。由于 $x_i=x_{i-1}\left(1-\frac1{b_i}\right)$，得

$$
d_i=\frac{x_{i-1}}{b_i}\quad\Longrightarrow\quad b_i=\frac{x_{i-1}}{d_i}. \qquad (2)
$$

由 $x_i\ge k-i$ 知 $x_0-x_i\le i$，即

$$
d_1+d_2+\cdots+d_i\le i. \qquad (3)
$$

又有 $x_{i-1}\ge k-i+1$。记 $c_i=k-i+1$，则由 $(2)$ 得 $b_i\ge \dfrac{c_i}{d_i}$，于是

$$
\sum_{i=1}^{k-1} b_i \ge \sum_{i=1}^{k-1}\frac{c_i}{d_i}. \qquad (4)
$$

下面证明 $\displaystyle\sum_{i=1}^{k-1}\frac{c_i}{d_i}\ge\sum_{i=1}^{k-1}c_i$。

对任意 $d>0$，有 $\frac1d-1\ge 1-d$，因为

$$
\frac1d-1-(1-d)=\frac{(d-1)^2}{d}\ge0.
$$

从而

$$
\frac{c_i}{d_i}-c_i = c_i\left(\frac1{d_i}-1\right) \ge c_i(1-d_i),
$$

所以

$$
\sum_{i=1}^{k-1}\left(\frac{c_i}{d_i}-c_i\right) \ge \sum_{i=1}^{k-1}c_i(1-d_i). \qquad (5)
$$

再证右边非负。令 $E_i=(d_1+\cdots+d_i)-i$，由 $(3)$ 知 $E_i\le0$。注意 $c_i=k-i+1$，故 $c_i-c_{i+1}=1>0$。利用 Abel 变换：

$$
\sum_{i=1}^{k-1}c_i(d_i-1) = c_{k-1}E_{k-1} + \sum_{i=1}^{k-2}(c_i-c_{i+1})E_i.
$$

每个 $E_i\le0$，系数 $c_{k-1}$ 和 $c_i-c_{i+1}$ 均为正，故

$$
\sum_{i=1}^{k-1}c_i(d_i-1)\le0 \quad\Longrightarrow\quad \sum_{i=1}^{k-1}c_i(1-d_i)\ge0.
$$

代入 $(5)$ 得 $\displaystyle\sum_{i=1}^{k-1}\frac{c_i}{d_i}\ge\sum_{i=1}^{k-1}c_i$。再结合 $(4)$：

$$
\sum_{i=1}^{k-1}b_i \ge \sum_{i=1}^{k-1}c_i = \sum_{i=1}^{k-1}(k-i+1) = k+(k-1)+\cdots+2.
$$

最后 $b_k\ge1$，因此

$$
n = \sum_{i=1}^k b_i \ge \bigl[k+(k-1)+\cdots+2\bigr] + 1 = \frac{k(k+1)}{2}.
$$

所以当 $n<\dfrac{k(k+1)}{2}$ 时无解。
