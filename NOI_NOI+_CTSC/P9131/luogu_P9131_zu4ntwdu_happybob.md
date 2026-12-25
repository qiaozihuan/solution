对于每个问题，我们记 $S_i$ 为，认为其困难的人的集合。显然一个问题排列 $a_1,a_2,\cdots,a_k$ 合法当且仅当 $S_{a_1} \subseteq S_{a_2} \subseteq \cdots \subseteq S_{a_k}$。

据此可以设计 DP，$f_{S} = \sum \limits_{T \subsetneq S} f_T \times \sum \limits_{j=1}^{c_S} \dbinom{c_S}{j} \times j!$。直接做是 $O(3^m)$ 的，枚举 popcount 做高维前缀和即可做到 $O(m^22^m)$，足以通过。

此外，存在 $O(m2^m)$ 的做法。考虑 FWT 的分治过程，每次递归 $[l,mid]$ 和 $(mid,r]$ 之后，计算 $[l,mid]$ 的高维前缀和对 $(mid,r]$ 的 $f$ 的贡献，同时更新高维前缀和即可。
