考虑倍增。$L_{i,j},R_{i,j}$ 分别表示从 $i$ 出发换成 $2^j$ 次后能到达的最左和最右的位置。那么 $[L_{i,j},R_{i,j}]$ 中的点已经都能经过，证明考虑一定存在一条路线能从 $i$ 走到 $R_{i,j}$，中途下车就行。

转移有：

$$
L_{i,j} = \min_{L_{i,j-1} \le k \le R_{i,j-1}} L_{k,i-1} \\ 
R_{i,j} = \max_{L_{i,j-1} \le k \le R_{i,j-1}} R_{k,i-1}
$$

这是个 RMQ。ST 表/线段树预处理复杂度 $\mathcal O(n \log^2 n)$。

考虑 $L_{i,0},R_{i,0}$ 怎么求。对于所有路线 $A \rightsquigarrow B$，操作的形式是对 $[A-k+1,A]$ 的 $L$ 做 chkmin，或对 $[A,A+k-1]$ 的 $R$ 做 chkmax。这是经典问题，差分后用 multiset 做扫描线即可。

查询从 $s$ 开始，每次尽量跳大步，且时刻保持当前区间不包含 $t$。同样需要 RMQ。

所以总复杂度 $\mathcal O((n+q) \log^2 n)$。
