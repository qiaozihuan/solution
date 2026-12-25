官方题解依托答辩。

首先发现染一个格子是得到 $w\times w,w=2^1+1$ 的十字架。如果我们对这个十字架中五个点分别染一次 $3\times 3$ 十字架，那么是这样的：

![](https://pic.imgdb.cn/item/65a64ea1871b83018a865a85.jpg)

类似的，对这个 $3\times3$ 的十字架中每个点都染一个 $3\times3$ 的：

![](https://pic.imgdb.cn/item/65a64ea0871b83018a8659a6.jpg)

发现对于 $m=2^n,m\times m$ 的目标矩阵，只要对于每个为 $1$ 的点染上一个 $w=2^{n}+1$ 的十字架即可。然后我们递归地将其变成染 $2^{n-1}+1$ 的，一直递归，这样是过不了的。

![](https://pic.imgdb.cn/item/65a64ea1871b83018a865a40.jpg)

考虑到可能一个点被重复染，这是没有必要的，于是从大到小枚举 $w$ 往下传就可以减少不必要的染色，复杂度 $\mathcal{O}(n\times 2^{2n})$。

这么说很抽象，不如看看 [Submission.](https://qoj.ac/submission/306321)
