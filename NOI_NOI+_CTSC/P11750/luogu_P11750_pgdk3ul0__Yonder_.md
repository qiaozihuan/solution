![](https://cdn.luogu.com.cn/upload/image_hosting/cnxmt8au.png)

考虑根号分治。

令 $cnt_x=\sum^n_{i=1}[a_i=x]$。

$cnt_x\ge\sqrt n$ 的，建线段树跑询问即可。

$cnt_x<\sqrt n$ 的，我们假设在处理一个询问时遍历到了某个位置为 $p$ 的 $k$。那么我们需要快速求出编号在 $[L,R]$ 且 $l_i\le p$ 的最大的 $r_i$。

看到 $l_i\le p$ 果断扫描线，支持修改，查询 $O(1)$，考虑分块加 ST 表。那么接下来的问题是处理 $L,R$ 同块的，给这些区间按 $l_i,r_i$ 各排序，指针即可。诶有人可能就会问了：排序不是 $O(n\log n)$ 的吗？这个你只需要给每个块提前排序，询问时把这些点挑出来即可。

时间复杂度 $O(n\sqrt n)$。
