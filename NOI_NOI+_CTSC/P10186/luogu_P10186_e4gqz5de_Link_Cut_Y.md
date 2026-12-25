显然，方阵关于对角线对称，我们只考虑对角线下方的部分。

对于对角线下方的部分，直线 $f(x)$ 的斜率显然 $< 1$。不妨设斜率为 $\dfrac{j}{i}$，则 $i > j$，对答案的贡献为 $\left \lfloor \dfrac{n}{i} \right \rfloor ^ 2$。对答案有贡献，当且仅当 $(i, j) = 1$，否则重复计算。

故答案为：

$$\sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} \left \lfloor \dfrac{n}{i} \right \rfloor ^ 2 [(i, j) = 1]$$

发现 $\left \lfloor \dfrac{n}{i} \right \rfloor ^ 2$ 与 $j$ 无关，移到外面来，得到：

$$ = \sum_{i = 1}^{n} \left \lfloor \dfrac{n}{i} \right \rfloor ^ 2 \sum_{j = 1}^{i - 1} [(i, j) = 1]$$

发现 $j$ 枚举的就是 $i$ 的欧拉函数，所以得到：

$$ = \sum_{i = 1}^{n} \left \lfloor \dfrac{n}{i} \right \rfloor ^ 2 \varphi(i)$$

对 $i$ 整除分块，对于一个左端点为 $l$，右端点为 $r$ 的块，其贡献为：

$$\left \lfloor \dfrac{n}{l} \right \rfloor ^ 2 \times \sum_{i = l}^{r} \varphi(i)$$

可以发现我们只需要求 $\left \lfloor \dfrac{n}{i} \right \rfloor$ 处的 $\varphi$ 前缀和。由于是求根号个点值的前缀和，可以直接使用 min-25 筛，如果偷懒也可以直接杜教筛。

复杂度应该是 $O(n ^ {2 / 3})$？

代码放一下：[杜教筛代码](https://www.luogu.com.cn/paste/h2iwx17j)。
