## 题面
给定 $N$ 个二元组 $(S_i,T_i)$，给出 $Q$ 个询问 $(X_j,Y_j,Z_j)$，对于每一个询问求出满足如下条件的二元组的数量：

- $S_i\ge X_j$
- $T_i\ge Y_j$
- $S_i + T_i \ge Z_j$

$N,Q\leq 10^5, 0\leq S_i,T_i,X_j,Y_j,Z_j\leq 10^9$。

## 题解
首先，暴力是简单做的，时间复杂度为 $\mathcal{O}(NQ)$，期望得分 $2$。

如果 $X_j + Y_j\ge Z_j$，那么这个就是一个简单的二维数点，相当于 $Z_j$ 的限制没有了，可以做到 $\mathcal{O}((N+Q)\log N)$。

![参考图片](https://cdn.luogu.com.cn/upload/image_hosting/1qgn3rx4.png)

要求蓝色区域，可以用矩形区域减去 $\triangle DGF$，要求 $\triangle DGF$，可以用 $\triangle DGF = \triangle ACD + \triangle BEF + \square OCGE - \triangle OAB$ 计算，于是问题等价于求以下五类点的数量：

- $S_i\ge X_j, T_i\ge Y_j$，系数为 $1$。
- $S_i\ge X_j, S_i + T_i < Z_j$，系数为 $-1$。
- $T_i\ge Y_j, S_i + T_i < Z_j$，系数为 $-1$。
- $S_i < X_j, T_i < Y_j$，系数为 $-1$。
- $S_i + T_i < Z_j$，系数为 $1$。

四个二维数点与一个二分即可，时间复杂度为 $\mathcal{O}((N+Q)\log N)$。
