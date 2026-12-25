Lemma：

对于区间 $[l,r]$：

令 $S := \bigcup \limits_{i=l}^r [A_i,B_i)$ 以及 $T:=\bigcup \limits_{i=l}^r \{B_i\}$。

其为绝妙区间等价于 $S \subseteq T$。

Proof：

易证。

$\square$

按照 $r$ 扫描线，对于每个 $i$ 记 $d_i$ 为最大的 $x \in [1,r]$ 使得 $B_x = i$，$c_i$ 为最大的 $x \in [1,r]$ 使得 $i \in [A_x,B_x)$，在 $r$ 处询问 $l$ 等价于判断是否存在 $i$ 使得 $c_i \geq l$ 且 $d_i < l$，$r \gets r + 1$ 等价于对 $c$ 做区间覆盖和对 $d$ 单点修改。

对 $d$ 维护单点修改区间最小值，对 $c$ 的区间覆盖做颜色段均摊，另外维护一个 $f_i$ 表示 $c_x \geq i$ 中 $d_x$ 的最小值。但是由于按 $r$ 正向扫描线对 $d$ 的修改是变大，所以需要线段树每个点维护一个 `set`。复杂度 $O((n+q)\log n\log V)$。
