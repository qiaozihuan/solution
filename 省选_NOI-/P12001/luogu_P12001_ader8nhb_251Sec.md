没实现，口胡一下。

考虑树分块。在树上取 $O(\sqrt n)$ 个关键点使得关键点构成虚树且相邻关键点之间距离为 $O(\sqrt n)$ 级别。预处理所有关键点对之间质因子的 bitset，询问时只需找到对应的两个整块 bitset 或起来然后加入 $O(\sqrt n \omega(V))$ 个散点。

总复杂度 $O(n \sqrt n \omega(V)+q(\frac{V}{w\log V}+\sqrt n\omega(V)))$。
