纯代数题解，真好玩。

:::info[容易注意到的性质]
首先，回顾一下 $k-$ 完美的定义。

> 如果陶陶能够将重量不超过 $k$ 的苹果放入篮子中，使得第一个篮子中苹果的重量之和等于 $x$，而第二个篮子中苹果的重量之和等于 $y$，则称 $(x,y)$ 是 $k$ 的可达到对。如果对于所有满足 $0 \le x \le a$ 和 $0 \le y \le b$ 的 $x$ 和 $y$，$(x,y)$ 都是 $k$ 的可达到对，则称 $(a,b)$ 是 $k−$ 完美的。

即，如果存在 $0 \le x \le a$ 和 $0 \le y \le b$ 不是 $k$ 的可达到对，则 $(a,b)$ 不是 $k-$ 完美的。

而对于任意一个 $k$，显然我们只可能选满足 $w_i \le k$ 的 $w_i$ 放进篮子。

这启发我们应该对 $w$ 进行排序，并且对于 $1 \le i \le n$，应能找到一个“最小的”$(a_i,b_i)$，使其不是 $k$ 的可达到对。于是对于 $a \ge a_i$ 和 $b \ge b_i$，$(a,b)$ 不是 $k-$ 完美的。
:::

:::success[结论]
首先将 $w$ 从小到大排序。

定义 $S_i$ 为 $i$ 的前缀和。

定义前缀最小值 $C$：

$$
C_0 = \inf
$$

$$
C_{i}=\left\{\begin{array}{ll}
\min \left(C_{i-1}, S_{i-1}-w_{i}+1\right), & 2\left(w_{i}-1\right)>S_{i-1}, \\
C_{i-1}, & 2\left(w_{i}-1\right) \leq S_{i-1} .
\end{array}\right.
$$

定义 $L = \min(k, b)$，$m=\max \left\{i \mid w_{i} \leq L\right\}$，则 $(a,b)$ 是 $k-$ 完美的条件为：

$$
\left\{\begin{array}{l}
a+b \le S_{m} \\
a \le C_{m}
\end{array}\right.
$$
:::

:::::info[证明]
$a + b \le S_m$ 明显是一个必要条件，这里不再证明。

下面为第二个式子的证明。

:::info[必要性]
对每个 $1 \le i \le m$，取矩形内的点

$$
(x_i,y_i) = (\min (a, w_i - 1), \min (b, w_i - 1))
$$

因此 $x_i, y_i< w_i$，因为 $w$ 已排序，所以必须满足

$$
x_i + y_i \le S_{i - 1}
$$

即

$$
\min (a, w_i - 1) + \min (b, w_i - 1) \le S_{i - 1}
$$

又因为 $\min(b, w_i) - 1 = w_i - 1$，所以

$$
\min (a, w_i - 1) + w_i - 1 \le S_{i - 1}
$$

令 $t = w_i - 1$，分类讨论：

- $2t \le S_{i - 1}$，则
  $$
  \min(a, t) + t \le 2t \le S_{i - 1}
  $$
  因此不等式恒成立。
- $2t \le S_{i - 1}$，则 $S_{i - 1} - t < t$，因为
  $$
  \min(a,t) \le S_{i - 1} - t
  $$
  所以
  $$
  a \le S_{i - 1} - t = S_{i - 1} - w_i + 1
  $$

因此每个 $2t > S_{i - 1}$ 都会给 $a$ 增加一个上界，将所有上界取交集，得到

$$
a \le C_m
$$

所以必要性成立。
:::

::::info[充分性]
首先证明一个引理：对于前 $m$ 个苹果，如果 $(x,y)$ 满足

$$
x + y \le S_m
$$

且对于每个 $1 \le i \le m$ 都有

$$
\begin{equation}
\min(x, w_i - 1) + \min(y, w_i - 1) \le S_{i - 1}
\end{equation}
$$

则 $(x,y)$ 一定可以达到。

:::info[引理证明]
从最大的苹果开始倒序贪心构造。

假设当前处理到 $w_i$，两个篮子的剩余重量为 $x^{\prime}, y^{\prime}$，且有

$$
x^{\prime} + y^{\prime} \le S_i
$$

分类讨论：

- $x^{\prime} + y^{\prime} \le S_{i - 1}$，此时不用使用 $w_i$。
- $x^{\prime} + y^{\prime} > S_{i - 1}$，此时必须使用 $w_i$，根据条件 $(1)$ 有
  $$
  \min(x^{\prime}, w_i - 1) + \min(y^{\prime}, w_i - 1) \le S_{i - 1}
  $$
  假设 $x^{\prime}, y^{\prime} < w_i - 1$，则有
  $$
  \min(x^{\prime}, w_i - 1) + \min(y^{\prime}, w_i - 1) = x^{\prime} + y^{\prime} > S_{i - 1}
  $$
  与假设矛盾，所以此时必然可以将 $w_i$ 放进一个篮子里，放入后总重量变为
  $$
  x^{\prime\prime} + y^{\prime\prime} = x^{\prime} + y^{\prime} - w_i \le S_i - w_i = S_{i - 1}
  $$
  因此大条件对于更小的苹果仍然成立

故可以将所有的苹果处理完直至 $x^{\prime} + y^{\prime} = 0$，引理得证。
:::

取任意 $(x,y)$，使 $0 \le x \le a$，$0 \le y \le b$。

由 $a + b \le S_m$ 得

$$
x + y \le a + b \le S_m
$$

结合 $(1)$ 式得

$$
\min(x, w_i - 1) + \min(y, w_i - 1) \le \min(a, w_i - 1) + \min(b, w_i - 1) \le S_m
$$

因此，$(x,y)$ 是 $k$ 可达的，于是得到 $(a,b)$ 为 $k-$ 完美的。

充分性成立。
::::
:::::

:::info[总体思路]
对 $w$ 进行排序并预处理出 $S$ 和 $C$。

对于每个询问，定义 $L = \min(k, b)$，在 $w$ 中二分找到最大值 $w_m \le L$，最后判断

$$
Yes \iff
\left\{\begin{array}{l}
a+b \le S_{m} \\
a \le C_{m}
\end{array}\right.
$$

即可。

时间复杂度 $O(n \log n + q \log n)$。
:::

:::info[彩蛋]
机房的 [Galx\_Trail](https://www.luogu.com.cn/user/1032797) 为了跑最优解使用了基数排序，太坏了。
:::
