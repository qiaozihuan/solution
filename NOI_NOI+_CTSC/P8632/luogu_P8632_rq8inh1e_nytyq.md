## Alogrithm

斜率优化。

## Solution

~~貌似部分分对正解没有提示。~~

考虑 $f_{i,j}$ 表示当前选择到第 $i$ 个村庄作为第 $j$ 个集合点，前 $i$ 个村庄的开销最小值，特殊处理 $L$ 的情况，将终点看作一个村庄，起点同理，那么答案为 $f_{n+1,4}$。

转移典中典。$\displaystyle f_{i,j}=\min_{k=0}^{i-1} \left\{f_{k,j-1}+\sum_{l=k+1}^i t_l \times (d_i-d_l)\right\}$。

注意到柿子十分繁杂，考虑前缀和，令 $st_i$ 表示人数的前缀和，由于其转移时当且只与 $t_l \times d_l$ 有关，考虑对这个式子在做一个前缀和，令为 $std_i$。

化简为 $\displaystyle \min_{k=0}^{i-1} \left\{f_{k,j-1}+d_i\times (st_i-st_k)-(std_i-std_k)\right\}$。

拆去 $\min$。如果优化转移，设决策点 $k_1$ 由优于决策点 $k$ 且 $k_1<k$，通过不等式求得决策的删除条件。下文所提到的常数项是相对的。

$$
f_{k_1,j-1}+d_i \times st_i+d_i\times st_{k_1}-std_i+std_k  \le f_{k,j-1}+d_i\times st_i - d_i \times st_k-std_i+std_k
$$

约去常数项，化简。

$$
f_{k_1,j-1}+d_i \times st_{k_1}+std_{k_1} \le f_{k,j-1}+d_i \times st_k+std_k
$$ 

注意到斜率优化，对于 $k_1$ 与 $k$ 的已知数值而下标暂定的数作为斜率，但是绝不可能不带系数项，且此时的系数项为常数项，继续化简。

$$
f_{k_1,j-1}+std_{k_1} - (f_{k,j-1}-std_k) \le d_i \times (st_k-st_{k_1})
$$

由于 $k_1 \le k$，则 $st_k-st{k_1} > 0$，最终化简不变号。

$$
\frac{f_{k_1,j-1}+std_{k_1}}{st_k-st_{k_1}} \le d_i
$$

由于维护最小值维护下凸壳即可。[This.](https://www.luogu.com.cn/paste/34j6l2g4)
