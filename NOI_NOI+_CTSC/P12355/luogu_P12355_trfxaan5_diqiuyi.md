容易证明所有 dfs 序的答案是相等的，所以答案就是 $\sum_{T}\prod son_i!\sum w_{deg_i}\over n!$。

$son_i$ 和 $deg_i$ 一起出现很烦，所以~~钦定~~固定 $n$ 为根。改成枚举 $deg$，考虑 prufer 序列，对于固定的 $deg$，对应的树的方案是 $\binom{n-2}{deg_1-1,\cdots,deg_n-1}$。答案就是 $\sum_{deg}\prod (deg_i-1)!deg_n\sum w_{deg_i}\binom{n-2}{deg_1-1,\cdots,deg_n-1}=(n-2)!\sum_{deg}deg_n\sum w_{deg_i}$。这里有一个 $deg_n\sum w_{deg_i}$ 比较烦。但是 $\sum_{deg}\sum w_{deg_i}$ 是好算的。然后我们只要对所有 $i$ 算出 $t_i\sum_{deg}[deg_n=i]$，然后 $\sum_{deg}\sum w_{deg_i}\sum t_ii\over \sum t_i$ 就是答案。

时间复杂度为 $O(\sum n+t\log \bmod)$。
