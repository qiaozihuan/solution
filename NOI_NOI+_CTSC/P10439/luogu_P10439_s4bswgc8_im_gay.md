只适合想，不适合写。

> **题意.** 给定你一排 $n$ 个点，相邻两个点有若干航班，形如从 $i$ 到 $i+1$，占用 $l\sim r$ 时间。
>
> 多次询问，每次你需要选取一个时间段 $[p,q]$，使得能够在时间段内从城市 $L$ 到 $R$。求时间段最小长度。

首先对于一个点，其上有两个航班 $l_1 \sim r_1$ 和 $l_2 \sim r_2$，如果 $[l_1,r_1] \subseteq [l_2,r_2]$ 显然前者更优，所以发现**同一点有用起飞时间 $l,r$ 均严格递增。**

我们考虑如果在 $t$ 时刻到达某点，一定乘 $l \ge t$ 的最小 $l$ 飞走，这样，每个航班对应唯一的后继航班，连边后是树形结构。我们可以对这个结构树上倍增。这样，单次询问：

+ 枚举起点航班；
+ 树上倍增求对应代价。

这样做是 $\mathcal O(mq \log n)$ 的，考虑优化“枚举”部分。

我们把询问离线下来挂在起点 $L$ 上，称该点的权值为 $v_L=q_L \times m_L$，即该点的询问量与航班数乘积。

设阈值 $B$，当 $v_L \le B$ 我们直接树上倍增，当 $v_L>B$ 时，我们直接 $\mathcal O(m)$ 暴力。

分析一下复杂度，对于倍增部分，有

$$\sum_L m_Lq_L \le \sqrt B \sum_L \sqrt{m_Lq_L} \le \sqrt B \cdot \sqrt{\sum_L m_L \sum_L q_L}$$

得到上界 $\mathcal O(\sqrt{Bmq} \log n)$，最后一步为柯西不等式。

对于 $\mathcal O(m)$ 暴力部分，分析可能的起点个数，记作 $k$。有

$$k \sqrt B < \sum_L \sqrt{m_Lq_L} \le \sqrt{mq}$$

也就是说，$k < \sqrt{\dfrac{mq}{B}}$。综上，**总时间复杂度**

$$\mathcal O\left(\sqrt{Bmq} \log n+m\sqrt{\dfrac{mq}{B}}\right)$$

取 $B=\dfrac{m}{\log n}$ 可得复杂度 $\mathcal O(m\sqrt{q \log n})$。但是这个复杂度很松，所以跑到了你谷次优解，吊打一众单根号！
