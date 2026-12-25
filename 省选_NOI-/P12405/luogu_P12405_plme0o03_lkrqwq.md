我们定义 $f_{k}(i)$ 为操作 $k$ 步后大小为 $i$ 的星团数量，那么答案为：

$$
a_m = \sum_{i = 1} ^ n f_{m}(i)k^i.
$$

开始推导 $a$：

$$
\begin{aligned}
a_x &= a_{x - 1} + \sum_{i = 2} ^ n f_{x - 1}(i)\frac{k(k^{i - 1} - 1)}{k - 1} \\
&= a_{x - 1} + \frac{k}{k - 1}\left(\sum_{i = 2} ^ n f_{x - 1}(i)k^{i - 1} - \sum_{i = 2} ^ n f_{x - 1}(i)\right) \\ &= a_{x - 1} + \frac{k}{k - 1}\left\{\frac{a_{x - 1}}{k} - f_{x - 1}(1) - \left[{n+ x - 2 \choose x - 1} - f_{x - 1}(1)\right]\right\} \\
&= a_{x - 1} + \frac{k}{k - 1}\left[\frac{a_{x - 1}}{k} - {n +x - 2 \choose x - 1}\right] \\
&= a_{x - 1} +\frac{a_{x - 1} - k{n + x - 2 \choose x - 1}}{k - 1} \\
&= \frac{k}{k - 1}\left[a_{x - 1} - {n + x - 2 \choose x - 1}\right].
\end{aligned}
$$

$O(m)$ 递推即可。
