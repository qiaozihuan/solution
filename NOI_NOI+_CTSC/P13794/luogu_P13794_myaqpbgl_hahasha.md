先考虑一个 $O(4^n \textsf{poly}(nm))$ 的做法。

将期望乘上 $m$ 变成所有情况的和，然后考虑 dp。设 $f_{S, T}$ 表示已经猜了的集合为 $S$，结果为 $T$（即只考虑 $S_i \cap S = T$ 的那些线路），还需要多少步才能区分所有的线路。

对于每一对 $S, T$，我们计算 $c_{S, T}$ 表示符合 $S_i \cap S = T$ 的线路有多少个，则我们很容易列出 $f$ 的转移式：

$$
f_{S, T} = \begin{cases}
0 & c_{S, T} \le 1\\
\min_k c_{S, T} + f_{S + \{k\}, T} + f_{S + \{k\}, T + \{k\}} & c_{S, T} \gt 1\\
\end{cases}
$$

所求即 $\frac{1}{m} \times f_{\varnothing, \varnothing}$。很容易做到 $O(4^n \textsf{poly}(nm))$。

---

考虑优化，显然 $T \subseteq S$，所以状态数只有 $O(3^n)$ 个，也就是可以做到 $O(3^n\textsf{poly}(nm))$，但仍然无法通过。

注意到，在上述的做法中，我们暗含了 $T \subseteq S$ 的条件。但是，如果将条件定义为 $S_i \cap S = T \cap S$ 会有什么改变呢？

因为我们只关心 $c_{S, T} \gt 0$ 的 $S, T$，所以必然存在这么一个 $S_i$ 满足 $S_i \cap S = T \cap S$，因此我们可以令 $T = S_i$。这样一来，$T$ 就只有 $m$ 种取值了。

也就是有了 $O(2^n\textsf{poly}(nm))$ 的做法。

```cpp
#include <iostream>
#include <iomanip>
#include <cstring>
#include <vector>
using namespace std;

#define MAXN 20
#define MAXM 55
#define MAXS 300005

int dp[MAXS][MAXM];

int n, m;

int a[MAXM];

int main()
{
    cin >> n >> m;
    for (int i = 1; i <= m; i++)
    {
        int k;
        cin >> k;
        while (k--)
        {
            int u;
            cin >> u;
            a[i] |= (1 << u);
        }
        for (int j = 1; j < i; j++)
        {
            if (a[i] == a[j])
            {
                cout << "not possible\n";
                return 0;
            }
        }
    }
    memset(dp, 0x3f, sizeof(dp));
    for (int s = (1 << n) - 1; ~s; s--)
    {
        for (int i = 1; i <= m; i++)
        {
            vector<int> e(n, 0);
            int c = 1;
            for (int j = 1; j <= m; j++)
            {
                if ((i != j) && ((s & a[i]) == (s & a[j])))
                {
                    c++;
                    for (int k = 0; k < n; k++)
                    {
                        if ((a[i] & (1 << k)) != (a[j] & (1 << k)))
                        {
                            e[k] = j;
                        }
                    }
                }
            }
            if (c == 1)
            {
                dp[s][i] = 0;
            }
            for (int k = 0; k < n; k++)
            {
                if (e[k])
                {
                    dp[s][i] = min(dp[s][i], c + dp[s | (1 << k)][i] + dp[s | (1 << k)][e[k]]);
                }
            }
        }
    }
    cout << fixed << setprecision(5) << 1.0l * dp[0][1] / m << '\n';
    return 0;
}
```
