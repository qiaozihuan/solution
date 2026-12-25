## P7028 [NWRRC2017] Joker

### 题意

给定长度为 $n$ 的序列 $a$，定义 $A = \sum\limits_{i \le n} a_i [a_i \ge 0]$，$B = -\sum\limits_{i \le n} a_i [a_i < 0]$，定义序列 $b$ 满足 $b_i = \begin{cases} a_i / A & a_i \ge 0 \\ a_i / B & a_i < 0 \end{cases}$，求 $b$ 的前缀和的最大值的位置。有 $q$ 此修改，每次修改形如 $a_x \gets y$，再初始时和每次修改后输出上述问题的答案。

$n, q \le 1.2 \times 10^5$，任意时刻 $A, B \le 10^9$。

### 分析

考虑记 $f_i = \sum\limits_{j \le i} b_j [a_i \ge 0], g_i = -\sum\limits_{j \le i} b_j [a_i < 0]$，那么问题所求即 $\arg\max\limits_i (f_i / A - g_i / B)$，转化一下即 $\arg\max\limits_i (f_i - g_i \times \dfrac{A}{B})$。

可以将这个看作是凸包上求截距最大值，显然可以直接通过分块（重构所在块，其它打标记）做到在线 $\mathcal O(m \sqrt{n \log n})$，但是离线有更优秀的做法。

考虑根号重构，记每 $B$ 次询问重构一次。将询问涉及到的位置标为关键点，显然至多有 $B$ 个。不难发现对于每一个块，$A / B$ 是固定的，可以直接算出。

一个直接的想法是对于整个数组建上凸壳，那么按斜率排序后结合指针移动可以做到线性查询 $B$ 个询问。发现问题在于 $B$ 个关键点的值可能发生变化，于是考虑分段，满足只有第一个元素可能是关键点，显然可以将序列分为不超过 $B$ 段。

记 $f', g'$ 表示这 $B$ 次修改之前的 $f, g$ 数组。那么对于每一段，我们可以对 $B$ 个询问各算出一个额外的贡献 $h$，表示实际上的值是 $f'_i - g'_i \times \dfrac{A}{B} + h$，显然对于一个固定的询问这一段中的 $i$ 对应的$h$ 是相同的。那么直接结合上述提到的做法就可以解决这一段的贡献了，由于最多 $B$ 段，所以这一部分的复杂度是 $\mathcal O(n + B^2)$。

总复杂度是 $\mathcal O((n + B^2) \times \dfrac{m}{B})$。平衡一下，最优复杂度 $\mathcal O(m \sqrt n)$。

### Code

代码：<https://pastebin.com/25tF3pqK>。
