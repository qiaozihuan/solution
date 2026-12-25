# P4784 [BalticOI 2016 Day2] 城市
题目链接：<https://www.luogu.com.cn/problem/P4784>

## 题意：
给定一个 $n$ 个点，$m$ 条边的带权无向图，求联通 $x_1,x_2,\cdots,x_k$ 的原图的子图的最小总边权和。（$1\le k\le 5,1\le n\le 10^5,1\le m\le 2\times 10^5$）

## 思路：
最小斯坦纳树模板题。

容易发现子图一定是一颗树，否则可以删掉环上的一条边，使图仍然联通但是边权减少。考虑 $f_{i,S}$ 表示以 $i$ 为根的树包含点集 $S$（$S$ 只包含 $x_1,x_2,\cdots,x_k$）

考虑转移方程：对于不变的根 $i$ 和两个集合 $S,T$，那么有 $f_{i,S\cup T}=\min(f_{i,S\cup T},f_{i,S}+f_{i,T})$。我们发现若 $S\cap T\neq\varnothing$，那么 $f_{i,S}+f_{i,T}$ 一定不是最优的，所以我们可以枚举 $S\cup T$ 和 $S$（注意 $S$ 为 $S\cup T$ 的子集），就可以算出 $T$ 了。

在考虑不变的 $S$ 如何转移 $f_{i,S}$，先找到与 $i$ 相邻的点 $j$，很明显有 $f_{i,S}=\min(f_{i,S},f_{j,S}+w(i,j))$（$w(i,j)$ 表示连接 $i$ 和 $j$ 的边的边权），虽然这个式子不满足拓补序，但是观察到它和最短路的转移很像，可以用最短路转移。

然后在考虑这两个转移的拓补序，前者需要对于每一个 $S$ 需要知道 $S$ 的子集的信息，所以先枚举集合与子集，然后用第一种转移，然后再枚举集合的同时用第二种转移即可。

答案显然是：
$$\min_{1\le i\le n} f_{i,\{x_1,x_2,\cdots,x_k\}}$$

---

时间复杂度：$O(3^k\cdot n+2^k\cdot m\cdot\log m)$

枚举集合与子集的复杂度使 $3^k$，这里简述一下，时间复杂度应为:
$$\sum_{S\subseteq\{1,2,\cdots,k\}} 2^{|S|}=\sum_{i=0}^k {k\choose i}\cdot 2^i=\sum_{i=0}^k {k\choose i}\cdot 1^{k-i} \cdot 2^i=(2+1)^k=3^k$$

## 代码：
<https://www.luogu.com.cn/record/171263559>
