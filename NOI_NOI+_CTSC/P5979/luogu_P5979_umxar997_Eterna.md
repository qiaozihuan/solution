令 $f_i$ 为 $[1,i]$ 中的最大分组。容易推出方程：

$$f_i=\max_{\max _{k \in [j,i]}c_k \le i-j+1 \le \min _{k\in [j,i]}d_k} f_j+1$$

方案数同理。直接模拟 $\mathcal{O}(n^2)$ 是不行的。

考虑分治优化 dp。换言之，我们考虑  $j \in [l,\mathrm{mid}]$ 对 $i \in (\mathrm{mid},r]$ 的贡献。

令 $x_k,y_k$ 为 $k$ 到分治中点的最大的 $c$ 或最小的 $d$。

即条件变为 $\max \{x_i,x_j\} \le i-j+1 \le \min\{y_i,y_j\}$。

可以将条件拆成两个：

1. $x_i \le i-j+1 \le y_i$
2. $x_j \le i-j+1 \le y_j$

移项后可以得到：

1. $i+1-y_i \le j \le i+1-x_i$
2. $x_j+j-1 \le i \le y_j +j -1$

不难发现，这两个条件一个只影响 $i$，一个只影响 $j$。

枚举 $j$，将所有影响 $i$ 的区间预处理出来。算答案时，枚举 $i$，用线段树维护序列维，加入可以影响它的 $j$，删除不能影响它的 $j$。

时间复杂度是 $\mathcal{O}(n \log^2  n)$。
