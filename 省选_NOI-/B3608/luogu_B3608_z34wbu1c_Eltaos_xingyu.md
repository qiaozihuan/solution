**注意：本篇题解是来测试各种算法的效率的。如果还不会 SPFA 费用流的看看其他题解，不会 dijkstra 费用流的可以看看经典日报，不会 zkw 的先看 SPFA 费用流，然后看看 dinic 算法即可，下面要稍微讲讲。**

这里就直接贴上 SPFA 费用流代码和 dijkstra 费用流代码了（请无视输入输出长什么样子和 SPFA 是否加了优化）：

[dijkstra 多路增广](https://www.luogu.com.cn/paste/i2hpx5ac)

[dijkstra 单路增广](https://www.luogu.com.cn/paste/yn18aq4q)

[SPFA 单路增广](https://www.luogu.com.cn/paste/jrxcy61y)

SPFA 多路增广的代码就不放了，除了最短路算法不同基本上和 dijkstra 多路增广的代码一样。

如有哪些地方写错了请指出，谢谢！

然后，zkw 费用流是什么？

按个人理解讲，其实和上面的多路增广算法差不多，就是在多路增广的过程中不重复增广同一个节点，一直增广到按当前的最短路到不了汇点为止。这样做会有效节省求最短路的次数。

[zkw+SPFA](https://www.luogu.com.cn/paste/vb0oyfw8)

zkw+dijkstra 的代码也不放了，知道上面的算法原理之后这个很好实现。

那么，开始比较（测试程序的 SPFA 均未加优化）！

当为稀疏图（即 P3381）时：

|   [total]     | SPFA 单路增广 | dijkstra 多路增广 | dijkstra 单路增广 | SPFA 多路增广 | zkw+SPFA | zkw+dijkstra |
| :----: | :----------: | :--------------: | :--------------: | :----------: | :------: | :----------: |
| 不开 O2 |    1.65s     |      1.75s       |      2.15s       |    1.30s     |  1.46s   |    1.81s     |
| 开了 O2 |    1.25s     |      472ms       |      459ms       |    941ms     |  1.04s   |    450ms     |

可以看出在稀疏图中，不开 O2 时，SPFA 多路增广算法最优；开了 O2 时，dijkstra 算法家族差不多一样快，并且它们是最优的。

而在稠密图中（即 B3608）时：

| [max]  | SPFA 单路增广 | dijkstra 多路增广 | dijkstra 单路增广 | SPFA 多路增广 | zkw+SPFA | zkw+dijkstra |
| :----: | :----------: | :--------------: | :--------------: | :----------: | :------: | :----------: |
| 不开 O2 |  1.53s(TLE)  |   1.70s+(TLE)    |   1.70s+(TLE)    |    1.14s     |  1.26s   |  1.58s(TLE)  |
| 开了 O2 |    1.10s     |      565ms       |      717ms       |    803ms     |  935ms   |    688ms     |

显然，不开 O2 时，SPFA 多路增广算法的效率最高；开 O2 时，dijkstra 多路增广算法最快。

可能是常数原因，zkw 算法没有想象中优秀。

所以作者建议，如果比赛时不开 O2 最好用 SPFA 多路增广算法；如果开了 O2 最好用 dijkstra 多路增广算法。

# The End.
