考虑点 $x,y$ 在一条左链上的条件。不妨假设 $x<y$，则至少要求 $p_y > p_x$。

然后考虑若 $(x,y)$ 之间存在 $>p_y$ 的数，则访问到那个位置时必然把 $x,y$ 分开了，所以要求 $\forall z \in (x,y)$，$p_z < p_y$。

此外，找到最靠右的符合 $p_z > p_x$ 且 $z < x$ 的 $z$，要求 $p_z > p_y$，原因是若 $p_z \in (p_x,p_y)$，则 $y,z,x$ 显然形成了一个非左链的结构。

不难验证这个是充要条件。

其实这一堆条件等价于，记 $r_i$ 为 $<i$ 的最大的 $j$ 使得 $p_j > p_i$，则 $r_x = r_y$ 即为充要条件。

先考虑单组询问的做法，枚举 $r_x = i$，不妨假设 $i \geq 1$，并对 $i=0$ 单独计算贡献。则我们先将 $[i,y]$ 中的数拉出来，有 $\dbinom{n}{y-i+1}$ 种，然后 $p_i$ 必然为区间最大值，$p_y$ 为次大值，中间的东西随意排，但要求 $p_x$ 为 $(i+1,x]$ 的前缀最大值，这个方案数显然是 $\dbinom{y-i-1}{x-i}\times (x-i-1)! \times (y-x-1)!$。此外，还有 $[i,y]$ 之外的数。所以对于固定的 $i$，方案数为 $\dbinom{n}{y-i+1} \times \dbinom{y-i-1}{x-i}\times (x-i-1)! \times (y-x-1)! \times (n-y+i-1)!$，拆开即为 $\dfrac{n!}{(y-i+1)!(n-y+i-1)!} \times \dfrac{(y-i-1)!}{(x-i)!(y-x-1)!} \times (x-i-1)! \times (y-x-1)! \times (n-y+i-1)!=\dfrac{n!}{(y-i+1)!}\times \dfrac{(y-i-1)!}{x-i}=\dfrac{n!}{(x-i)(y-i)(y-i+1)}$。

即求 $\sum \limits_{i=1}^{x-1} \dfrac{1}{(x-i)(y-i)(y-i+1)}$。

注意到 $\dfrac{1}{(y-i)(y-i+1)} = \dfrac{1}{y-i} - \dfrac{1}{y-i+1}$，即求 $\sum \limits_{i=1}^{x-1} \dfrac{1}{(x-i)(y-i)}$。

裂项，这个式子的 $(y-x)$ 倍为 $\sum \limits_{i=1}^{x-1} \left(\dfrac{1}{x-i} - \dfrac{1}{y-i}\right)$。

这个直接维护 $\dfrac{1}{i}$ 前缀和就行了。复杂度 $O(n_{\max}+\log P)$。
