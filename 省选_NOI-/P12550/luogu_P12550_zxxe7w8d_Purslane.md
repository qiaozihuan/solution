# Solution

有一个很重要的性质，一种字符只会和另一种字符交换。

证明是显然的。比如 $\texttt A$ 和 $\texttt B$ 交换了，那么它会跑到 $\texttt B$ 的后面去，而且换不到前面来了；它如果想和 $\texttt C$ 交换，那么就得跑到 $\texttt C$ 的后面去，而这需要一个 $\texttt C$ 交换到它的前面。那么这个 $\texttt C$ 一定会跨过某个 $\texttt B$，这是不可能的。

------

那么可以将字符分成若干个连续段，每个连续段只包含 $2$ 种字符，在内部排序。

比如是 $\texttt {AB}$ 连续段。设第 $i$ 个 $\texttt B$ 前面有 $cnt_i$ 个 $\texttt A$，求前缀和是 $pre$。那么选 $[l,r]$ 的代价是 $pre_r - pre_{l-1} - cnt_{A,l-1} \times (cnt_{B,r} - cnt_{B,l-1})$。

这个咋斜率优化都是对的，复杂度线性。

没写代码。
