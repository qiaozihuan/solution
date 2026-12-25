# Solution

梦熊作业题里咋混进来一个普及组题 /xia

设 $dp_{u,i}$ 表示将前 $u$ 个家庭分作 $i$ 段，最小代价。

转移为：

$$dp_{u,i} = \min_{j <i } dp_{v,i-1} + p_i \times f_{j+1,i} - g_{j+1,i}$$

其中 $f_{l,r} = \sum_{i=l}^r t_i$，$g_{l,r} = \sum_{i=l}^r p_i t_i$，都可以写成前缀和的形式。

显然可以用斜率优化处理，复杂度 $O(nk)$。本题中 $k=4$。

不放代码。
