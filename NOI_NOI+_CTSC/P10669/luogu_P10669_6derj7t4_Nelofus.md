我们一定只会将树边边权减小，非树边边权增加。

假设第 $i$ 条边的改变量是 $x_i$，注意这是一个非负实数。

考虑什么时候钦定的那棵树才是 MST，那对于任何一条非树边 $(u,v)$，树上的 $(u,v)$ 这条路径一定所有都**不大于**边 $(u,v)$ 的权值。

设树边集合为 $T$，非树边集合为 $E$。并把边 $e$ 在边 $(u,v)$ 对应的树上路径上称为 $(u,v)\text{ cover }e$。

也就是说，我们有

$$
\forall i\in T, j\in E,\text{s.t. }j\text{ cover }i, w_i-x_i\le w_j+x_j
$$

然后要最小化

$$
\sum_{i\in T}b_i\cdot x_i+\sum_{j\in E}a_j\cdot x_j
$$

这里已经可以直接跑单纯形了，但是能不能更猛一点啊？

考虑对偶，先把这个约束写明白一点

$$
\forall i\in T, j\in E,\text{s.t. }j\text{ cover }i, x_i+x_j\ge w_i-w_j
$$

对偶完我们要最大化

$$
\sum_{k=1}^{m}y_k(w_i - w_j)
$$

接下来考虑限制，对于一条边 $i\in T$，记所有包含 $i$ 的限制编号集合为 $S$，那就有

$$
\sum_{k\in S}y_k\le b_i
$$

对于 $i\in E$ 同理，有

$$
\sum_{k\in S}y_k\le a_i
$$

这个形式就是[二分图最大权多重匹配](https://www.luogu.com/article/7jvdcurk)（见这里的二分图最大权匹配）。
    
具体的建图是，树边作左部点，非树边作右部点，树边容量限制为 $b_i$，非树边容量限制为 $a_i$，树边 $i$ 向覆盖它的非树边 $j$ 连容量为 $+\infty$，费用为 $-(w_i-w_j)$ 的边，求最小费用流。

[Code](https://pastebin.com/cCXrsL22)
