双倍经验 [CF2215D](https://www.luogu.com.cn/problem/CF2215D)。

这题凭啥紫，直接秒了。

首先可以写出 $O(n^22^n)$ 的 DP。$f_{i,j,p}(i>j)$ 表示当前操作方在 $i$，对手在 $j$，且 $j+1\sim i-1$ 中状态 $p$ 二进制中 $1$ 位置当前操作方已经访问，我的得分减对方得分最大值。同理定义 $g_{i,j,p}(i<j)$，$p$ 记录 $i+1\sim j-1$ 对方访问情况。

转移方程：

$$f_{i,j,p}\leftarrow\max_{d=1}^4\{g_{j,i+d,p+2^{i-j-1}}\}\\g_{i,j,p}\leftarrow\max_{d=1}^4\begin{cases}g_{j,i+d,0}&,i+d>j\\f_{j,i+d,\lfloor\frac p{2^d}\rfloor}&,i+d<j\end{cases}$$

接着注意到两人距离太大时，前面的可以直接把它前面所有格子全吃完。特别地，$i-j\ge6$ 时可以这样做。于是状态 $p$ 只需要记录 $2^6$ 个，把 $j$ 那维改成记录 $i-j$，范围降至 $6$。

实现上用记忆化搜索是比较简单的写法。

实际上还有一些细节，比如 $g$ 数组，先手在后面，$j-i$ 范围会扩大到 $9$ 并 MLE。用记忆化搜索会很好处理，此时 $i+d<j$ 始终成立，直接不记录值，统一调用 $f$ 即可。

这样的话，时间复杂度 $O(2^6\times6\times4^2\times n)$，空间复杂度 $O(2^6\times6\times n)$。

细节可以看[代码](https://codeforces.com/contest/2215/submission/393705785)。
