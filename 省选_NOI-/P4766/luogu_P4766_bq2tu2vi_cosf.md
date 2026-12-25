## [P4766 Outer Space Invaders](https://www.luogu.com.cn/problem/P4766)

## 思路

看到这道题目，一个显而易见的做法是区间 dp。我们令 $dp_{l, r}$ 表示打掉 $a_i$ 和 $b_i$ **均** 在 $[l, r]$ 之间的所有敌人。根据定义，$dp_{\min{a_i}, \max{b_i}}$ 就是我们想要的。由于 $a_i$ 和 $b_i$ 的范围都太大了，所以我们稍微离散化一下，这样至多只有 $2n$ 个点了。

接下来考虑如何转移。我们枚举断点 $k$，表示要在 $k$ 处发射炮弹。那么我们肯定希望把能打死的敌人全部打死。因为，对于每一个敌人，我们至少要打他一下，所以枚举到 $k$ 的时候我们其实就假设了他是在这个时刻被打死的。

那么，最原始的做法就出来了：

$$
dp_{l, r} = \min_{l \le k \le r}dp_{l, k - 1} + \max_{l \le a_i \le k, k \le b_i \le r}d_i + dp_{k + 1, r}
$$

显然，这个做法是 $O(n^4)$ 的，当然超时。

我们可以发现，集合 $\{i|l \le a_i \le k, k \le b_i \le r\}$ 随着 $k$ 的增大只有两处边界值的元素发生了变化，于是我们可以用 set 来维护它，时间复杂度降到了 $O(n^3\log n)$。但是，仍然无法通过此题。

这个时候，我们考虑换个思路，不枚举 $k$，而是从按 $d$ 大到小的顺序枚举满足 $l \le a_i, b_i \le r$ 的区间 $[a_i, b_i]$，这个区间内若要发炮，必然是发一个半径为 $d_i$ 的，不过前面的区间枚举过的点就跳过。

这复杂度不又回到 $O(n^4)$ 了吗？我们回顾一下 [花神游历各国](https://www.luogu.com.cn/problem/P4145) 里面不用线段树（或树状数组）的玄学算法，那是用了路径压缩，而达到了 $O(n)$ 的复杂度。同样这个算法可以运用到本题，这样复杂度就是 $O(n^3)$ 了。

## 代码

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

#define MAXN 1005
#define MAXD 10005

struct Query
{
    int d, l, r;
} val[MAXN], cur[MAXN];

int dp[MAXN][MAXN];

int vis[MAXD];
int in[MAXN];

int nxt(int i) // 路径压缩
{
    return !vis[in[i]] ? in[i] : in[i] = nxt(in[i]);
}

int main()
{
    int n;
    int cc;
    int t;
    cin >> t;
    while (t--)
    {
        cin >> n;
        for (int i = 0; i <= MAXD; i++)
        {
            vis[i] = 0;
        }
        for (int i = 1; i <= n; i++)
        {
            cin >> val[i].l >> val[i].r >> val[i].d;
            vis[val[i].l] = 1;
            vis[val[i].r] = 1;
        }
        sort(val + 1, val + n + 1, [](Query a, Query b)
             { return a.d > b.d; }); // 排序
        int c = 0;
        for (int i = 1; i <= MAXD; i++)
        {
            if (vis[i])
            {
                vis[i] = ++c;
            }
        }
        for (int i = 1; i <= n; i++) // 离散化
        {
            val[i].l = vis[val[i].l];
            val[i].r = vis[val[i].r];
        }
        for (int i = 1; i <= c; i++)
        {
            dp[i][i] = 0;
            for (int j = i + 1; j <= c; j++)
            {
                dp[i][j] = 0x3fffffff;
            }
        }
        for (int s = 2; s <= c; s++)
        {
            for (int l = 1; l + s - 1 <= c; l++)
            {
                cc = 0;
                int r = l + s - 1;
                for (int i = 1; i <= n; i++)
                {
                    if (l <= val[i].l && val[i].r <= r)
                    {
                        cur[++cc] = val[i];
                    }
                }
                if (!cc)
                {
                    dp[l][r] = 0;
                    continue;
                }
                for (int i = l; i <= r; i++)
                {
                    in[i] = i + 1;
                    vis[i] = 0;
                }
                vis[r + 1] = 0;
                for (int i = 1; i <= cc; i++)
                {
                    int md = cur[i].d;
                    if (!vis[cur[i].l])
                    {
                        dp[l][r] = min(dp[l][r], dp[l][cur[i].l - 1] + md + dp[cur[i].l + 1][r]);
                        vis[cur[i].l] = 1;
                    }
                    for (int k = nxt(cur[i].l); k <= cur[i].r; k = nxt(k))
                    {
                        dp[l][r] = min(dp[l][r], dp[l][k - 1] + md + dp[k + 1][r]);
                        vis[k] = 1;
                    }
                }
            }
        }
        cout << dp[1][c] << endl;
    }
    return 0;
}

```
