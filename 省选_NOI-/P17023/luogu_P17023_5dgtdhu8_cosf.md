:::info[这题让我想起了曾经的一个梗图：]

![](https://cdn.luogu.com.cn/upload/image_hosting/0ec8c5jh.png)

当然这个题还是良心很多的。

:::

由于每盏灯都会覆盖 $x_i$，所以我们可以从左往右决策。

先考虑 $t = 1$ 的简单情况。我们只关注当前区间的右端点。设当前最右的灯编号为 $i$，则右端点有三种情况：

- 必须为 $x_i$；
- 必须为 $x_i + s_i$；
- 可以是 $x_i$ 或 $x_i + s_i$。

于是可以用 $f_S$ 表示右端点可能的集合为 $S$ 的方案数（有 $\lvert S \rvert \le 2$）。

考虑转移。经过枚举可得转移式：
$$
\sum_{\substack{x_i - s_i \in S\\x_i \notin S}} f_S \to f_{\{x_i\}}\\
\sum_{\substack{x_i \in S \\ x_i - s_i \notin S}} f_S \to f_{\{x_i + s_i\}}\\
f_{\{x_i - s_i, x_i\}} \to f_{\{x_i,x_i + s_i\}}\\
1 \to f_{\{x_i, x_i + s_i\}}
$$
最后一个表示 $i$ 是第一个路灯。

这里似乎有一个超集比较难处理。于是改设 $g_S = \sum_{S \sube T} f_T$，发现 $g$ 维护起来很容易。于是就将 $t = 1$ 做完了。

在 $t = 2$ 的时候，发现此时有三种不同的右端点取值，对应有 $8$ 种不同的 $S$。其中只有 $6$ 种是可能取到的（空集显然不在考虑范围内）。

对于区间 $x_i = x_{i + 1}, s_i \lt s_{i + 1}$，这 $6$ 种就是 $\{x_i, x_i + s_i, x_i + s_{i + 1}\}$ 中大小 $\le 2$ 的非空子集。可以发现不可能有一个状态可以任意取三种右端点。

转移的式子就是枚举各种情况，就不放了，看代码。代码里使用了两个 `map` 来维护 $g$，复杂度 $O(n\log n)$。

:::success[[Code](https://www.luogu.com.cn/record/283664557)]{open}

```cpp
#include <iostream>
#include <array>
#include <map>
using namespace std;

#define MAXN 100005
#define MOD 1000000007ll

using ll = long long;
using pll = array<ll, 2>;
using tll = array<ll, 3>;

int n;

ll x[MAXN], s[MAXN];

map<ll, ll> m1;
map<pll, ll> m2;

void add(ll &x, ll y)
{
    x = (x + y) % MOD;
}

void sub(ll &x, ll y)
{
    x = (x + MOD - y) % MOD;
}

int main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        cin >> x[i] >> s[i];
    }
    ll res = 0;
    for (int i = 1; i <= n; )
    {
        if (i == n || x[i] != x[i + 1]) // single
        {
            ll c1 = m1[x[i]], c2 = m1[x[i] - s[i]], c3 = m2[{x[i] - s[i], x[i]}];
            sub(c1, c3), sub(c2, c3);
            // 1: x[i] + s[i], 2: x[i]
            ll r1 = c1, r2 = c2, r3 = c3 + 1;
            add(m1[x[i] + s[i]], r1 + r3);
            add(m1[x[i]], r2 + r3);
            add(m2[{x[i], x[i] + s[i]}], r3);
            add(res, r1 + r2 + r3);
            i++;
        }
        else if (s[i] == s[i + 1])
        {
            ll c1 = m1[x[i]], c2 = m1[x[i] - s[i]], c3 = m2[{x[i] - s[i], x[i]}];
            sub(c1, c3), sub(c2, c3);
            // 1: x[i] + s[i], 2: x[i]
            ll r1 = c1 * 2 + c2 + c3 + 1, r2 = c2 * 2, r3 = c3 * 2 + 2;
            add(m1[x[i] + s[i]], r1 + r3);
            add(m1[x[i]], r2 + r3);
            add(m2[{x[i], x[i] + s[i]}], r3);
            add(res, r1 + r2 + r3);
            i += 2;
        }
        else
        {
            if (s[i + 1] < s[i])
            {
                swap(s[i + 1], s[i]);
            }
            ll c1 = m1[x[i]], c2 = m1[x[i] - s[i]], c3 = m2[{x[i] - s[i], x[i]}],
               c4 = m1[x[i] - s[i + 1]], c5 = m2[{x[i] - s[i + 1], x[i]}], c6 = m2[{x[i] - s[i + 1], x[i] - s[i]}];
            sub(c1, c3), sub(c1, c5);
            sub(c2, c3), sub(c2, c6);
            sub(c4, c5), sub(c4, c6);
            // 1: x[i], 2: x[i] + s[i], 4: x[i] + s[i + 1]
            ll r1 = c2 + c4 + c6 * 2, r2 = c1 + c4 + c5 * 2, r3 = 1 + c3,
               r4 = c1 + c2 + c3 * 2, r5 = 1 + c5, r6 = 1 + c6;
            add(m1[x[i]], r1 + r3 + r5);
            add(m1[x[i] + s[i]], r2 + r3 + r6);
            add(m1[x[i] + s[i + 1]], r4 + r5 + r6);
            add(m2[{x[i], x[i] + s[i]}], r3);
            add(m2[{x[i], x[i] + s[i + 1]}], r5);
            add(m2[{x[i] + s[i], x[i] + s[i + 1]}], r6);
            add(res, r1 + r2 + r3 + r4 + r5 + r6);
            i += 2;
        }
    }
    cout << res << '\n';
    return 0;
}
```



:::
