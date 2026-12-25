我请大家吃智能移动网关。

[P16913 [JLCPC 2026] Map1e](https://www.luogu.com.cn/problem/P16913)

### Solution

求最大 $k$ 使得 $N \mid 111...1$ 其中 $111...1$ 有 $k$ 位。

首先，这样的表示不够简洁，转化为 $\frac{10^k - 1}{9} \mid N$，等价于 $10^k - 1\mid 9N$，记 $M = 9N$，等价于 $M \equiv 0 \pmod {10^k - 1}$。

$10 ^ k - 1$ 是一个形如 $999...9$ 的数。那么可以发现 $10^k \equiv 1 \pmod {10^k - 1}$，则有 $10^{2k} \equiv 10^k \times 10^k \equiv 1 \pmod {10 ^ k - 1}$，以此类推，有 $10^{ik} \equiv 1 \pmod {10^k - 1}$。

我们把 $M$ 在 $10^k$ 进制下展开，则 $M = \sum\limits_i a_i \times 10^{ik}$，则 $M \equiv \sum\limits_i a_i \pmod {10^k - 1}$，那么原条件等价于 $\sum\limits_i a_i \equiv 0 \pmod {10^k - 1}$ 等价于存在一个 $t$ 使得 $\sum\limits_i a_i = (10^k - 1)t$，由于 $a_i \le 10^k - 1$，所以 $t \le \frac{n}{k}$，于是可将左右两边哈希成一个可以计算的数，然后枚举 $t$ 并判断。

我们进行转化的目的是减小数据范围，使得数据可枚举。

### Gain

- 判断两个大整数是否相等，可以将其哈希后判断相等。
- 通过转化减小数据范围。
