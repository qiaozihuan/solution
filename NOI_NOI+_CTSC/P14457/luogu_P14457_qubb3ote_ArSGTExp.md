首先考察 bitwise AND 的性质。发现一位一旦变为 $0$ 那么永远无法变成 $1$ 了。

考虑瞪一些必要条件：

- $\forall i, a_i \operatorname{and} b_i = b_i$。这是显然的。
- $\exist p \forall i, p_i \operatorname{and} b_i = b_i$。这也是显然的。

然后你发现你没有性质了。于是考察这两个条件限制下的结构是否满足充分性。

你考虑能否反向构造。我们考虑找出满足第二个条件的 $p$，用它生成 $b$ 数组。我们考虑一个一个生成，对于 $a_i$，找 $p_j = b_i$，交换 $p_i, p_j$，用这个排列操作 $a$。由于 $p_i \operatorname{and} b_i = b_i$ 所以 $p_i \operatorname{and} p_j = p_j$，所以 $p_i \operatorname{and} a_j$ 得到的结果严格包含 $p_j \operatorname{and} a_j$，不会丢失原来 $b$ 有的位。对每个 $i$ 如此操作，即可得到 $b$。

那么问题只在找 $p$。因为直接对着构造比较难做，所以考虑 flow，每个数 $t$ 可以在 $t \operatorname{and} b_i = b_i$ 的位置，$t$ 直接连所有严格包含的点，源点连 $0 \sim n - 1$，$b_1 \sim b_n$ 连汇点（以上边容量均为 $1$），建图跑流判断是否满流即可。qoj 跑得飞快可过，但是 lg 显然比 qoj 慢，需要优化建图。

我们源汇连边不变，改成 $t$ 向所有 $t$ 二进制中反转一位 $1$ 的数连 $+\infty$ 边，显然和上方等价，这样边数严格 1log，应该可过。

没在 lg 上交。
