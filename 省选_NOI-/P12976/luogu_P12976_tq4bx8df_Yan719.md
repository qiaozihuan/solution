# [洛谷 P12976](https://www.luogu.com.cn/problem/P12976)

对于一对 $(i, j)$，考虑 $x_i, x_j$ 所需要满足的条件：

$$\forall k, l_{i, k} \le x_i + y_k \le r_{i, k}, l_{j, k} \le x_j + y_k \le r_{j, k}$$

也就是会得到 

$$\forall k, l_{i, k} - x_i \le y_k \le r_{i, k} - x_i, l_{j, k} - x_j \le y_k \le r_{j, k} - x_j$$

然后可以得到：

$$\forall k, l_{i, k} - x_i \le r_{j, k} - x_j, l_{j, k} - x_j \le r_{i, k} - x_i$$

对于前一个不等式，可以变为 $x_j \le x_i + (r_{j, k} - l_{i, k})$。

也就是说有 $x_j \le x_i + \min \limits _{k = 1} ^ n \{r_{j, k} - l_{i, k}\}$。

还有的一个条件是 $x_i \ge 0$，考虑加入一个 $0$ 号结点，并且对于每一个点 $i$ 连一条代表 $x_i \ge x_0 + 0$ 的边即可。

由于还需要保证字典序最小，参考 [图论 I](https://www.luogu.com.cn/article/amxn9li0) 中的 1.3.2，只需将每条边的方向取反即可。

由此得到了 $x$ 后，由于 $x$ 的约束条件是建立在保证存在 $y$ 的基础上，再加上要求字典序最小，因此直接计算 $y$ 的左边界即可。
