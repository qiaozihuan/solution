事实上我赛时结论是猜的。

---

本题解重点在于提供一种奇怪的结论证明方式（好像证复杂了但很好想啊）。

求证：

$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor = n^2 + \prod p_i ^ {\lfloor e_{i} / 2 \rfloor}
$$

证明如下：

设 $ n = \prod p_i^{e_i} $，其中 $ p_i $ 为质数，$ e_i $ 为正整数。定义 $ m = \prod p_i^{\lfloor e_i / 2 \rfloor} $。

考虑集合 $ S = \{1, 2, \dots, n\} \times \{1, 2, \dots, n\} $，则 $ |S| = n^2 $。

定义集合：
- $ P = \left\{ (x, y) \in S \mid y \leq \frac{x^2}{n} \right\} $，则 $ |P| = \sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor $。
- $ Q = \left\{ (x, y) \in S \mid y \leq \sqrt{nx} \right\} $，则 $ |Q| = \sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor $.

需证 $ |P| + |Q| = n^2 + m $.

首先，注意到 $ |P| = \left| \left\{ (x, y) \in S \mid x^2 \geq n y \right\} \right| $，因为 $ y \leq \frac{x^2}{n} $ 等价于 $ n y \leq x^2 $.

其次，由对称性，$ |Q| = \left| \left\{ (x, y) \in S \mid y^2 \leq n x \right\} \right| = \left| \left\{ (x, y) \in S \mid x^2 \leq n y \right\} \right| $。

令 $ u = \left| \left\{ (x, y) \in S \mid x^2 \leq n y \right\} \right| $，则 $ u = |Q| $.

现在，考虑集合 $ \{ (x, y) \in S \mid x^2 \geq n y \} $ 和 $ \{ (x, y) \in S \mid x^2 \leq n y \} $。它们的并集为 $ S $，且交集为 $ \{ (x, y) \in S \mid x^2 = n y \} $。因此：
$$
\left| \left\{ x^2 \geq n y \right\} \right| + \left| \left\{ x^2 \leq n y \right\} \right| = |S| + \left| \left\{ x^2 = n y \right\} \right| = n^2 + \left| \left\{ x^2 = n y \right\} \right|
$$
即：
$$
|P| + u = n^2 + \left| \left\{ x^2 = n y \right\} \right|
$$
代入 $ u = |Q| $，得：
$$
|P| + |Q| = n^2 + \left| \left\{ x^2 = n y \right\} \right|
$$

现在计算 $ \left| \left\{ (x, y) \in S \mid x^2 = n y \right\} \right| $。由 $ x^2 = n y $ 可得 $ y = \frac{x^2}{n} $。由于 $ y $ 为整数，$ n $ 必须整除 $ x^2 $，即 $ n \mid x^2 $。同时 $ y \leq n $，故 $ \frac{x^2}{n} \leq n $，即 $ x^2 \leq n^2 $，所以 $ x \leq n $。因此：
$$
\left| \left\{ (x, y) \in S \mid x^2 = n y \right\} \right| = \left| \left\{ x \in \{1, 2, \dots, n\} \mid \left(n \mid x^2\right) \right\} \right|
$$

因为 $ n = \prod p_i^{e_i} $，所以 $ n \mid x^2 $ 当且仅当对于每个 $ i $，有 $ e_i \leq 2\alpha_i $，其中 $ x = \prod p_i^{\alpha_i} $。即 $ \alpha_i \geq \lceil e_i / 2 \rceil $。令 $ d = \prod p_i^{\lceil e_i / 2 \rceil} $，则 $ x $ 必须是 $ d $ 的倍数。注意到 $ m = \prod p_i^{\lfloor e_i / 2 \rfloor} $，且 $ d \cdot m = \prod p_i^{\lceil e_i / 2 \rceil + \lfloor e_i / 2 \rfloor} = \prod p_i^{e_i} = n $，所以 $ d = n / m $。因此，满足 $ n \mid x^2 $ 的 $ x $ 即为 $ d $ 的倍数，且 $ x \leq n $，故这样的 $ x $ 的个数为 $ \lfloor n / d \rfloor = \lfloor n / (n / m) \rfloor = \lfloor m \rfloor = m $。因此：
$$
\left| \left\{ x \in \{1, 2, \dots, n\} \mid \left(n \mid x^2\right) \right\} \right| = m
$$

综上：
$$
|P| + |Q| = n^2 + m
$$
即：
$$
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor = n^2 + \prod p_i^{\lfloor e_i / 2 \rfloor}
$$

证毕。

---

具体实现就是将 $n$ 质因数分解直接计算右式。

笔者赛时犯唐，用了 Pollard-Rho，复杂度约为 $\mathcal{O}\left(Tn^{1/4}\right)$。

事实上可以预处理筛出 $\sqrt[3]{n}$ 即 $10^6$ 内的所有质数，剩下的是一个大于 $10^6$ 质数或两个这样质数的积，直接暴力拆开特判处理。复杂度约 $\mathcal{O}\left({n}^{1/3} + T\left(n^{2/3} \right)^{1/2} \right) = \mathcal{O} \left(Tn^{1 / 3} \right)$，也能过。

代码很丑就不放了。

*本文通过集合证明的方式由 DeepSeek 启发，其余证明过程皆是本人书写，轻喷。*
