### 题意简述

给定一个序列，每次查询询问对一个字串随机重排后最长连续段的期望个数。

### 题解

对于一个区间，设区间长度为 $len$，颜色 $i$ 有 $num_i$ 个。

相邻若有相同数则使期望减少一，相邻相同概率为 $\sum \frac{num_i(num_i-1)}{len(len-1)}$。

故一段区间相邻相同的个数期望为 $(len-1)\sum \frac{num_i(num_i-1)}{len(len-1)}$，即 $\frac{\sum num_i(num_i-1)}{len}$。

则答案为 $len-\frac{\sum num_i(num_i-1)}{len}$。

我们设 $S=\sum num_i(num_i-1)$。

考虑当一个颜色 $c$ 加入时，新的 $S$ 就等于 $S-(num_i-1)(num_i-2)+num_i(num_i-1)$，减少同理。

我们可以使用莫队来维护 $S$ 和 $num$，进而求出答案。
