首先一个想法是把序列划分成若干长度大于等于 $k$ 的段，每一段都使其全等于左端点，使代价和最小。

看到分段开始思考有没有决策单调性，也就是证明四边形不等式。

令 $s_i = \sum_{j = 1}^i a_j$，则 $w(i, j) = s_j - s_{i - 1} - (j - i + 1)a_i$。

根据结论要证明四边形不等式只需证明  
$$
\forall i < i + 1 \le j < j + 1\\ w(i, j) + w(i + 1, j + 1) \le w(i, j + 1) + w(i + 1, j)
$$

即证
$$
w(i, j + 1) - w(i, j) \ge w(i + 1, j + 1) - w(i + 1, j)
$$
即证
$$
\begin{aligned}
&s_{j + 1} - s_{i - 1} - (j - i + 2)a_i - s_{j} + s_{i - 1} + (j - i + 1)a_i \ge\\
&s_{j + 1} - s_{i} - (j - i + 1)a_{i + 1} - s_{j} + s_{i} + (j - i)a_{i + 1}
\end{aligned}
$$
即
$$
a_{j + 1} - a_i \ge a_{j + 1} - a_{i + 1}
$$

由于 $a$ 递增，故上式成立，则四边形不等式成立。

单调队列维护决策点，注意每段长度都要大于等于 $k$，所以决策点要延迟 $k$ 入队；然后我们只扫到 $n - k$，每个位置手动从把剩余部分划分成一段更新答案。

[Code](https://www.luogu.com.cn/paste/n58iuqmi) 或者 [Code](https://www.luogu.me/paste/n58iuqmi)
