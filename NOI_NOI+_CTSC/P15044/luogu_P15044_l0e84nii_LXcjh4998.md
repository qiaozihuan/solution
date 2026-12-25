容易用线性基求第 $k$ 小 $\operatorname{xor}$。

拍到序列上，发现是单点修改区间查询。

线段树维护区间线性基即可。

时间复杂度 $O(q\log n\log^2 V)$，空间复杂度 $O(n\log V)$。
