## 分析

对于 $\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{n} dis(d_i,d_j)$，我们有：

$$
\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{n} dis(d_i,d_j)\\
=\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{n} dep_{d_i}+dep_{d_j}-2dep_{\operatorname{LCA}(d_i,d_j)}\\
=2n\sum\limits_{i=1}^{n}dep_{d_i}-2\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{n} dep_{\operatorname{LCA}(d_i,d_j)}\\
$$

现在考虑 $n \to n+1$ 时答案的变化。首先前面那个求和可以直接维护出来，然后后面那个由于前 $n$ 个数的答案没变，所以只相当于求 $4 \sum \limits_{j=1}^{n+1}dep_{\operatorname{LCA}(d_{n+1},d_j)}-2dep_{d_{n+1}}$。这个相当于求一个点与其它所有点的路径交的大小和。是个典的东西，我们每次将 $1 \sim d_{n+1}$ 路径上的边价值增加 $w_{u,v}$，那么 $n+1$ 与其它所有点的路径交的大小和就是 $1 \sim d_{n+1}$ 的价值和。拿树剖维护即可，时间复杂度 $O(n\log ^2 n)$。
