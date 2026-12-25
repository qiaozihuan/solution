设 $a_i$ 表示第 $i$ 天的流量。

首先 $a_i$ 必须有 $2D$ 的周期，因此可以假设 $N = 2D$。

对于一个人，如果其选择了 $d' \lt D$，那么 $D$ 是他放水规律的一个周期。因此无论他是从哪一天开始防水，他都无法改变 $a_{i + D} - a_i$ 的值。因此 $a_{i + D} - a_i$ 的差值仅可能由选择了 $D$ 的人造成。

考虑倒过来，将选择了 $D$ 的人都撤回。设 $b_i = a_{i + D} - a_i$。可以发现一个人能造成的影响为以下三种之一：

- 令全体 $b_i$ 加一；
- 令全体 $b_i$ 减一；
- 设一个值 $j \in [0, D)$，让 $b_{0, \dots, j}$ 加一，让 $b_{j + 1, \dots, D - 1}$ 减一。

可以发现三种人均不会改变 $b$ 中相邻两项的差值的奇偶性，因此若有 $b_i$ 奇偶性不同，可以直接结束。

前面两种人不能调整相对大小，因此我们要先用第三种人将所有 $b_i$ 调到相等，再用前两种操作调到 $0$。

发现选择不同 $j$ 的第三种人是独立的。即我们需要恰好 $\frac 12(b_j - b_{j + 1})$ 个选择了 $j$ 的第三种人。他们造成的影响可以用前缀和线性算出。如果这些人使得某天流量为负，那也要直接结束。

前两种人的操作一定合法。

然后就递归到了规模为 $\frac{1}{2}D$ 的子问题。复杂度 $T(D) = T(\frac{D}{2}) + O(D) = O(D)$。

:::success[[Code](https://www.luogu.com.cn/record/283202394)]{open}

```cpp
#include <iostream>
using namespace std;

#define MAXN 200005

int n, d;

int a[MAXN], b[MAXN], c[MAXN];

void solve()
{
    cin >> n >> d;
    for (int i = 0; i < n; i++)
    {
        cin >> a[i];
    }
    for (int i = 2 * d; i < n; i++)
    {
        if (a[i] != a[i % (2 * d)])
        {
            cout << "CHEATERS!\n";
            return;
        }
    }
    int res = 0;
    for (n = 2 * d; d; d >>= 1, n >>= 1)
    {
        for (int i = 0; i < d; i++)
        {
            b[i] = a[i + d] - a[i];
        }
        for (int i = 0; i < n; i++)
        {
            c[i] = 0;
        }
        for (int i = 0; i < d - 1; i++)
        {
            if ((b[i] - b[i + 1]) & 1)
            {
                cout << "CHEATERS!\n";
                return;
            }
            int dif = (b[i] - b[i + 1]) >> 1;
            if (dif > 0)
            {
                res += dif;
                c[i + 1] += dif;
                c[i + d + 1] -= dif;
            }
            else
            {
                res += -dif;
                c[0] += -dif;
                c[i + 1] -= -dif;
                c[i + d + 1] += -dif;
            }
        }
        for (int i = 0; i < n; i++)
        {
            if ((a[i] -= c[i]) < 0)
            {
                cout << "CHEATERS!\n";
                return;
            }
            c[i + 1] += c[i];
        }
        if (a[0] < a[d])
        {
            res += a[d] - a[0];
        }
        else if (a[0] > a[d])
        {
            res += a[0] - a[d];
            for (int i = 0; i < d; i++)
            {
                a[i] = a[i + d];
            }
        }
    }
    cout << res << '\n';
}

int main()
{
    int t;
    cin >> t;
    for (int i = 1; i <= t; i++)
    {
        cout << "Case #" << i << ": ";
        solve();
    }
    return 0;
}
```

:::
