为什么都是二项式反演啊？

换元，令 $h=x+t$，有：$\sum\limits_{i=0}^na_i(x+t)^i=\sum\limits_{i=0}^n b_ix^i$。

那就是求 $x^m$ 的系数。

注意 $i\ge m$ 才可能造成贡献。

由二项式定理知，答案为 $\sum\limits_{i=m}^n C_{i}^m\times t^{i-m}\times a_i$。

注意 $i-m\le 5$，第一项和第二项可以暴力算，第三项可以找周期算。
