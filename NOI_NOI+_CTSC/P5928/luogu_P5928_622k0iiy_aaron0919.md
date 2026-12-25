你知道的，我不会正解。

考虑模拟退火，每次 $O(N)$ 计算得分，如果不能覆盖到所有点就设为正无穷。

然后你就会跟第九个点大战，所以讲一讲如何更好地凹。

首先可以用 `unsigned __int128` 来判断，提前 $O(nm)$ 预处理出来每个半平面可覆盖的点集。

其次可以每一个温度连续跑 $128$ 次，更连贯。

最后可以卡时限退，实测卡 $0.9s$ 退就可以轻松过掉第九个点。

可见优化很有效。

:::info[Code]

非常稳，不用 RP 也能过。

```cpp
// need O2
#include <bits/stdc++.h>
using namespace std;
using exll = unsigned __int128;

const int N = 128;
const int INF = 1e9;
int n, m;
exll g[N], full;
int a[N], b[N], c[N], w[N], vis[N];

mt19937_64 rnd(1);
#define uniform() (double(rnd()) / rnd.max())

inline int eval()
{
    exll s = 0;
    int sum = 0;
    for (int i = 0; i < n; ++i)
    {
        if (vis[i])
        {
            s |= g[i], sum += w[i];
        }
    }
    if (s == full)
    {
        return sum;
    }
    else
    {
        return INF;
    }
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;
    full = (m == 128 ? (exll(-1)) : ((exll(1) << m) - 1));
    for (int i = 0; i < n; ++i)
    {
        cin >> a[i] >> b[i] >> c[i] >> w[i];
    }
    for (int j = 0; j < m; ++j)
    {
        long long x, y;
        cin >> x >> y;
        for (int i = 0; i < n; ++i)
        {
            if (a[i] * x + b[i] * y <= c[i])
            {
                g[i] |= (exll(1) << j);
            }
        }
    }
    for (int i = 0; i < n; ++i)
    {
        vis[i] = rnd() & 1;
    }
    int cur = eval();
    int ans = cur;
    double T = 2333, Tmin = 1e-3, alpha = 0.9996;
    const int lim = 0.9 * CLOCKS_PER_SEC;
    for (int Tc = 1; clock() * (Tc + 2.) / Tc < lim; ++Tc)
    {
        for (int step = 0; step < 128; ++step)
        {
            int i = rnd() % n;
            vis[i] ^= 1;
            int nxt = eval();
            int diff = nxt - cur;
            if (diff < 0 || exp(-diff / T) > uniform())
            {
                cur = nxt;
            }
            else
            {
                vis[i] ^= 1;
            }
        }
        if (cur < ans)
        {
            ans = cur;
        }
        T *= alpha;
        if (T < Tmin)
        {
            T = 2333;
        }
    }
    cout << ans << '\n';
}
```
:::
