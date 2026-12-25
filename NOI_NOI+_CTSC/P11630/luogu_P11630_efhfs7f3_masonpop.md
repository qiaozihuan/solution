赛后重新做 1h 过，哈哈。可说这些又有什么意义呢，赛时看不出来这个是签就是自己水平低下吧。

首先考虑区间覆盖问题的一个经典模型，就是 $f_{i,j}$ 表示当前考虑到位置 $i$，之前有 $j$ 个**未闭合**的区间的最大价值。转移可以考虑在当前位置，把一部分区间断掉（即右端点设为 $i-1$，另一部分延伸出去）。对于此题，容易发现答案只和每个位置的覆盖次数有关，因此直接实现上述 DP 就可以做到 $O(nV)$，离散化一下就是 $O(n^2)$ 了，可以得到 40pts。

对于正解，我们可以考虑一下 $j$ 的变化过程以及对应的答案变化。走到一个位置 $i$ 时，有三种可能：

① $j$ 不变，获得 $[j\ge a_i]\times b_i$ 的收益。

② $b_i\ge 0$，此时将 $j$ 上调到 $a_i$（当然满足 $j<a_i$），获得 $b_i-(a_i-j)\times m$ 的收益。容易发现上调更多没有意义，因为可以等到需要的时候再调。

③ $b_i<0$，此时将 $j$ 下调到 $a_i-1$，收益不变。

称情况 ②③ 为在 $i$ 位置的一次”调整“。这时可以发现，如果选择在 $i$ 位置调整，那么调整后的 $j$ 是确定的，值为 $a_i-[b_i<0]$，设为 $c_i$。因此可以把第二维去掉，直接设 $f_i$ 表示最后一次调整在位置 $i$ 的最大价值。转移枚举上一个调整位置 $j$，分类转移：

$$\begin{aligned}f_i\leftarrow \end{aligned}\max \limits_{c_j\ge c_i}\{f_j+\sum\limits_{k=j}^{i-1} [c_j\ge a_k]\times b_k\}$$

$$\begin{aligned}f_i\leftarrow \end{aligned}\max \limits_{c_j\le c_i}\{f_j-m\times (c_i-c_j)+\sum\limits_{k=j}^{i-1} [c_j\ge a_k]\times b_k\}$$

拿两颗线段树分别维护 $f_j,f_j+mc_j$ 的区间最值即可。$O(n\log n)$。

[qoj submission](https://qoj.ac/submission/878593)。
