给个新做法，@lzyqwq 那个做法还是太需要脑子了。

题目大意略。我们表示一下可以从 $u$ 走到 $v$ 的条件，发现其实就是要求 $\displaystyle\bigcap_{i \in \text{path}(u, v)} ([T+\text{dist}(u,i) < t_i] \cup [a_i=b]) = 1$。

拆开 $\text{dist}(u,i)$，以 $1$ 为根，拆成 $dis_u + dis_i-2dis_{Lca}$。先考虑第一个式子。

大力分类讨论：

+ $u$ 为 $v$ 的祖先：那么 $i$ 必定是 $u$ 的后代，$\text{dist}(u,i)=dis_i - dis_u$，条件就转化为 $T+dis_i-dis_u<t_i$，变形得到 $T-dis_u<t_i-dis_i$。
+ $v$ 为 $u$ 的祖先，那么 $i$ 必定是 $u$ 的祖先，$\text{dist}=dis_u-dis_i$，条件为 $T+dis_u-dis_i<t_i$，变形得到 $T+dis_u<dis_i+t_i$。
+ $u,v$ 的 $lca$ 为 $L(u,v \ne L)$，那么进一步分类讨论，$(u,L)$ 段同第二种相同，剩下的 $(L,v)$，条件是 $T+dis_u + dis_i - 2dis_L < t_i$，转化得到 $T+dis_u-2dis_L < t_i-dis_i$。

考虑维护，会发现所有情况无乎是要求 $t_i - dis_i / t_i + dis_i$ 的最小值大于一个定值，于是开两棵线段树分开维护最小值。

再回头看一下第二个式子 $[a_i=b]$，这个简单，离线把 $a_i$ 相同的统一处理，处理的时候把 $t_i - dis_i / t_i + dis_i$ 设成 $\infty$ 即可。

最后再考虑输出第一个不能通过的城市，这个主要是实现问题，比较恶心。我的实现比较丑，先拆出来树剖的区间，再把线段树上的区间拆成若干个小区间，再二分找第一个小于等于常数的位置。

时间 $O(n \log^2 n)$，空间线性，跑得嘎嘎快在实现很丑且没有任何卡常下抢到最优解。题目本身简单但是这个傻逼实现我是再也不想写了。

https://www.luogu.com.cn/record/221186581。
