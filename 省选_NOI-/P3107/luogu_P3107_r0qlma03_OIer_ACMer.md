# 题目解析：

本题，很明显是一道数位动态规划，所以，我们首先从前缀和求答案来思考这道题，毕竟用前缀和可以利用数位动态规划的记忆化搜索来省去很多时间。

我们定义一个数 $k$，使得**它组成的数**满足题目~~严苛~~的条件，接着，我们求 $1$ 到 $x$ 有多少个数满足 $k$ 出现的次数多于一半，因此我们将第一个深度优先搜索函数中的变量分别定义为填到了第 $x$ 位，$k$ 这个数出现了 $t$ 次，当前是否达到最大值，也就是当前数位的最大值，毕竟枚举是有范围的。之后，我们枚举每次 $x$ 该填哪一个数字，枚举即可。

不过，当我们遇到 $1122$ 这种数字时，我们在枚举 $1$ 和 $2$ 时都算到了他们，那么我们还需要再设一个深度优先搜索函数，表示我们目前在第 $x$ 位，其中这一位要么是 $k1$，要么是 $k2$，其中 $k1$ 出现了 $t1$ 次，$k2$ 有 $t2$ 次，之后我们在计算答案 $ans$ 变量时直接通过是填 $k1$ 还是 $k2$ 即可。

最后，还要注意一点，这道题会**不能有前导 $0$ 出现**，所以，我们要在两个搜索开始前就枚举第一个数，毕竟第一个数只有从 $1$ 到 $9$。

# 代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int dp[51][51][10], d[51], tot;
int dfs1(int x, int k, int t, bool top, int vd)
{
    if (x > tot)
    {
        return t >= (vd + 1) / 2;
    }
    // assert(x <= 20);
    if (~dp[x][t][top])
    {
        return dp[x][t][top];
    }
    int ret = 0, mx = top ? d[x] : 9;
    for (int i = 0; i <= mx; i++)
    {
        ret += dfs1(x + 1, k, (i == k) + t, top && i == mx, vd);
    }
    // cout << "ret=" << ret << endl;
    return dp[x][t][top] = ret;
}
int g[51][51][51][10];
int dfs2(int x, int k1, int k2, int t1, int t2, bool top)
{
    if (x > tot)
    {
        return t1 == t2;
    }
    if (~g[x][t1][t2][top])
    {
        return g[x][t1][t2][top];
    }
    int ans = 0;
    if (!top)
    {
        ans += dfs2(x + 1, k1, k2, t1 + 1, t2, false);
        ans += dfs2(x + 1, k1, k2, t1, t2 + 1, false);
        // cout << "ans2=" << ans << endl;
        return g[x][t1][t2][top] = ans;
    }
    else
    {
        // cout << g[x][t1][t2][top] << endl << endl << endl;
        if (d[x] < k1)
        {
            return g[x][t1][t2][top] = 0;
        }
        if (k1 <= d[x] && d[x] < k2)
        {
            return g[x][t1][t2][top] = dfs2(x + 1, k1, k2, t1 + 1, t2, k1 == d[x]);
        }
        if (k2 <= d[x])
        {
            ans += dfs2(x + 1, k1, k2, t1 + 1, t2, k1 == d[x]);
            ans += dfs2(x + 1, k1, k2, t1, t2 + 1, k2 == d[x]);
            // cout << "ans3=" << ans << endl;
            return g[x][t1][t2][top] = ans;
        }
    }
}

int calc(int x)
{
    if (x == 1e18)
    {
        return calc(x - 1) + 1;
    }
    int t = x;
    tot = 0;
    while (t)
    {
        d[++tot] = t % 10;
        t /= 10;
    }
    reverse(d + 1, d + 1 + tot);
    int ans = 0;
    for (int i = 1; i <= tot; i++)
    {
        for (int k = 0; k <= 9; k++)
        {
            for (int j = 1; j <= 9; j++)
            {
                if (i == 1 && j > d[1])
                {
                    break;
                }
                memset(dp, -1, sizeof dp);
                int tmp = dfs1(i + 1, k, j == k, i == 1 && j == d[1], tot - i + 1);
                ans += tmp;
                // cout << "ans4=" << ans << endl;
            }
        }
    }
    for (int i = 1; i <= tot; i++)
    {
        if ((tot - i + 1) % 2)
        {
            continue;
        }
        for (int k1 = 0; k1 <= 9; k1++)
        {
            for (int k2 = k1 + 1; k2 <= 9; k2++)
            {
                if (i != 1)
                {
                    memset(g, -1, sizeof g);
                    if (k1)
                    {
                        ans -= dfs2(i + 1, k1, k2, 1, 0, false);
                    }
                    memset(g, -1, sizeof g);
                    if (k2)
                    {
                        ans -= dfs2(i + 1, k1, k2, 0, 1, false);
                    }
                    // cout << "ansgg=" << ans << endl;
                    continue;
                }
                if (d[1] < k1)
                {
                    break;
                }
                if (k1 <= d[1] && d[1] < k2)
                {
                    memset(g, -1, sizeof g);
                    if (k1)
                    {
                        ans -= dfs2(i + 1, k1, k2, 1, 0, d[1] == k1);
                    }
                }
                if (k2 <= d[1])
                {
                    memset(g, -1, sizeof g);
                    if (k1)
                    {
                        ans -= dfs2(i + 1, k1, k2, 1, 0, d[1] == k1);
                    }
                    memset(g, -1, sizeof g);
                    if (k2)
                    {
                        ans -= dfs2(i + 1, k1, k2, 0, 1, d[1] == k2);
                    }
                }
            }
        }
    }
    return ans;
}
signed main()
{
    int l, r;
    cin >> l >> r;
    cout << calc(r) - calc(l - 1) << endl;
    return 0;
}
```
