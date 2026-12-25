$f_i$ 为前 $i$ 个，且以 $i$ 断开的最优解，则有方程：

设 $mxl_{i,j}$ 为 $i$ 到 $j$ 的左端点最大值，$mnr$ 同理。

$$f_i=\max_{j}^{i-1} [i-j+1 \le mnr_{i,j}][i-j+1 \ge mxl_{i,j}] f_j+1$$

初始时，当 $mxl_{1,i}\le i$ 且 $mnr_{1,i}\ge i$ 时 $f_i=1$。

数量同理。

分治优化 dp。

在做 $[l,r]$。

设 $mxl_i$ 为 $i$ 到中点的左端点最大值，$mnr$ 同理。

现在做到 $i$，对于 $j \le mid$ 能对 $i$ 产生贡献当：

$$\max(mxl_i,mxl_j)<i-j+1<\min(mnr_i,mnr_j)$$。

可拆成：

$$mxl_i \le i-j+1 \le mnr_i$$

且

$$mxl_j \le i-j+1 \le mnr_j$$

移向后变成：

$$i+1-mxr_i \le j \le i+1-mnl_i$$

和

$$mxl_j+j-1 \le i \le mnr_j+j-1$$

变成两个只与 $i,j$ 有关的条件，在做 $[l,mid]$是找左边可行的区间记下，做 $[mid+1,r]$ 时，在 $j$ 在区间时把加入线段树，不合法时移除，解决条件 $2$，条件 $1$ 直接将 $i$ 带入，其实是求那段区间最大值。类似扫描线。
