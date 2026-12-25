### [P14343 [JOISC 2019] 两个天线 / Two Antennas](https://www.luogu.com.cn/problem/P14343)

**标签：扫描线，吉司机线段树**

### Solution

这个扫描线跟 [P14380](https://www.luogu.com.cn/problem/P14380) 套路差不多，都是把询问离线下来挂在 $R$ 上，然后依据每个 $L$ 的合法状态最多变化一次去维护。

现在考虑这个扫描线的线段树怎么做，先把绝对值拆开来做两遍，然后发现我们本质上是在做这样一个东西：

- 对 $[l,r]$ 内的 $a_i$ 对 $v$ 进行 $\text{chkmax}$。

- 求 $[l,r]$ 内的 $\max\{a_i-b_i\}$。

前者直接把 Beats 搬上去就行，对于后者我们考虑维护 $v_{p}$ 表示线段树 $p$ 节点的 $[l,r]$ 区间内 $a_i$ 最小值位置上对应的 $b_i$ 的 $\min$。

每次 $\text{chkmax}$ 将最小值推平的时候，利用 $v_p$ 去尝试更新 $\max\{a_i-b_i\}$ 即可。

代码留坑~~因为我不会 Beats~~。
