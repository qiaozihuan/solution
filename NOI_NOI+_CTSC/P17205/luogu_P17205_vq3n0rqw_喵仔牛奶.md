10min 通过究竟是如何做到的？？

将小 B 的问题线性规划对偶，问题变为：
- 选择 $s_i\in\{-1,0,1\}$，要求满足 $\forall [l,r]\subseteq[1,n]$，$\lvert\sum_{i=l}^rs_i\rvert\le k$。
- 最大化 $\sum a_is_i$。

考虑先确定 $s$ 再确定 $a$，那么显然 $s_i=-1$ 则 $a_i=l_i$，$s_i=1$ 则 $a_i=r_i$。

注意到 $\sum_{i=l}^rs_i<-k$ 不优，可以将下界丢掉，变为 $\sum_{i=l}^rs_i\le k$。然后直接 DP，复杂度 $\mathcal O(nk)$。
