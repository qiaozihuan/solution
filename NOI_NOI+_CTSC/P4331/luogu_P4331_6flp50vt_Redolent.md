线性规划对偶。爱来自 [https://www.luogu.com.cn/discuss/594010](https://www.luogu.com.cn/discuss/594010)。

先将每个位置上的数改为 $t_i-i$，将限制从递增改为不减。

考虑将条件写成线性规划的形式：

设 $d_i=|t_i-z_i|$，那么有：

$$
\begin{cases}
z_{i+1}\ge z_i&1\le i<n\\
-d_i\le t_i-z_i\le d_i&1\le i\le n\\
z_i,d_i\ge 0&1\le i\le n\\
\end{cases}
$$

整理可得：

$$
\begin{cases}
z_{i+1}-z_i\ge 0&1\le i<n\\
d_i-z_i\ge -t_i&1\le i\le n\\
z_i+d_i\ge t_i&1\le i\le n\\
z_i,d_i\ge 0&1\le i\le n\\
\end{cases}
$$

求 $\min\limits_{z,d}\sum d_i$。

其对偶形式为（令 $a_0=a_n=0$）：

$$
\begin{cases}
a_{i-1}-a_i-b_i+c_i\le 0&1\le i\le n\\
b_i+c_i\le 1&1\le i\le n\\
a_i,b_i,c_i\ge 0&1\le i\le n\\
\end{cases}
$$

求 $\max\limits_{a,b,c}\sum t_i(c_i-b_i)$。

我们发现将序列翻转一下，等价于 [CF865D](https://www.luogu.com.cn/problem/CF865D)：$a_i$ 表示当前持有的股票数量，$b_i$ 表示每天购买的股票数量，$c_i$ 表示每天卖出的股票数量，$t_i$ 表示每天股票价格。使用堆维护反悔贪心即可。
