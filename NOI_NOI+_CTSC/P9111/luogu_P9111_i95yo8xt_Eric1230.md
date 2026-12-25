## Statement（转化）

> 给一颗 $n$ 个点的无向树，有点权 $a_1, a_2, \dots, a_n$。现在希望你将这些边定向，使得最大化 $\displaystyle \sum_{i=1}^n a_i b_i$，其中 $b_i$ 表示 $i$ 能到达点的个数。$n \le 400$。

## Solution

$f_{i, j, k}$ 表示 $i$ 能到 $j$ 个 $\text{subtree}(i)$ 内的点，$k$ 个 $\text{subtree}(i)$ 外的点时，$\displaystyle \sum_{x \in \text{subtree}(i)\setminus \{i\}} a_x b_x$ 的最大值。

转移方式采用泛化物品的合并。设 $v$ 是 $u$ 的儿子，我们枚举边 $(u, v)$ 的方向：

- 若 $u \to v$，则 $f_{v, i, 0} + i \cdot a_v + f_{u, j, k} \overset{\max}{\to} f_{u, i + j, k}$。

- 若 $v \to u$，则 $f_{v, i, j} + (i + j) \cdot a_v + f_{u, j - k, k} \overset{\max}{\to} f_{u, j - k, k}$。

最终答案为 $\displaystyle \max_{i=1}^n f_{1, i, 0} + i \cdot a_1$。总时间复杂度 $O(n ^ 3)$。
