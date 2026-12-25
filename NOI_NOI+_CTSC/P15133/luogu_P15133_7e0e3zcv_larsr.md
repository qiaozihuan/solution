考虑对于相同的值的点，靠前的更小。设 $lx_i$ 为最大的 $j<i$，满足 $a_j\le a_i$。设 $rx_i$ 为最小的 $j>i$ 满足 $a_j < a_i$。

考虑每个点的贡献，找到 $[l,l+k-1]$ 的最小值位置为 $sl$，$[r-k+1, r]$ 最小值位置为 $sr$。$sl,sr$ 的贡献单独计算即可，对于 $(sl,sr)$ 的点分类讨论：
- 若 $i - lx_i<k,rx_i - i < k$ 且 $k\le rx_i - lx_i - 1$，贡献为 $rx_i-lx_i-k$。
- 若 $i-lx_i<k,rx_i - i \ge k$，贡献为 $i - lx_i$。
- 若 $i-lx_i\ge k,rx_i - i < k$，同理。
- 若 $i-lx_i\ge k,rx_i - i \ge k$，贡献为 $k$。

可以发现是一个和 $k$ 相关的一次分段函数，离线枚举 $k$，用树状树组维护函数，复杂度 $O(n\log n)$。
