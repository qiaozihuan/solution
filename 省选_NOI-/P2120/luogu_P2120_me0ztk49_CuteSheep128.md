水题。

有个很显然的事情：一个仓库建在 $i$，$j$ 若是他前一个仓库那么 $(j,i]$ 的所有产品都会到 $i$。

这样，设 $dp_i$ 为在 $i$ 处建仓库使得 $[1,i]$ 都合法的代价，就可以写出转移：

$$dp_i=\min_{j=0}^{i-1}(dp_j+\sum_{k=j+1}^i(x_i-x_k)p_k+c_i)$$

那么考虑拆开：

$$dp_i=\min_{j=0}^{i-1}(dp_j+x_i\sum_{k=j+1}^ip_k-\sum_{k=j+1}^ix_kp_k)+c_i$$

令 $S_n=\sum_{i=1}^np_i$，$T_n=\sum_{i=1}^nx_ip_i$。

$$dp_i=\min_{j=0}^{i-1}(dp_j+x_i(S_i-S_j)-(T_i-T_j))+c_i$$

整理：

$$dp_i=\min_{j=0}^{i-1}(dp_j+T_j-x_iS_j)+S_ix_i+c_i-T_i$$

经典形式，斜率优化，维护下凸壳即可。
