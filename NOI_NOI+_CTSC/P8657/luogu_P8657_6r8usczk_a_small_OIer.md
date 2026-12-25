（一句闲话：某日在讲本题时，机房同学随手将题面交给 DeepSeek 后获得了 $O(n+m)$ 解法？）

[P8657 [蓝桥杯 2017 国 B] 观光铁路](https://www.luogu.com.cn/problem/P8657)

前置知识：[图上随机游走](https://oi-wiki.org/graph/graph-random-walk/)。

## 题目简述

给定一个 $n$ 个点 $m$ 条边的无向连通图，要求计算从每个城市出发，在不能沿刚刚走过的边原路返回的规则下，第一次回到出发城市的期望步数。

保证每个点的度数至少为 $2$，即不存在走到死路的情况。

## 解法

先给出结论：对于第 $i$ 个城市，答案为：$E_i = \frac{2m}{d_i}$。

其中 $d_i$ 是城市 $i$ 的度数（连接的铁路条数）。

这个公式与**允许原路返回**的简单随机游走完全一致，由于本题不能回溯，所以它同样成立。

## 推导

考虑状态空间为**有向边** $(u,v)$，表示“刚刚沿着边 $(u,v)$ 从 $u$ 走到 $v$，现在在 $v$”。

因为不能原路返回，从状态 $(u,v)$ 出发，下一步会等概率地走向除 $u$ 以外的 $v$ 的所有邻居。  
这构成了一个有向图上的随机游走，整个状态空间大小为 $2m$。

可以证明该马尔可夫链的**平稳分布是均匀分布**：每条有向边的平稳概率均为 $\frac{1}{2m}$。

::::info[证明]
对任意有向边 $(u,v)$，流入它的概率来自状态 $(x,u)$，其中 $x\neq v$。每个 $(x,u)$ 下一步选择 $(u,v)$ 的概率为 $\frac{1}{d_u-1}$。均匀分布 $\pi = \frac{1}{2m}$ 满足细致平衡，平稳分布确实为均匀分布。
::::

顶点 $i$ 在平稳状态下被访问的时间比例，等于所有“指向 $i$”的有向边的平稳概率之和，即：

$$
\sum_{j\in N(i)} \frac{1}{2m} = \frac{d_i}{2m}.
$$

根据随机游走返回时间的性质，顶点 $i$ 的平均返回时间 $E_i$ 就是该比例的倒数：

$$
E_i = \frac{2m}{d_i}.
$$

因此答案仅与总边数和该点的度数有关。

套公式硬算即可，时间复杂度 $O(n+m)$。

## [code](https://www.luogu.com.cn/record/280236002)

```cpp
#include <bits/stdc++.h>
#define N 25
using namespace std;
typedef long long LL;
int n , m , deg[N];
int main(){
    scanf("%d%d" , &n , &m);
    for(int i = 1 ; i <= m ; ++i){
        int u, v;
        scanf("%d%d", &u, &v);
        deg[u] += 1;
        deg[v] += 1;
    }
    double base = 2.0 * m;
    for(int i = 1 ; i <= n ; ++i)
        printf("%.12f\n" , base / deg[i]);
    return 0;
}
```
这是没有卡常的代码，就已经可以达到 $160$ ms 了，完爆 $O(nm^3)$ 解法，简单卡卡常，轻松拿下[最优解](https://www.luogu.com.cn/record/list?pid=P8657&orderBy=1&status=&page=1)。
