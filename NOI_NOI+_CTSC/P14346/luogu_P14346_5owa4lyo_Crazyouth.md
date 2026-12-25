这题 $q$ 最多能到 $n$，和让你求出所有 $E$ 的答案没啥区别。

先考虑 $E=1$，不难先通过 dfs 求出 $1$ 号作为度假城市的最多可以省的钱数 $f_1$。对这种选择关键点的题目可以直接考虑换根 dp，转移如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/x3fdr9fo.png)

发现变化的只有一条边也就是 $u$ 连 $v$ 这条，故 $f_v\leftarrow f_u-w_{v\rightarrow u}+w_{u\rightarrow v}$，其中 $v$ 是 $u$ 的其中一个儿子。

这样 $E=1$ 的答案就求完了。我们开始着手 $E=2$，考虑选的两个点 $u,v$，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/r6f06e4q.png)

令 $dist_{u,v}$ 表示路径上那些边两个方向的权值之和的和，于是 $ans_{u,v}=\frac{f_u+f_v-dist_{u,v}}2+dist_{u,v}=\frac{f_u+f_v+dist_{u,v}}2$，还是考虑做类似上面的换根操作，固定 $u$ 时找到 $f_v+dist_{u,v}$ 最大的，$u$ 变化的时候位于其子树内的 $v$ 点 $dist$ 会减一，其余的加一，上点数据结构维护一下就完了。

最后是 $E>2$，发现再选择之前 $u,v$ 路径上的点没有意义了，剩下的点里面必然每次选一个叶子（指度数为 $1$ 的点）最优，于是找到最长的端点就行，这个是经典贪心。具体做法是把 $u,v$ 那条链视作一个点，以它为根长剖然后每次贪心选择就行。
