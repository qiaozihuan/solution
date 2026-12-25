这题真的只有紫吗？？？

这题所求的是与 逆序对恰好为某个数的所有排列 有关的东西。首先要会算这样的排列数量，详见 [P1521](https://www.luogu.com.cn/problem/P1521)。

考虑对一个排列 $p$ 进行冒泡排序：若 $p_i>p_{i+1}$，则交换 $p_i$ 与 $p_{i+1}$。那么一次交换会让这个排列的权值增加 $p_i-p_{i+1}$。

一个排好序的排列权值为 $\sum i^2$。由于冒泡排序会把所有逆序对都交换恰好一次，那么排列 $p$ 的权值实际上是

$$
\sum_{i}i^2-\sum_{i<j}[p_i>p_j](p_i-p_j)
$$

将式子拆开，那么要算 $\sum_{i<j} [p_i>p_j]p_i$。$-p_j$ 的部分同理。

设 $f(i,j)$ 为长度为 $i$ 的排列，恰好有 $j$ 个逆序对的排列数量。$g(i,j)$ 表示长度为 $i$ 的排列，$\sum_{i<j}[p_i>p_j]p_i$ 之和。

枚举 $i+1$ 放在第 $v$ 位（$1\leq v\leq i+1$），那么它前面有 $(v-1)$ 个小于它的数，产生的逆序对数量为 $(v-1)$，设 $t=j+(v-1)$，容易转移：
$$
f(i+1,t)\leftarrow f(i+1,t)+f(i,j)
$$
$$
g(i+1,t)\leftarrow g(i+1,t)+g(i,j)
$$
$$
g(i+1,t)\leftarrow g(i+1,t)+f(i,j)\times i\times(v-1)
$$

直接做是 $O(n^2k)$ 的，用前缀和优化可做到 $O(nk)$。[code](https://www.luogu.com.cn/paste/7gb9l6fq)
