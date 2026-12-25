介绍一个线性做法，已经被反复发现过多次（[hqztrue](https://zhuanlan.zhihu.com/p/99225931/)，[kczno1](https://kczno1.blog.uoj.ac/blog/2967) 等）。

首先容易写出下面的 DP：
$$
f_i=\min_{l_i\le j<i}\left(f_{j-1}+\max_{j\le k\le i}H_k\right),
$$
其中
$$
l_i=\min\left\{l:\sum_{l\le k\le i}W_k\le L\right\}
$$
可以双指针 $O(n)$ 求出。

使用单调栈维护 $\hat H_j=\max_{j\le k\le i}H_k$，每个栈中元素都代表一个 $\hat H$ 的等值段。由于 $f$ 不降，每个等值段上 $f_{j-1}+\hat H_j$ 也是不降的。于是，对于 $l_i$ 右侧的等值段，只有每个等值段最左边的位置有贡献；对于 $l_i$ 所在的等值段，只有 $l_i$ 有贡献；对于 $l_i$ 左侧的等值段，它们不在 $j$ 的考虑范围中。

由于询问的 $l_i$ 不降，可以把单调栈改为单调队列来维护所有仍可能有贡献的等值段（即不完全处于 $[1,l_i]$ 中的等值段）。设单调队列中的等值段为 $(\ast,R_1],(R_1,R_2],\ldots,(R_{m-1},R_m]$，则
$$
f_i=\min(f_{l_i-1}+\hat H_{R_1},\min_{k\ge 2}f_{R_{k-1}}+\hat H_{R_k}).
$$

使用另一个数据结构维护后者，需要支持：
- 末尾插入/删除
- 开头删除
- 查询全局最小值

使用对顶栈完成即可做到 $O(n)$。
