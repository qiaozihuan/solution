先考虑有特殊性质 B 怎么做。将所有 $y_i$ 按照 $x_i$ 排序，定义 $f_{i,j}$ 表示其中一只手在 $y_i$ 且另一只手在 $j$ 的最小花费，转移有两种：

- 将 $y_{i-1}$ 处的手移动到 $y_i$ 处：$f_{i,j}\leftarrow f_{i-1,j}+\operatorname{dis}(y_{i-1},y_i)$；
- 将另一只手移动到 $y_i$ 处：$f_{i,y_{i-1}}\leftarrow\min\left(\min\limits_{j=1}^m (f_{i-1,j}+\operatorname{dis}(j,y_i)),f_{i,y_{i-1}}\right)$；

其中 $\operatorname{dis}(a,b)$ 表示 $a,b$ 之间的距离。

接下来考虑怎么快速转移。

我们可以把 $\operatorname{dis}(a,b)$ 拆开，分 $4$ 类讨论。那么现在的形式就变得好看了很多，我们只需要压掉 $f$ 的第一维，上线段树优化即可。

再考虑没有特殊性质 B 怎么做。对于两个音符同时出现的情况，我们可以对它们钦定一个先后顺序，只需要强制第二个音符不进行第一种转移即可。

时间复杂度 $\mathcal O(n \log m)$。
