# 题意简述
给定一个连通无向图，从城市 $i$ 出发，每经过一条边。到达一个城市后，在其余邻边中等概率随机选择一条离开。求从城市 $i$ 出发，首次回到 $i$ 的期望步数是多少。
# 前置知识
[图上随机游走](https://oiwiki.null47.tk/graph/graph-random-walk/)

[马尔可夫链](https://baike.baidu.com/item/%E9%A9%AC%E5%B0%94%E5%8F%AF%E5%A4%AB%E9%93%BE/6171383)
# 题目分析

膜拜 [a_small_OIer 大神](https://www.luogu.com.cn/user/1523280) 第一个想出这种 $O(n+m)$ 的解法。

因为马尔可夫链一般用来解决按固定概率、一步一步随机变化，且下一步只和现在的状态有关的题目，正巧题目要求到达一个城市后，会在其余邻边中等概率随机选择一条离开。所以我们考虑使用马尔可夫链求解。

因为原始游走过程依赖于过去的历史状态的。所以我们将每条无向边拆分为两条有向边来构造马尔可夫链。

对所有有向边 $x \to y$，我们设平稳概率 $\pi(x \to y) = C$。

代入平衡方程：
$$
\begin{aligned}
\pi(u \to v) 
&=\sum_{x \in N(u) \setminus \{v\}} \pi(x \to u) \times \frac{1}{d_u - 1} \\
&= \sum_{x \in N(u) \setminus \{v\}} C \times \frac{1}{d_u - 1} \\
&= C \times \frac{d_u - 1}{d_u - 1} \\
&= C
\end{aligned}
$$
成立，所以是一个平稳分布。

所有有向边共 $2m$ 条，总概率和为 $1$，所以 $C = \frac{1}{2m}$。

根据上面的推导我们可得对于集合 $A_i = \{ u \to i \mid u \in N(i) \}$
$$
\pi(A_i) = \sum_{u \in N(i)} \pi(u \to i) = d_i \times \frac{1}{2m} = \frac{d_i}{2m}
$$
根据平均返回时间定理从集合 $A_i$ 出发，首次回到状态 $A_i$ 的期望时间 $ = \frac{1}{\pi(A_i)}$，所以 $t_i=\frac{2m}{d_i}$。
## 代码实现
挑战最短解。
```cpp
#include <stdio.h>
unsigned char n , m , d[ 22 ] ; int main( ){scanf ( "%hhu%hhu" , &n , &m) ; for ( unsigned char i = 1 , u , v ; i <= m ; ++ i ) scanf ( "%hhu%hhu" , & u , & v) , ++ d[ u ] , ++ d[ v ] ; double a = 2.0 * m ; for ( unsigned char i = 1 ; i <= n; ++ i ) { printf ( "%.12lf\n" , a / d[ i ] ) ; } }
```
~轻轻松松排到最优解第一页。~
