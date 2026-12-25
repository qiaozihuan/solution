把每个 $l_i$ 视为左括号，每个 $r_i$ 视为右括号，容易发现原题中“区间组”的条件其实就相当于合法括号序列。考虑对于每个匹配的括号，计算有多少合法括号序列包含了这组括号。令左括号为 $l$，右括号为 $r$，若 $l$ 和 $r$ 相匹配，则中间部分一定为一个合法括号序列，左右两边拼起来也是一个合法括号序列。因此共有 $\operatorname{cat}(\frac{2n-r+l-1}{2})\operatorname{cat}(\frac{r-l-1}{2})$ 中合法括号序列包含了这个括号，这对括号的贡献为 $a_la_r\operatorname{cat}(\frac{2n-r+l-1}{2})\operatorname{cat}(\frac{r-l-1}{2})$。

容易发现包含这对括号的合法序列数量只和它们的差值有关，考虑枚举 $d=r-l$。

把式子列出来：$\sum\limits_{d\le2n\wedge d\bmod2=1}^{} (\operatorname{cat}(\frac{2n-d-1}{2})\operatorname{cat}(\frac{d-1}{2})\sum\limits_{l=1}^{2n-d} a_la_{l+d})$。

前面这个求和是简单的，考虑后面的 $\sum\limits_{l=1}^{2n-d} a_la_{l+d}$。根据套路，将 $a$ 数组逆序。令 $b_i=a_{2n-i+1}$，则原式变为 $\sum\limits_{l=1}^{2n-d}a_lb_{2n-l-d+1}$，这是卷积形式，NTT 即可。
