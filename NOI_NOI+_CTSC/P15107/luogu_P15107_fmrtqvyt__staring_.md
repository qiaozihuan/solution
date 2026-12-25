[浅谈 Wavelet Matrix](https://www.luogu.com.cn/article/w6s63rpj)

欸，来蹭一下热度，交一下之前的专栏。

直接写 $O(\log{V})$ 的可能过不去，需要离散化一下。去掉 `std::vector` 和 `std::stable_partition` 也能减小常数。
