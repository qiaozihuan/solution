- 题意：给定长度为 $n$ 的序列 $A,B$，定义其权值为 $\prod\limits_{i=1}^n\min(A_i,B_{p_i})$，求所有排列的权值和。

- 数据范围：$n \le 5 \times 10^3$。

- 题解

  $\circ$ 考虑按权值顺序解决问题：设 $f_{i,j,k}$ 表示前 $i$ 小的权值，剩余 $j$ 个 $A$ 和 $k$ 个 $B$ 未匹配的权值和。
  
  $\circ$ 转移时考虑 $i$ 是否产生贡献：
  
  $\circ$ 若 $i$ 的种类为 $A$：$f_{i,j,k}=f_{i-1,j-1,k} \times w_i+f_{i-1,j,k+1} \times (k+1)$。
  
  $\circ$ 若 $i$ 的种类为 $B$：$f_{i,j,k}=f_{i-1,j,k-1} \times w_i+f_{i-1,j+1,k} \times (j+1)$。
  
  $\circ$ 注意到由 $i,j$ 可以计算出 $k$，所以 DP 只需要记录前两维。
  
  $\circ$ 时间复杂度 $\mathcal{O}(n^2)$，空间复杂度 $\mathcal{O}(n^2)$ 或 $\mathcal{O}(n)$。
