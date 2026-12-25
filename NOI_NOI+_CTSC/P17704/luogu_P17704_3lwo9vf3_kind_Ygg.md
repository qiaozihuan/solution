发现数据范围可以跑根号，果断根号重构。

考虑按 $\sqrt n$ 进行操作分块，没跑完一个整块直接重构 trie 树，时间复杂度总共是 $O(n\sqrt n)$ 的。

然后对于 trie 上的每个节点开个 `vector` 和 `unordered_map`，`vector` 是用来记录经过这一段前缀的字符串的位置，而 `unordered_map` 用来记录字符串是否经过这个节点，这样查询的化就是暴力在 trie 上跳点，跳到第 $k$ 个点，用一次二分在 `vector` 里面统计答案，并且暴力扫在一个块中的修改操作，在 `unordered_map` 里面 $O(1)$ 做修正，单次时间复杂度是 $O(\log n+\sqrt n)$。

总复杂度是 $O(n\log n+n\sqrt n)$。
