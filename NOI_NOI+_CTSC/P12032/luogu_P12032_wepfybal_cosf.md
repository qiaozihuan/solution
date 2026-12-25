观察性质题。

经过打表/猜结论可以得出，合法的序列 $a$ 一定由若干段拼接而成，每一段的第一个为最大值（设为 $x$），后面的每个数都是 $x$ 或 $x - 1$。

因此可以 dp。设 $\mathit{dp}_{i, 0/1}$ 表示处理到前 $c_i$ 个位置，当前段的最大值是 $v_i + 0/1$ 的方案数。初始值为 $\mathit{dp}_{1, 0} = 1$。

考虑转移，这里一共有四种转移：

- $c_{i + 1}$ 不是一个新段的开始。此时可以理解为，中间的 $c_{i + 1} - c_i - 1$ 个数（设为 $m$）一共出现了若干个新段，并且最大值变大了 $x$（这里要看是从什么转移到什么，具体看代码）。我们枚举新段的个数 $j$，就很容易得到转移：
  $$
  \mathit{dp}_{i + 1, 0/1} \gets \mathit{dp}_{i, 0/1} \times \sum_{j=1}^{\min(m, x)} \binom{m}{j} \binom{x - 1}{j - 1} 2^{m - j}
  $$
  含义为，先选出 $j$ 个新段的位置，然后分配最大值，剩余的位置可以选段头或段头 $-1$。
- $c_{i + 1}$ 是一个新段的开始。和上面类似，相当于强制选定 $c_{i + 1}$ 为一个段头：
  $$
  \mathit{dp}_{i + 1, 0} \gets \mathit{dp}'_{i, 0/1} \times \sum_{i=1}^{\min(m + 1, x)} \binom{m}{i - 1} \binom{x - 1}{i - 1}2^{n - i + 1}
  $$
- $c_{i} + 1$ 到 $c_{i + 1}$ 之间没有新的段，方案数显然为 $2^{c_{i + 1} - c_i}$。
- 还有一种非法的情况，就是最大值变小了，方案数为 $0$。

可以发现上面两个比较复杂的转移式都可以 $O(m)$ 算出。由于 $\sum m = n - 1$，所以复杂度正确。

```cpp
#include <iostream>
using namespace std;

#define MAXN 5000006
#define MOD 1000000007ll
#define I2 500000004ll

using ll = long long;

ll qpow(ll b, ll p)
{
    ll r = 1;
    while (p)
    {
        if (p & 1)
        {
            r = r * b % MOD;
        }
        b = b * b % MOD;
        p >>= 1;
    }
    return r;
}

ll fac[MAXN], inf[MAXN];

ll C(int n, int m)
{
    return fac[n] * inf[n - m] % MOD * inf[m] % MOD;
}

int n, q;

ll calc(int n, ll x) // 第一种转移
{
    if (x == 0) // 第三、四种特判
    {
        return qpow(2, n);
    }
    if (x < 0)
    {
        return 0;
    }
    ll res = 0, p2 = qpow(2, n), mx = 1;
    int m = min(n, (int)x);
    for (int i = 1; i <= m; i++)
    {
        p2 = p2 * I2 % MOD;
        res += C(n, i) * mx % MOD * inf[i - 1] % MOD * p2 % MOD;
        if (res >= MOD)
        {
            res -= MOD;
        }
        (mx *= (x - i)) %= MOD;
    }
    return res;
}

ll calc2(int n, ll x) // 第二种转移
{
    if (x <= 0) // 第四种特判
    {
        return 0;
    }
    ll res = 0, p2 = qpow(2, n), mx = 1;
    int m = min(n, (int)x - 1);
    for (int i = 0; i <= m; i++)
    {
        res += C(n, i) * mx % MOD * inf[i] % MOD * p2 % MOD;
        if (res >= MOD)
        {
            res -= MOD;
        }
        p2 = p2 * I2 % MOD;
        (mx *= (x - i - 1)) %= MOD;
    }
    return res;
}

ll u, v, a, p;

int main()
{
    cin >> n >> q;
    fac[0] = 1;
    for (int i = 1; i <= n; i++)
    {
        fac[i] = fac[i - 1] * i % MOD;
    }
    inf[n] = qpow(fac[n], MOD - 2);
    for (int i = n; i; i--)
    {
        inf[i - 1] = inf[i] * i % MOD;
    }
    cin >> p >> a;
    u = 1, v = 0;
    for (int i = 2; i <= q; i++)
    {
        ll np, na;
        cin >> np >> na;
        ll nu = ((u * calc(np - p - 1, na - a) + v * calc(np - p - 1, na - a - 1)) % MOD + (u * calc2(np - p - 1, na - a) + v * calc2(np - p - 1, na - a - 1)) % MOD) % MOD;
        ll nv = (u * calc(np - p - 1, na - a + 1) + v * calc(np - p - 1, na - a)) % MOD;
        u = nu;
        v = nv;
        p = np;
        a = na;
    }
    cout << (u + v) % MOD << '\n';
    return 0;
}

```
