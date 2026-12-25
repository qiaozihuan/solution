---

> 爆爆标。

不想看那个考场上逆天格雷码做法，然后由 Gemini 3.1 Pro 启发，给出一个 $n \times 2^n$ 的做法。目前最优解第 $7$ 个，不知道前面那些大佬都是写的什么。

已知每个人的期望得分 $x_i$，令 $r_i$ 表示第 $i$ 个人在这 $j$ 道题上的得分。要求构造一个标准答案，使得 $\sum_{i = 1}^{n} |r_i - x_i|$ 最大。

因为性质 $|r_i - x_i| = \max(r_i - x_i, x_i - r_i)$，这就等价于手动给每个 $r_i - x_i$ 钦定符号，从而避开难处理的绝对值，我们引入符号变量 $c_i \in \{-1, 1\}$，将原式改写为：

$$
\max_{c \in \{-1, 1\}} \sum_{i=1}^{n} c_i (r_i - x_i) = \max_{c \in \{-1, 1\}} \sum_{i=1}^{n} c_i r_i - \sum_{i=1}^{n} c_i x_i
$$

对于前半部分，因为每一个题 $j$ 都是独立的，并且每个题的答案只有 $A$ 或者 $B$。所以我们要构造的标准答案只需在每一道题上贪心选取 $A$ 或 $B$ 即可。假设当前已经知道了符号 $c_1 \cdots c_n$，设 $\text{sumA}_j$ 表示第 $j$ 道题标准答案选 $A$ 的贡献，$\text{sumB}_j$ 表示第 $j$ 道题标准答案选 $B$ 的贡献。

$$
\text{sumA}_j = \sum_{i=1}^n c_i [s_{i,j} = \text{'A'}] \\ \text{sumB}_j = \sum_{i=1}^n c_i [s_{i,j} = \text{'B'}]
$$

其中 $x$ 为真时 $[x] = 1$，$x$ 为假时 $[x] = 0$。

那么对于第 $j$ 题，最大得分为 $\max(\text{sumA}_j, \text{sumB}_j)$。

因此，问题转化为求出最优的 $c_i \in \{-1, 1\}$，使得：$\sum_{j=1}^m \max(\text{sumA}_j, \text{sumB}_j) - \sum_{i=1}^n c_i x_i$ 最大。

到这里都是我们作为人类选手能够正常想到的范围，然后对于下一步的处理 Gemini 3.1 pro 指出了一个关键的性质：

$$
\max(i,j) = \frac{i+j + |i-j|}{2}
$$

所以 $\max(\text{sumA}_j, \text{sumB}_j) = \frac{1}{2}(\text{sumA}_j + \text{sumB}_j) + \frac{1}{2}\vert{}\text{sumA}_j - \text{sumB}_j\vert{}$。

对于 $\text{sumA}_j + \text{sumB}j$，$\text{sumA}_j + \text{sumB}_j = \sum_{i=1}^{n} c_i \times \big( [s_{i,j} = \text{'A'}] + [s_{i,j} = \text{'B'}] \big)$。

因为第 $i$ 个人只能选 $A$ 或 $B$，所以：

$$
\text{sumA}_j + \text{sumB}_j = \sum_{i=1}^{n} c_i
$$

$$
\text{sumA}_j - \text{sumB}_j = \sum_{i=1}^{n} c_i \times \big( [s_{i,j} = \text{'A'}] - [s_{i,j} = \text{'B'}] \big)
$$

这个括号里的值，如果选 $A$ 它是 $1$，如果选 $B$ 它是 $-1$。为了把它塞进位运算里，我们再次引入 $01$ 变量： 令 $C_i=0$ 代表 $c_i = 1$，$C_i=1$ 代表 $c_i = -1$，令 $M_{j,i} \in \{ 0,1 \}$，如果选 $A$ 则 $M_{j,i} = 0$，如果选 $B$ 则 $M_{j,i} = 1$。 所以上面那个括号里面的值正好就是 $(-1)^{M_{j,i}}$。

因为：

$$(-1)^{C_i} \times (-1)^{M_{j,i}} = (-1)^{C_i \oplus M_{j,i}}
$$

所以：

$$
\text{sumA}_j - \text{sumB}_j = \sum_{i=1}^n (-1)^{C_i \oplus M_{j,i}},C_i \oplus M_{j,i} \in \{0,1 \}
$$

就是状压一下，令 $C$ 为一个 $n$ 位二进制表示每个人的符号，$M_j$ 位一个 $n$ 位二进制表示全班在第 $j$ 题的作答情况。

设 $C \oplus M_j$ 有 $k$ 个位是 $1$，这就意味着有 $k$ 个 $(-1)$，以及 $(n-k)$ 个 $(+1)$。它们的和显然是：$(n - k) \times 1 + k \times (-1) = n - 2k$。也就是说：$\vert{}\text{sumA}_j - \text{sumB}_j\vert{} = \vert{}n - 2 \times \text{popcount}(C \oplus M_j)\vert{}$。

把上面的推导带入：

$$
\sum_{j=1}^m \max(\text{sumA}_j, \text{sumB}_j) - \sum_{i=1}^n c_i x_i = \sum_{j=1}^m \left[ \frac{1}{2} \sum_{i=1}^n c_i + \frac{1}{2} \vert{}n - 2 \times \text{popcount}(C \oplus M_j)\vert{} \right] - \sum_{i=1}^n c_i x_i
$$

注意前面这一项 $\frac{1}{2} \sum_{i=1}^n c_i$ 与 $j$ 无关，一共有 $m$ 道题，直接提出来变成 $\frac{m}{2} \sum c_i$，和后面的期望得分合并：

$$
= \sum_{i=1}^n c_i \left( \frac{m}{2} - x_i \right) + \frac{1}{2} \sum_{j=1}^m \vert{}n - 2 \times \text{popcount}(C \oplus M_j)\vert{}
$$

对于这个式子的后半部分 $\sum_{j=1}^m \vert{}n - 2 \times \text{popcount}(C \oplus M_j)\vert{}$，这里的 $M_j$ 是第 $j$ 题全班学生的作答状态（一个 $0$ 到 $2^n-1$ 之间的整数）。不同的题目，其作答状态 $M_j$ 可能会重复。

套路地，我们可以统计每个状态 $M$ 到底在 $m$ 道题中出现了多少次？

定义一个大小为 $2^n$ 的数组 $A$：

$$A[M] = \sum_{j=1}^m [M_j == M]$$

这样就能把原本对 $m$ 道题的遍历，转化为对所有 $2^n$ 种可能状态 $M$ 的遍历：

$$\sum_{j=1}^m \vert{}n - 2 \times \text{popcount}(C \oplus M_j)\vert{} = \sum_{M=0}^{2^n-1} A[M] \times \vert{}n - 2 \times \text{popcount}(C \oplus M)\vert{}$$

观察式子中和状态相关的部分，令 $K = C \oplus M$，并定义一个新数组 $B$：

$$B[K] = \vert{}n - 2 \times \text{popcount}(K)\vert{}$$

既然 $K = C \oplus M$，那么把 $B[K]$ 代入刚才的式子中，原式就变成了：

$$\sum_{M=0}^{2^n-1} A[M] \times B[C \oplus M]$$

这就是一个标准的 XOR 卷积的形式，直接用 FWT 就能在 $O(n \times 2^n)$ 的时间内计算出所有的 $H[C] = \sum_{M \oplus K = C} A[M] \cdot B[K]$。时间复杂度瓶颈在 FWT。

题解保证本人的贡献不低于 AI，但是没有 AI 本人也不大可能知道这个做法。
