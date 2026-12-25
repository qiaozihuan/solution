首先总行列数为 $n+m$，而每行每列要么完全相同要么不完全相同，所以 $n+m$ 必须是奇数。容易发现此时只要完全相同的行列数是偶数，不完全相同的行列数就必然是奇数，那么只需满足前者即可。

直接枚举完全相同的行列数，设 $f_{i,j}$ 为恰好 $i$ 行 $j$ 列相同的方案数。套路地恰好转钦定，设 $g_{i,j}$ 为钦定 $i$ 行 $j$ 列相同的方案数。$g$ 容易计算：

- $i=j=0$，则 $g_{i,j}=2^{nm}$。

- $i=0,j\ne 0$，则 $g_{i,j}=\binom{m}{j}\times 2^{n(m-j)}\times 2^j$。

- $i\ne 0,j=0$，则 $g_{i,j}=\binom{n}{i}\times 2^{m(n-i)}\times 2^i$。

- $i,j\ne 0$，则 $g_{i,j}=\binom{n}{i}\times\binom{m}{j}\times 2^{(n-i)(m-j)}\times 2$。

那么由二项式反演可得：

$$f_{i,j}=\sum\limits_{p=i}^n\sum\limits_{q=j}^m(-1)^{n-p}(-1)^{m-q}\binom{p}{i}\binom{q}{j}g_{p,q}$$

此时直接算的复杂度 $O(n^4)$。但是我们注意到最后的答案只和 $i+j$ 有关，不需要分开记录 $i,j$。设 $h_i$ 为钦定 $i$ 个行列完全相同的方案数，$k_i$ 为恰好的方案数。此时 $h$ 可以由 $g$ 直接得到，而对于 $k$ 二项式反演又有：

$$k_i=\sum\limits_{j=i}^{n+m}(-1)^{n+m-j}\binom{j}{i}h_j$$

直接计算可以做到 $O(n^2)$。显然没法再从思路上优化了，考虑把答案式子写出来：

$$\sum\limits_{i=0}^{n+m}[2\mid i]\sum\limits_{j=i}^{n+m}(-1)^{n+m-j}\binom{j}{i}h_j$$

直接把 $h$ 提到前面去：

$$\sum\limits_{i=0}^{n+m}(-1)^ih_i\sum\limits_{j=0}^i[2\mid i]\binom{i}{j}$$

后面那个求和总和其实等于 $2^{i-1}$（在 $i=0$ 时为 $1$，需要特判），可以通过 $(1+1)^i+(1-1)^i$ 展开来证明。那么式子变成：

$$h_0+\frac{1}{2}\sum\limits_{i=0}^{n+m}(-2)^ih_i$$

此时我们又化不动这个式子了，但是复杂度因为暴力算 $g_{i,j}$ 还是 $O(n^2)$ 的，考虑直接把 $g$ 的式子带进去：

$$h_0+\frac{1}{2}\sum\limits_{i=0}^{n+m}(-2)^i(g_{0,i}+g_{1,0}+\sum\limits_{j=1}^{i-1}g_{j,i-j})$$

$g_{0,i}$ 和 $g_{i,0}$ 两项是可以线性的，重点考虑最后那一个，还是展开（这里只保留重要的部分）：

$$\frac{1}{2}\sum\limits_{i=1}^{n+m}(-2)^i\sum\limits_{j=1}^{i-1}\binom{n}{j}\binom{m}{i-j}2^{(n-j)(m-i+j)+1}$$

把 $j$ 换成 $i$，$i-j$ 换成 $j$，可得：

$$\sum\limits_{i=1}^{n}\sum\limits_{j=1}^m(-2)^{i+j}\binom{n}{i}\binom{m}{j}2^{(n-i)(m-j)}$$

$i,j$ 拆开：

$$\sum\limits_{i=1}^n\binom{n}{i}(-2)^i\sum\limits_{j=1}^m\binom{m}{j}(2^{n-i})^{m-j}(-2)^j$$

最后那里是一个二项式定理的形式少了 $j=0$ 那一项，等于 $(2^{n-i}-2)^m-2^{m(n-1)}$。此时就可以直接算了，算上快速幂复杂度是 $O(n\log n)$。
