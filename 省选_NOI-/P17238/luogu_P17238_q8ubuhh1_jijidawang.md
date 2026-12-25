$$
\begin{aligned}
&\sum_{i = 1}^n \sum_{j = 1}^n \gcd(ij, m)
\\ =\ &\sum_x\gcd(x,m) \sum_{i, j} [ij = x]
\\ =\ &\sum_x \sum_{i, j} [ij = x]\sum_{d\mid\gcd(x,m)}\varphi(d)
\\ =\ &\sum_{d\mid m}\varphi(d) \sum_{i, j} [d\mid ij]
\end{aligned}
$$

支付一次 Dirichlet 前缀和的代价，下面只需要对每个 $d$ 算 $f(d) = \#\{(i, j) \mid 1\le i, j\le n, d\mid ij\}$。

考虑按照 $g = \gcd(i, d)$ 分类，并令 $i = g\cdot i', d = g\cdot t$，则 $d\mid ij$ 也就是 $t \mid j$，这里 $\gcd(i', t) = 1$ 从而约掉。$j$ 没有限制，数量自然是 $\lfloor n/t\rfloor$，而 $i'$ 的数量可以写作 $A(\lfloor n/g\rfloor, t) = \#\{1\le i' \le \lfloor n/g\rfloor \mid \gcd(i', t) = 1\}$。从而

$$f(d) = \sum_{g\mid d} \left\lfloor \frac nt\right\rfloor A\left(\left\lfloor \frac ng\right\rfloor, t\right)$$

那么枚举 $t$，其可能有贡献的就是 $1\le g \le \lfloor n/t\rfloor$。可见若 $A$ 完成全部计算后，统计 $f$ 的复杂度是 $O(n\log n)$ 的。

那么问题变为：$A(a, b) = \#\{1\le i' \le a \mid \gcd(i', b) = 1\}$，对每个 $1\le b \le n$，$1\le g \le \lfloor n/b\rfloor$，计算 $A\left(\left\lfloor n/g\right\rfloor, b\right)$。考虑

$$A(\left\lfloor n/g\right\rfloor, b) = \sum_{i' = 1}^{\left\lfloor n/g\right\rfloor} [\gcd(i', b) = 1] = \sum_{d\mid b} \mu(d) \left\lfloor \dfrac{n}{gd}\right\rfloor$$

固定 $g$，枚举 $g, d$ 计算 $\mu(d) \lfloor n/gd\rfloor$，这是总共 $O(n \log n)$ 的，然后对第二维做 Dirichlet 前缀和，这是总共 $O(\sum_{i\le n} (n/i) \log \log (n / i)) = O(n \log n \log\log n)$ 的。

那么整个问题就在 $O(n\log n\log\log n)$ 复杂度内解决。

（猫娘说能 $O(n\log n)$）
