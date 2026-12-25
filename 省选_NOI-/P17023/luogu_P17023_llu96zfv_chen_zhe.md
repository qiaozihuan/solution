这是使用 GPT 5.5 Thinking Xhigh 翻译的官方题解。

下面按原题解的子任务顺序整理。记第 $i$ 盏灯的位置为 $x_i$，照明强度为 $s_i$。当它向右照射时，会延伸到 $x_i+s_i$；当它向左照射时，会从 $x_i-s_i$ 延伸到 $x_i$。目标是统计满足条件的“经济”灯集合。

## 子任务 1：$t=1,n\le 10$

直接枚举所有灯的选择与朝向。

对每盏灯，有三种状态：

- 不选这盏灯。
- 选这盏灯，并让它向左照射。
- 选这盏灯，并让它向右照射。

因此可以用三进制状态枚举所有方案，并显式检查当前集合是否满足“经济”条件。

复杂度为 $O(3^n)$。

## 子任务 2：$t=1$，且 $x_i-s_i\ne x_j$、$x_i+s_i\ne x_j-s_j$

该限制意味着，一个连续照亮区间中的所有灯都必须向右照射。

设 $\operatorname{dp}_{i,x}$ 表示只考虑编号不小于 $i$ 的灯，并且能够把选出的灯全部向右照射，使最左端被照亮的位置为 $x$ 的方案数。

转移时，默认不使用第 $i$ 盏灯，所以有 $\operatorname{dp}_{i,x}=\operatorname{dp}_{i+1,x}$。

若使用第 $i$ 盏灯，则它从 $x_i$ 向右照射到 $x_i+s_i$，因此有更新 $\operatorname{dp}_{i,x_i}\gets 1+\operatorname{dp}_{i+1,x_i+s_i}$。

复杂度为 $O(n+X)$，其中 $X$ 是坐标范围。

## 子任务 3：$t=1$，且所有 $s_i$ 两两不同

考虑任意一个合法方案。它的朝向结构一定是：前面若干盏灯向右照射，后面若干盏灯向左照射。

原因是，一旦某盏灯开始向左照射，那么后面的灯必须继续照亮它的右端，否则会出现断点，所以之后的灯都应向左照射。

在这一子任务中，除了只包含一盏灯的集合之外，每个集合的合法朝向是唯一的：

- 如果方案中既有向右的灯，也有向左的灯，则分界点唯一。
- 如果所有灯都朝同一方向，要想整体翻转后仍合法，则需要所有 $s_i$ 相等，而这里所有 $s_i$ 两两不同。

于是可以这样计数：

1. 按子任务 2 的方式计算一遍 DP，得到以左边界 $x$ 开始的方案数。
2. 反向再计算一遍类似 DP，得到以右边界 $x$ 结束的方案数。
3. 枚举左右两部分相接的位置，把两个 DP 值相乘。
4. 再额外加入“所有灯都朝同一方向”的方案。
5. 最后减去 $n$，因为只选一盏灯的集合被左右两种方向重复计算了一次。

复杂度为 $O(n+X)$。

## 子任务 4：$t=1$，且所有 $s_i$ 相等

仍然计算左右两个方向的 DP。

此时合法方案分为两类：

- 所有灯都朝同一方向，这类方案可以直接对任意一侧的 DP 求和。
- 同时存在向右和向左的灯，此时枚举两部分的接触点并相乘。

复杂度同样为 $O(n+X)$。

## 子任务 5：$t=1,n\le 1000$

设 $\operatorname{dp}_{i,x}$ 表示已经考虑了前 $i$ 盏灯，选出了一些经济灯，并且最后一个被照亮的坐标为 $x$ 的方案数。

加入第 $i$ 盏灯时，有两种转移：

- 若让它向左照射，则需要之前照亮到 $x_i-s_i$，更新 $\operatorname{dp}_{i+1,x_i}\gets \operatorname{dp}_{i,x_i-s_i}+1$。
- 若让它向右照射，则需要之前照亮到 $x_i$，更新 $\operatorname{dp}_{i+1,x_i+s_i}\gets \operatorname{dp}_{i,x_i}+1$。

这里统计的是带朝向的方案数。接下来要处理重复计数。

一个经济集合会被统计多次，当且仅当每盏灯都可以反向而集合仍然经济。显然，这种集合中所有灯必须都朝同一个方向，否则翻转后会产生断点。

设灯的编号为 $i_1,i_2,\ldots,i_k$。它们能同时向右或同时向左形成同一个集合，当且仅当满足 $x_{i_1}+s_{i_1}=x_{i_2}$，$x_{i_2}+s_{i_2}=x_{i_3}$，一直到 $x_{i_{k-1}}+s_{i_{k-1}}=x_{i_k}$，并且 $s_{i_1}=s_{i_2}=\cdots=s_{i_k}$。

因此，答案等于所有 DP 状态之和减去这类链的数量。

