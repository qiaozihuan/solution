很好的容斥练习题。

# 题意分析

给定一张图，共 $q$ 个询问，求从 $x$ 到 $y$ 路径长度恰好为 $z$ 的路径方案数，要求**只能经过一次 $x$ 和 $y$**，其他点可以经过多次。

# 思路分析

看到 $n$ 和 $m$ 的数据范围较小，很快能够想到应该预处理出一个数组 $ans_{i, j, k}$ 表示**从 $i$ 到 $j$ 走恰好 $k$ 步且起点终点不重复走**的方案数，实现 $O(1)$ 回答。

我们先考虑状态 $dp_{i, j, k}$ 表示**从 $i$ 到 $j$ 走恰好 $k$ 步**的方案数不考虑起点终点是否重复走。很容易推出：
$$
dp_{i, j, k} = \sum_{e_{l, j} = 1} dp_{i, l, k-1}
$$

还是比较难推出最终答案。因此，设状态 $f_{i, j, k}$ 表示**从 $i$ 到 $j$ 走恰好 $k$ 步且起点不重复走**的方案数。我们可以进行容斥，计算不合法的方案数，即枚举起点自己绕了多少步，乘上后面走的方案数，即：
$$
f_{i, j, k} = dp_{i, j, k} - \sum_{l < k} dp_{i, i, l} \times f_{i, j, k - l}
$$

如果直接用 $dp$ 和 $f$ 进行容斥，可能会遗漏，还要处理一个 $g_{i, j, k}$ 表示**从 $i$ 点开始走 $k$ 步不经过 $j$ 点的方案数**。转移思路和上面很想，都是容斥：
$$
g_{i, j, k} = dp_{i, i, k} - \sum_{l < k} dp_{i, j, l} \times f_{j, i, k - l}
$$

这里注意下标，容易出错。

那么答案就很显而易见了：
$$
ans_{i, j, k} = f_{i, j, k} - \sum_{l < k} ans_{i, j, l} \times g_{j, i, k - l}
$$

::::success[AC CODE]
```cpp
#include<iostream>
using namespace std;
const int N = 105, M = 55;
using ll = long long;
bool e[N][N];
ll n, m, mod;
ll dp[N][N][M], f[N][N][M], g[N][N][M], ans[N][N][M];
int main()
{
    int i, j, k, l, x, y, z, q, d = 50;
    cin >> n >> m >> mod;
    for(i = 1; i <= m; i++)
    {
        cin >> x >> y;
        e[x][y] = 1;
        dp[x][y][1] = (dp[x][y][1] + 1) % mod;
    }
    for(i = 1; i <= n; i++)
        dp[i][i][0] = 1 % mod;
    for(k = 2; k <= d; k++)
    {
        for(i = 1; i <= n; i++)
        {
            for(j = 1; j <= n; j++)
            {
                for(l = 1; l <= n; l++)
                {
                    if(e[l][j])
                        dp[i][j][k] = (dp[i][j][k] + dp[i][l][k-1]) % mod;
                }
            }
        }
    }
    for(k = 1; k <= d; k++)
    {
        for(i = 1; i <= n; i++)
        {
            for(j = 1; j <= n; j++)
            {
                f[i][j][k] = dp[i][j][k];
                for(l = 1; l < k; l++)
                {
                    f[i][j][k] = (f[i][j][k] - f[i][j][k-l] * dp[i][i][l] % mod + mod) % mod;
                }
            }
        }
    }
    for(i = 1; i <= n; i++)
        for(j = 1; j <= n; j++)
            g[i][j][0] = 1 % mod;
    for(k = 1; k <= d; k++)
    {
        for(i = 1; i <= n; i++)
        {
            for(j = 1; j <= n; j++)
            {
                g[i][j][k] = dp[i][i][k];
                for(l = 1; l < k; l++)
                {
                    g[i][j][k] = (g[i][j][k] - dp[i][j][l] * f[j][i][k-l] % mod + mod) % mod;
                }
            }
        }
    }
    for(k = 1; k <= d; k++)
    {
        for(i = 1; i <= n; i++)
        {
            for(j = 1; j <= n; j++)
            {
                ans[i][j][k] = f[i][j][k];
                for(l = 1; l < k; l++)
                {
                    ans[i][j][k] = (ans[i][j][k] - ans[i][j][l] * g[j][i][k-l] % mod + mod) % mod;
                }
            }
        }
    }
    cin >> q;
    while(q--)
    {
        cin >> x >> y >> z;
        cout << ans[x][y][z] << endl;
    }
    return 0;
}
``````
::::
