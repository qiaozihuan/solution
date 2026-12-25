[题目传送门](https://www.luogu.com.cn/problem/P9659)
## 思路
好题。考虑这个 SPFA 与 Dijkstra 的区别？

我们发现，如果一个点进队时权值固定住了，直到其弹出之前一定不会被更改。那么考虑利用这个性质搞一点手脚。

考虑现有四个点 $A,B,C,D$，有这么几条边：

$(A,B,\inf_1),(A,C,1),(C,B,1),(C,D,\inf_2),(B,D,1)$

其中 $\inf_1$ 和 $\inf_2$ 都是极大数，但是 $2\inf_2>\inf_1$。显然 $D$ 会被 $C \rightarrow D$ 和 $C\rightarrow B \rightarrow D$ 更新 $2$ 次，后者优于前者。题目要求 $k=10^5$，重复该过程 $16$ 次即可。原因显然。

这道题启示我们 Dijkstra 是最好的。代码短到离谱，不给了。
