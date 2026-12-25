无聊的水题。

根据裴蜀定理，显然能组合出任意值的充要条件是，选出的数的 $\gcd = 1$。

设 $g(i)$ 为在 $1 \sim n$ 中选出若干个数使得它们 $\gcd = i$ 的方案数，$f(i)$ 为在 $1 \sim n$ 中选出若干个数使得它们 $\gcd$ 是 $i$ 的倍数的方案数。我们有：

$$f(i) = \sum\limits_{i \mid j} g(j) = 2^{\left\lfloor\frac{n}{i}\right\rfloor} - 1$$

$$g(i) = \sum\limits_{i \mid j} \mu(\frac{j}{i}) f(j)$$

因此：

$$g(1) = \sum\limits_{i = 1}^n \mu(i) (2^{\left\lfloor\frac{n}{i}\right\rfloor} - 1)$$

整除分块后使用杜教筛计算 $\mu(i)$ 前缀和，复杂度 $O(\sqrt{n} \log n + n^{\frac{2}{3}})$。
