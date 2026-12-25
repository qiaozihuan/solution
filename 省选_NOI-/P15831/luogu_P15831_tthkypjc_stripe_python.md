将树链 $u \leadsto v$ 挂在 $\text{lca}(u,v)$ 处。

考虑 DP。设 $f_u$ 为仅考虑 $u$ 子树内所有树链的最大权值。

若不选 $u$ 处的树链 $f_u =\sum\limits_{v \in \text{son}(u)} f_v$。若选 $u$ 处的树链 $x \leadsto y$，只要取出 $x \leadsto y$ 毛毛虫，将除 $\text{fa}_u$ 外虫足的 $f$ 值相加。

大力毛毛虫剖分维护即可。复杂度 $O(n\log^2 n)$。
