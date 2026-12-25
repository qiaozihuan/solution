考虑几何意义，$a_i$ 相当于在 $xOy$ 平面上的一个向量 $(1,a_i)$。而平均值就是将这些向量加起来之后的斜率。我们的目标是使得斜率最大。

更一般地，将每个数抽象成一个坐标系上的点 $P_i(i,S_i)$，其中 $S_i=\sum_{j=1}^i a_i$，那么 $\overrightarrow{P_{i-1}{P_i}}=(1,a_i)$。只需要考虑选点的问题即可。

对于这种与区间连续段有关且需要所有位置答案的问题，我们可以考虑分治，对某个区间 $[L,R]$，在 $[L,m]$ 和 $[m+1,R]$ 内的问题扔到下面解决，只考虑 $l\leq m,r > m$，即跨中点的情况。

枚举左端点 $l$，并统计固定 $l$ 时，左端点为 $l$ 的区间对于所有 $i \in [\max(L,m-k+2),m]$ 的最大贡献。考虑什么时候贡献最大。对于当前左端点在坐标系中的对应点 $P_i(i, S_i)$，考虑 $[m+1,R]$ 中的点 $P_j(j,S_j)$ 与 $P_i$ 连线的最大斜率。考虑三个点 $P_{j_1},P_{j_2},P_{j_3} \in [m+1,R]$，若 $\alpha_{P_{j_1},P_{j_2}}<\alpha_{P_{j_2},P_{j_3}}$（其中 $\alpha$ 表示倾斜角，可以用叉积来进行判断），那么 $P_{j_2}$ 就没有必要选。下面给出证明。

- 当 $S_{j_1}>S_{j_3}$ 时，$j_1$ 比 $j_2,j_3$ 都优；
- 当 $S_{j_1}<S_{j_3}$ 时：
   - $S_{j_2}<S_{j_1}<S_{j_3}$：$j_1$ 比 $j_2$ 优；
   - $S_{j_1}<S_{j_2}<S_{j_3}$：
     - $P_i$ 和 $P_{j_2}$ 都在 $P_{j_1}P_{j_3}$ 下方：$k_{P_iP_{j_1}}>k_{P_{j-1}P_{j_3}}>k_{P_{j_1}P_{j_2}}$，也即 $k_{P_iP_{j_1}}>k_{P_{i}P_{j_2}}$，即$j_1$ 比 $j_2$ 更优；
       ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/i3bhu09t.webp)
     - $P_i$ 在 $P_{j_1}P_{j_3}$ 上方，$P_{j_2}$ 在 $P_{j_1}P_{j_3}$ 下方：$k_{P_{j_2}P_{j_3}}>k_{P_{j_1}P_{j_3}}>k_{P_iP_{j_3}}$，又 $j_2<j_3$，故 $P_{j_2}$ 在 $P_{i}P_{j_3}$ 下方，即 $k_{P_{i}P_{j_2}}<j_{P_{i}P_{j_3}}$，即 $j_3$ 比 $j_2$ 更优；
       ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/i0cztj04.webp)


证明略微繁琐，最终我们可以得到右边需要维护的是一个上凸壳。那么我们二分 $j$ 使得在 $j$ 前的凸壳斜率比 $k_{P_iP_j}$ 大，在 $j$ 后的凸壳斜率比 $k_{P_iP_j}$ 小即可。形象地说，就是将一条初始 $k=+\infty$ 的直线斜率逐渐减小，直到与这个上凸包相切为止，如下图。


![image.png](https://cdn.luogu.com.cn/upload/image_hosting/edrsswkv.webp)

维护最大值 $\mathrm{mx}$，并更新答案即可。

这题是一道 CDQ 分治加斜率的好题。做完本题后推荐 [Optimal Train Operation](https://www.luogu.com.cn/problem/AT_utpc2023_o) 进行斜率优化 dp 与 CDQ 分治结合的练习。
