考虑分治，对于当前区间 $[L,R]$，计算 $l\in [L,mid],r\in [mid+1,R]$ 的情况。

这个需要考虑是否选 $mid$ 和 $mid+1$。显然 $mid,mid+1$ 中有且只有一个入选。我们只需要合并左后缀以及右前缀。

考虑令 $rg_i$ 表示选了 $mid+1$，当前位置为 $i$。$rf_i$ 是不选 $mid+1$。$lf_i$ 是选了 $mid$，$lg_i$ 是不选 $mid$ 的。那么一个区间的答案就是 $\max(lf_i+rf_j,lg_i+rg_j)$。但是有 $\max$ 不好处理。

通用的套路是把相同下标的东西整理到一边。考虑决策点 $lf_i+rf_j<lg_i+rg_j$，则有 $lf_i-lg_i<rg_j-rf_j$。原来的柿子是 $\sum_{i,j} \max(lf_i-lg_i,rg_j-rf_j)+lg_i+rf_j$。其中 $i\in [L,mid],j\in [mid+1,R]$。

钦定 $rg_j-rf_j$ 作为最大值。二分出管辖的 $i$ 的位置，用个前缀和就好了。

时间复杂度 $O(n\log^2n)$。
