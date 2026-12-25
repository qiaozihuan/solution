# Description
$t$ 组数据，给定 $n$ 个数 $a_{1\sim n}$，执行两种操作共 $n-1$ 次：

- 选择任意 $a_i,a_j$ 合并为 $a_i+a_j$。
- 选择任意 $a_i,a_j$ 合并为 $a_i\operatorname{and}a_j$。

若第一种操作恰好用 $n-k$ 次，最大化最后得到的数。

# Limitations
$1\le t\le 10^5$

$1\le k\le n\le 10^6$

$0\le a_i< 2^{30},\sum n\le 2\times 10^6$

$1\text{s},512\text{MB}$

# Solution
考虑三个数 $x,y,z$，显然 $(x+y)\operatorname{and} z\le z\le (x\operatorname{and}y)+z$，问题变为：将 $a_{1\sim n}$ 划为恰好 $k$ 组，最大化每组的 $\operatorname{and}$ 和之和。

然后高位到低位贪心，设当前位 $1$ 有 $c$ 个：

- $c<k$：每个 $1$ 单独一组，贡献为 $c$。将为 $1$ 的数全部删去，$k$ 减去 $c$ 后考虑下一位。
- $c\ge k$：若全为 $1$ 则贡献为 $k$，否则 $0$ 要全放一组，贡献为 $k-1$。将选中的数中的 $1$ 全部减掉后考虑下一位。

直接模拟上述过程，复杂度为 $O(\sum n\log V)$。
