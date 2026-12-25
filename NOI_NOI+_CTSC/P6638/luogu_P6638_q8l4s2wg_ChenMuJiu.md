感觉是主席树板板，不太明白为什么能评到紫。

首先很套路地把询问差分，转成求前缀 $[1,R]$ 内一共触发了多少次常规。对于所有满足 $a_i\le R$ 的常规，其贡献为 $\lfloor\frac{R-a_i}{k}\rfloor$。  
不妨令 $R=xk+c,\ a_i=yk+d,\ 0\le c,d<k$,
则 $\lfloor\frac{R-a_i}{k}\rfloor=x-y-[c<d]$。
因此，对于一次前缀查询 $R$，只需要知道：
1. 满足 $a_i\le R$ 的个数；
2. 这些 $a_i$ 的 $\lfloor \frac{a_i}{k}\rfloor$ 之和；
3. 这些 $a_i$ 中，满足 $a_i\bmod k>R\bmod k$ 的个数。

前两项可以排序后用前缀和直接维护；第三项则把 $a_i\bmod k$ 离散化后，用可持久化线段树维护每个前缀内余数的出现次数，查询时统计余数大于 $R\bmod k$ 的个数即可。
