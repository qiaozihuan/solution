$K = 3000$，$n = 100$，可以压 $n$ 个小于 $2^{30}$ 的数字。

对于 $n$ 对键值，我们可以**拉格朗日插值**得到一个最高次数为 $n - 1$ 的多项式。

注意到值域范围 $10^9$，于是**拉格朗日插值**时可以对 $10^9 + 7$ 取模（当然可以是其它大于 $10^9$ 小于 $2^{30}$ 的质数），便不怕溢出问题。

假如我们能知道 $P(x) = w_{0} + w_{1} x + w_{2} x^{2} + \dots + w_{n - 1} x^{n - 1}$，

我们就能在 $\Theta(Qn)$ 时间内解决**解码操作**。

对于拉格朗日插值，我们可得 $\displaystyle{f(X) = \sum_{u = 1}^{n} y_{u} \prod_{i \neq	u}\frac{X - x_{i}}{x_{u} - x_{i}}}$，其中 $(x_{u}, y_{u})$ 是一对键值。

考虑怎么将此式子转化成多项式形式。

对于每个 $u$：

$$\displaystyle{y_{u} \prod_{i \neq	u}\frac{X - x_{i}}{x_{u} - x_{i}} = y_{u} \prod_{i \neq u} \frac{1}{x_{u} - x_{i}} \prod_{i \neq u}(X - x_{i})}$$

求 $X^k$ 的系数相当于求 $\displaystyle{\prod_{i \neq u}(X - x_{i})}$ 的 $X^k$ 的系数，然后乘上 $\displaystyle{y_{u} \prod_{i \neq u} \frac{1}{x_{u} - x_{i}}}$。

求 $\displaystyle{\prod_{i \neq u}(X - x_{i})}$ 的 $X^k$ 的系数直接做个背包就行。

将每个 $u$ 的 $X^k$ 系数累加得到 $w_{k}$。

**编码操作**时间复杂度 $\Theta(n^2(\log{mod} + n))$，其中 $mod$ 为大于 $10^9$ 小于 $2^{30}$ 的质数。

具体见代码：

```cpp
void solve1()
{
    read(n);
    for (register int i = 1; i <= n; ++ i)
    {
        read(X[i]), read(Y[i]);
    }
    int res, t;
    for (register int u = 1; u <= n; ++ u)
    {
        res = f[0][0] = 1;
        for (register int i = 1; i <= n; ++ i)
        {
            if (u == i)
            {
                for (register int j = 0; j < n; ++ j)
                {
                    f[i][j] = f[i - 1][j];
                }
                continue;
            }
            res = 1ll * res * qmi(Mod_del(X[u], X[i]), mod - 2) % mod;
            t = Mod_del(0, X[i]);
            f[i][0] = 1ll * f[i - 1][0] * t % mod;
            for (register int j = 1; j < n; ++ j)
            {
                f[i][j] = 0;
                f[i][j] = Mod_add(f[i][j], 1ll * f[i - 1][j] * t % mod);
                f[i][j] = Mod_add(f[i][j], f[i - 1][j - 1]);
            }
        }
        for (register int i = 0; i < n; ++ i) w[i] = Mod_add(w[i], 1ll * f[n][i] * Y[u] % mod * res % mod);
    }
    printf("%d\n", n * 30);
    for (register int u = n - 1; u >= 0; -- u)
    {
        for (register int i = 29; i >= 0; -- i)
        {
            printf("%d", ((w[u] >> i) & 1));
        }
    }
    puts("");
}

void solve2()
{
    int t, ans, res;
    read(n), read(m), read(t);
    char c;
    for (register int u = n - 1; u >= 0; -- u)
    {
        w[u] = 0;
        for (register int i = 0; i < 30; ++ i)
        {
            readc(c);
            w[u] <<= 1;
            w[u] |= (c - '0');
        }
    }
    while (m -- )
    {
        read(t), ans = 0, res = 1;
        for (register int u = 0; u < n; ++ u)
        {
            ans = Mod_add(ans, 1ll * res * w[u] % mod);
            res = 1ll * res * t % mod;
        }
        printf("%d\n", ans);
    }
}
```
