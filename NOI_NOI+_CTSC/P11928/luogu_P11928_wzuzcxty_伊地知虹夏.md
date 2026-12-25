### Description

给你一个长度为 $n$ 的由前 $m$ 个字符构成的串，问有多少不同子序列出现了至少两次（即出现的位置不同），由于答案很大，输出答案对 $998244353$ 取模的结果。

比如对于字符串 `ababa`，一共有 $6$ 个出现了至少两次的子序列：`a, b, ab, ba, aa, aba`。其中 `aba` 出现在 $\{1,2,3\} \{1,2,5\} \{1,4,5\} \{3,4,5\}$。

同时，你还需要支持 $q$ 次修改，每次修改把其中的第 $q$ 位改为字符 $x$。这里下标从 1 开始。注意所有的修改是累积的。

### Analyze

首先容斥，把出现次数 $\geq 2$ 变为 本质不同子序列数量 $-$ 出现次数为 $1$ 的子序列数量。

**1. 本质不同子序列**

考虑 $O(nm)$ dp，设 $f_{i,c}$ 表示 $[1, i]$ 中以 $c$ 结尾的本质不同子序列数量，转移为 $f_{i, s_i} \to \sum {f_{i,c}}$。

写成矩阵乘法形式：
$$ \begin{bmatrix} f_1 & f_2 & \cdots & f_m \end{bmatrix} \times A_{s_i}$$

其中 ${A_c}(i, j) = \begin{cases} 1 & j = i \operatorname{or} j = c \\ 0 & \rm otherwise \end{cases}$。

用线段树维护矩阵乘法转移即可，单次修改时间复杂度 $\mathcal O(m^3\log n)$。

**2. 出现次数为 $1$ 的子序列个数**

考虑线段树维护 $f_{a,b}$ 表示 $a$ 开头 $b$ 结尾的子序列个数。

注意到 $b$ 的位置一定是区间中最后一个 $b$，$c$ 的位置一定是区第一个 $c$。

记录 ${\rm pre}[i]$，${\rm suf}[i]$ 表示在区间中第一个和最后一个 $i$ 的位置。

考虑合并信息，$L_{a,b}$ 能和 $R_{c,d}$ 合并的条件是 $b$ 和 $c$ 之间没有其他的 $b,c$，即 ${\rm pre}_r[b] \geq {\rm pre}_r[c]$ 且 ${\rm suf}_l[c] \leq {\rm suf}_l[b]$。

这样合并的复杂度是 $\mathcal O(m^4)$ 的，考虑优化。

注意到可行性只和 $b,c$ 有关，设 $V_{b,c} = [{\rm pre}_r[b] \geq {\rm pre}_r[c]][{\rm suf}_l[c] \leq {\rm suf}_l[b]]$，那么 $f_{a,d} = \sum\limits_{b,c} L_{a,b} \times V_{b,c} \times R_{c,d}$。

这个可以拆成两个矩阵乘法 $F = L \times V \times R$，合并复杂度变为 $\mathcal O(m^3)$，单次查询时间复杂度 $\mathcal{O}(m^3\log n)$。

总时间复杂度 $\mathcal{O}(m^3(n+q)\log n)$。
本题中 $m = 6$。
