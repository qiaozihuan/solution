不妨假设 $x \lt y$。有两种情况：

- $x, y$ 都在原树左链上，此时 $x, y$ 都是前缀最大值，方案数 $n! \times \frac{1}{x} \times \frac{1}{y}$；
- 否则枚举 $x, y$ 的第一个左父节点 $i$，则 $i$ 是 $[i, y]$ 的最大值，$x, y$ 是 $(i, y]$ 的前缀最大值，方案数 $n! \times \frac{1}{y - i + 1} \times \frac{1}{x - i} \times \frac{1}{y - i}$。

对于第二种情况，发现枚举 $x - i$ 会好看很多：

$$
\begin{aligned}
\sum_{i = 1}^{x - 1} \frac{1}{y - i + 1} \times \frac{1}{x - i} \times \frac{1}{y - i} &=  \sum_{i=1}^{x - 1} \frac{1}{i(i + (y - x))(i + (y - x + 1))}\\
&= \sum_{i=1}^{x - 1} \frac{1}{i(i + y - x)} - \frac{1}{i(i - (y - x + 1))}\\
&= \left(\frac{1}{y-x}\sum_{i=1}^{x - 1} \frac{1}{i} - \frac{1}{i + y - x}\right) - \left(\frac{1}{y - x + 1}\sum_{i=1}^{x - 1} \frac{1}{i} - \frac{1}{i + y - x + 1}\right)
\end{aligned}
$$

发现只需要预处理 $\frac{1}{x}$ 的前缀和即可。

:::success[[Code](https://www.luogu.com.cn/record/281768215)]{open}
```cpp
#include <iostream>
using namespace std;

#define MAXN 5000006

using ll = long long;

int MOD;

ll fac[MAXN], inv[MAXN], si[MAXN];

ll solve(int n, int x, int y)
{
    if (x == y)
    {
        return fac[n];
    }
    if (x > y)
    {
        swap(x, y);
    }
    ll res = inv[x] * inv[y] % MOD;
    res = (res + (si[x - 1] + si[y - x] + MOD - si[y - 1]) * inv[y - x]) % MOD;
    res = (res + (si[y] + 2 * MOD - si[y - x + 1] - si[x - 1]) * inv[y - x + 1]) % MOD;
    return res * fac[n] % MOD;
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    int t;
    cin >> t >> MOD;
    fac[0] = fac[1] = inv[1] = si[1] = 1;
    for (int i = 2; i < MAXN; i++)
    {
        fac[i] = fac[i - 1] * i % MOD;
        inv[i] = (MOD - MOD / i) * inv[MOD % i] % MOD;
        si[i] = (si[i - 1] + inv[i]) % MOD;
    }
    while (t--)
    {
        int n, x, y;
        cin >> n >> x >> y;
        cout << solve(n, x, y) << '\n';
    }
    return 0;
}

```

:::
