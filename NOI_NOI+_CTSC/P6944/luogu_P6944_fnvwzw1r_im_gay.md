很有趣的题目。

首先，设第 $i$ 个人额外多了 $y_i$ 颗宝石，且 $\sum y_i=d$。考虑如何计算这个事件的概率。

+ 对于每个人 $i$，其第 $j$ 颗获得的宝石可以从前 $(j-1)$ 颗分裂出来，总的就是 $y_i!$ 种方案；
+ 我们需要把分裂事件放到这 $d$ 天中进行，同一个人的事件看作相同元素，则为

$$\binom{d}{y_1,y_2,\dots,y_n}$$

综上，共有 $d!$ 种方案，而总方案数是一定的，故每种$(y_1,y_2,\dots,y_n)$ 发生的概率相等。具体地，总方案数为 $d! \binom{n+d-1}{n-1}$，故单个序列的概率为 $\frac{1}{\binom{n+d-1}{n-1}}$。问题转化为：

> 在所有和为 $d$ 的非负整数序列 $Y=(y_1,y_2,\dots,y_n)$ 中，均匀随机选择一个，求前 $r$ 大元素的期望和 $+r$。

考虑一个序列 $Y$，将元素降序排序，把 $(i,y_i)$ 视作从 $x=i$ 开始向上 $y_i$ 个方块；那么设第 $k$ 行有 $c_k$ 个方块，所求即

$$\sum_{k=1}^d \min(r,c_k)$$

基于这个观察，有 $\mathcal O(dn^2)$ 做法（足以通过本题）：

+ 记 $f_{i,j}$ 表示从第一层到当前层放置了 $i$ 个方块，且当前层有 $j$ 个方块的方案数，向下转移，则

$$f_{i,j} = \sum_{j' \ge j} f_{i-j,j'} \binom{j'}{j}$$

转移的时候另开一个数组算一下期望就行。

$$g_{i,j}=\sum_{j' \ge j} \left[g_{i-j,j'} \binom{j'}{j} + f_{i-j,j'} \binom{j'}{j}\min(r,j) \right]$$

答案就是

$$\dfrac{\sum_{i=1}^n g_{d,j}}{\binom{n+d-1}{n-1}}+r$$

---

我们考虑硬算，根据期望的线性性，只需要对每一个 $k \in [1,d]$ 求出 $\min(r,c_k)$ 的期望值，这就要求恰好有 $j$ 列方块 $\ge k$ 的方案数。

这是可以用容斥定理解决的，先钦定 $j$ 列方块 $\ge k$ 即

$$g(j)=\binom{n}{j}\binom{(d-ik)+n-1}{n-1}$$

设 $f(i)$ 为恰好 $i$ 列方块 $\ge k$ 则有

$$g(i) = \sum_{j \ge i} \binom{j}{i} f(j) \iff f(j)=\sum_{i \ge j} (-1)^{i-j}\binom{i}{j} g(i)$$

由二项式反演可知。这样就得到了答案式子（推导预警）：

$$\begin{aligned}E &= r+\dfrac{1}{\binom{n+d-1}{n-1}} \sum_{k=1}^d \sum_{j=1}^n \min(r,j) \sum_{i=j}^n (-1)^{i-j} \binom{n}{i}\binom{i}{j}\binom{d-ik+n-1}{n-1} \\&=r+\dfrac{1}{\binom{n+d-1}{n-1}} \sum_{i=1}^n\binom{n}{i} \underbrace{\sum_{j=1}^i \min(r,j) (-1)^{i-j} \binom{i}{j}}_{F(i)}\sum_{k=1}^{\lfloor d/i\rfloor}\binom{d-ik+n-1}{n-1}\end{aligned}$$

分析一下 $F(i)$，显然 $F(1)=1$。

当 $2 \le i \le r$ 时，

$$\begin{aligned} F(i) &= (-1)^i\sum_{j=1}^i (-1)^{j}j \binom{i}{j} \\&= i(-1)^i \sum_{j=1}^i (-1)^j \binom{i-1}{j-1} \\&= -i(-1)^i \sum_{j=0}^{i-1} (-1)^j \binom{i-1}{j} \\&= 0.\end{aligned}$$

注意到后面的部分是 $(1-1)^{i-1}$ 的二项式展开。

当 $i>r$ 时，分别求和，对 $j \le r$ 类似化简可得

$$-i(-1)^i \sum_{j=0}^{r-1} (-1)^j \binom{i-1}{j}$$

注意到后面的和式是杨辉三角第 $i-1$ 行前缀交错求和，那么反推到上一行可以得到 $(-1)^{r-1}\binom{i-2}{r-1}$。由此全式为 $i(-1)^{i-r}\binom{i-2}{r-1}$。

对 $j>r$，这部分是 $r \sum_{j=r+1}^i (-1)^{i-j} \binom{i}{j}$，也就是杨辉三角第 $i$ 行后缀交错求和，和式为 $(-1)^{i-r-1}\binom{i-1}{r}$。全部加起来得到

$$F(i)=(-1)^{i-r}\binom{i-2}{r-1}, \qquad i>r$$

代回原式，可以得到

$$E=r+\frac{1}{\binom{n+d-1}{n-1}} \sum_{i=1}^n \binom{n}{i} F(i) \sum_{i \mid m} \underbrace{\binom{d-m+n-1}{n-1}}_{G(m)}$$

对于后面的和式，对 $G$ 做一个高维后缀和（维度是质数的指数），这可以用类似埃氏筛的方式解决，时间复杂度 $\mathcal O(n+d\log\log n)$。

> 闲话：有点大炮打蚊子了，并且最后这种方法会被卡精度。所以这道题还是写 $\mathcal O(n^3)$ 的吧。
