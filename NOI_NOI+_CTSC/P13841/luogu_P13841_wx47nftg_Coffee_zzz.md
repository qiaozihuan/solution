显然，如果一个串中不存在 $\texttt{hi}$，则对于每次询问，可以直接记录前缀中 $\texttt{he}$ 的个数，通过二分答案找到第 $x_i$ 个字符是由哪个字符得到的。

如果一个串中存在 $\texttt{hi}$，那么比较头疼的是形如 $\texttt{hihihi...his}$ 和 $\texttt{hihihi...hihe}$ 的结构。只有在右侧的 $\texttt{his}$ 变成 $\texttt{her}$ 再变成 $\texttt{sher}$ 后，左侧的 $\texttt{hi}$ 才能拿到 $\texttt{s}$ 并开始变化。

于是考虑把所有询问按照 $k_i$ 排序，用线段树维护每个前缀增加的字符数量，每次加入新开始变化的 $\texttt{hi}$，线段树二分找到第 $x_i$ 个字符是由哪个字符得到的即可。

细节比较多，时间复杂度 $\mathcal O(T(n+q) \log n)$。
