## 分析

对于 $u$ 计算答案，只需要满足 $u$ 子树中的点都在 $fa_u$ 之后就行了。

那么定义状态函数 $f_{u,i}$ 为只考虑 $u$ 子树外的点（包括 $u$）且 $u$ 的相对大小为 $i$ 时的方案数。

记 $g_u = siz_u!\prod\limits_{v\in T(u)}^{}\frac{1}{siz_v}$。那么有：

- $ans_u =  f_{u,u}\times \binom{n-u}{siz_u-1}\times g_u$。

对于转移，有：

- $f_{u,i} = \sum\limits_{j<i}^{}f_{fa_u,j}\times (\prod\limits_{v\in son_{fa_u}\land v\ne u}^{}g_v)\times ((n-j-siz_u)! \prod\limits_{v\in son_{fa_u}\land v\ne u}^{}\frac{1}{siz_v!}\times \frac{1}{(n-siz_{fa_u}+1-j)!})$。

时间复杂度 $O(n^2)$。
