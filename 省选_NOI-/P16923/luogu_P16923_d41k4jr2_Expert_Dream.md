首先考虑对于每一个独立的问题能不能做。

设当前区间 $[L,R]$ 每一个颜色 $i$ 出现 $c_i$ 次。

那么对于第 $2 \le j \le R-L+1$ 位，记 $\operatorname{len} = R-L+1$ 的数他与前面一位**不相等**的概率是 $1- \sum\limits_i \dfrac{c_i}{\operatorname{len}} \times \dfrac{c_i - 1}{\operatorname{len} - 1}$。

那么所有 $j$ 的**不相等次数**（即连续段个数）期望为 $1+(len-1) \times (1- \sum\limits_i \dfrac{c_i}{\operatorname{len}} \times \dfrac{c_i - 1}{\operatorname{len} - 1})$，即 $len -  \dfrac{\sum\limits_ic_i  (c_i - 1)}{\operatorname{len}}$。

对于多个询问 $\operatorname{len}$ 可以不用管只需要维护好 $\sum\limits_ic_i  (c_i - 1)$ 即可。

典的，使用**莫队**维护。

注意不要在莫队里乱取模，会被卡。