若用普通数组维护 DP，可以做到 $O(n^2)$；若用 `std::map` 维护坐标状态，则复杂度为 $O(n^2\log n)$。链的数量也可以在 $O(n^2)$ 内枚举计算。

## 子任务 6：$t=1$

现在需要把上一子任务的 DP 和链计数都优化到线性级别。

注意到处理第 $i$ 盏灯时，只会影响两个坐标状态。因此直接维护 $\operatorname{dp}_x$，表示当前以坐标 $x$ 结尾的经济集合数量。

对第 $i$ 盏灯，转移为：

- $\operatorname{dp}_{x_i+s_i}\gets \operatorname{dp}_{x_i+s_i}+\operatorname{dp}_{x_i}+1$。
- $\operatorname{dp}_{x_i}\gets \operatorname{dp}_{x_i}+\operatorname{dp}_{x_i-s_i}+1$。

链计数也可以线性维护。设 $\operatorname{dp2}_i$ 表示以第 $i$ 盏灯结尾的链数量。

要计算第 $j$ 盏灯的链数，只需检查坐标 $x_j-s_j$ 处是否有灯。若有，设其编号为 $i$：

- 若 $s_i=s_j$，则 $\operatorname{dp2}_j=\operatorname{dp2}_i+1$。
- 否则 $\operatorname{dp2}_j=1$。

这样即可在线性时间内得到答案。

## 子任务 7：$t=2$，且若 $x_i=x_{i+1}$，则 $s_i\ne s_{i+1}$

仍然使用子任务 6 的 DP。

如果某个坐标处只有一盏灯，转移不变。若某个坐标处有两个探照灯，设它们的照明强度分别为 $s_1$ 和 $s_2$，当前灯所在位置为 $x_i$，则转移为：

- $\operatorname{dp}_{x_i+s_1}\gets \operatorname{dp}_{x_i+s_1}+\operatorname{dp}_{x_i}+\operatorname{dp}_{x_i-s_2}+2$。
- $\operatorname{dp}_{x_i+s_2}\gets \operatorname{dp}_{x_i+s_2}+\operatorname{dp}_{x_i}+\operatorname{dp}_{x_i-s_1}+2$。
- $\operatorname{dp}_{x_i}\gets \operatorname{dp}_{x_i}+\operatorname{dp}_{x_i-s_1}+\operatorname{dp}_{x_i-s_2}+2$。

还需要统计哪些集合在改变朝向之后仍然会被重复计数。对于一盏有两个探照灯的灯来说，还可能出现把两个探照灯的方向互换的情况。

因此引入 $\operatorname{dpchain}_{x,y}$，表示链结束在坐标 $x$，并且如果将最后一盏灯的探照灯方向互换，最后被照亮的坐标会增加 $y$ 的链数。

设 $s_1>s_2$。转移如下：

- $\operatorname{dpchain}_{x_i,s_1}\gets \operatorname{dpchain}_{x_i,s_1}+1+\operatorname{dpchain}_{x_i-s_1,s_1}$。
- $\operatorname{dpchain}_{x_i,s_2}\gets \operatorname{dpchain}_{x_i,s_2}+1+\operatorname{dpchain}_{x_i-s_2,s_2}$。
- $\operatorname{dpchain}_{x_i+s_2,s_1-s_2}\gets \operatorname{dpchain}_{x_i+s_2,s_1-s_2}+1+\operatorname{dpchain}_{x_i-s_1,s_1-s_2}$。

若某个位置只有一个探照灯，则转移为 $\operatorname{dpchain}_{x_i,s_i}\gets \operatorname{dpchain}_{x_i,s_i}+1+\operatorname{dpchain}_{x_i-s_i,s_i}$。

可以用 `std::map<int, map<int, int> >` 维护这些状态。

所有会被重复统计的链都会被 $\operatorname{dpchain}$ 计入。直观地说，交换探照灯方向后，每盏灯照亮的区间都会整体平移一个由强度差决定的量。因此最终答案为所有 $\operatorname{dp}$ 状态之和减去所有 $\operatorname{dpchain}$ 状态之和。

## 完整做法

最后一组数据中，需要对转移稍作修改。原题解给出的转移为：

- $\operatorname{dp}_{x_i+s_i}\gets \operatorname{dp}_{x_i+s_i}+2\operatorname{dp}_{x_i}+\operatorname{dp}_{x_i}+3$。
- $\operatorname{dp}_{x_i}\gets \operatorname{dp}_{x_i-s_i}+2\operatorname{dp}_{x_i}+\operatorname{dp}_{x_i}+2$。

对应地，链的转移变为 $\operatorname{dpchain}_{x_i,s_i}\gets \operatorname{dpchain}_{x_i,s_i}+2+2\operatorname{dpchain}_{x_i-s_i,s_i}$。

实现时需要注意，同一轮中的多个状态更新应使用更新前的值，避免原地覆盖导致重复计数。
