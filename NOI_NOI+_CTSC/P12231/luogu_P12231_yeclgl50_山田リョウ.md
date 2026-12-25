经典做法需要 $1 \sim n$ 的逆元。

熟知泰勒展开
$\ln(1 + x) = \sum_{i = 1}^{n}( - 1)^{n + 1}\frac{x^{k}}{k}$，考虑
$\frac{\left( f(x) - 1 \right)^{k}}{k}$ 的组合意义是对每个 $S$
求互不交且并集为 $S$、长度为 $k$ 的非空子集圆排列个数。

于是钦定 $\max(S)$ 属于 $t_{1}$，对互不交且 $\bigcup_{i}t_{i} = S$
的非空子集序列 $t$ 计数，即
$$\left\lbrack x^{S} \right\rbrack\frac{\sum_{\max(s) = \max(S)}f_{s}x^{s}}{1 - \sum_{\max(s) < \max(S)}f_{s}x^{s}}$$

不难发现枚举 $\max(S)$ 暴力做就是
$O\left( \sum_{i = 1}^{n}i^{2}2^{i} \right) = O\left( n^{2}2^{n} \right)$。
