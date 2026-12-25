# 题目分析
本题的核心是求解 $n$ **维空间中放置 $m$ 个 $n$ 维球体，最多能将空间划分成多少个区域。**
每个区域对应一种唯一的花的属性（01 串），最终答案即为最大区域数。
# 解题思路
**1. 状态定义**
设 $dp[i][j]$ 表示在  $i$ **维空间** 中使用  $j$ **次魔法** 能得到的最多花的种类数。

**2. 递推关系**
- **1 维空间（直线）**：$j$ 个球（线段）最多划分出 $2j$ 个区域，即 $dp[1][j]=2j$。

- **高维空间**：第 $j$ 个球与前 $j−1$ 个球相交，新增的区域数等于 $i−1$ 维空间中 $j−1$ 个球的划分数量。核心递推公式：$dp[i][j]=dp[i][j−1]+dp[i−1][j−1]$。

**3. 边界条件**

- $0$ 次魔法：无论维度多少，只有 $1$ 种花，即 $dp[i][0]=1$。

::::success[AC Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
constexpr int maxn = 15 + 5;   // 最大维度 n ≤ 15
constexpr int maxm = 100 + 10; // 最大魔法次数 m ≤ 100

int dp[maxn][maxm];

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int m, n;
    cin >> m >> n;

    // 初始化 1 维空间
    dp[1][0] = 1;
    for (int i = 1; i <= m; ++i)
    {
        dp[1][i] = i << 1;    // 等价于 2*i
    }

    // 递推计算 2~n 维空间
    for (int i = 2; i <= n; ++i)
    {
        dp[i][0] = 1;
        for (int j = 1; j <= m; ++j)
        {
            dp[i][j] = dp[i][j-1] + dp[i-1][j-1];
        }
    }

    cout << dp[n][m] << endl;
    return 0;
}
```
::::

**AI 使用说明：**
本规范在写作完成后使用 DeepSeek 进行了格式化。
