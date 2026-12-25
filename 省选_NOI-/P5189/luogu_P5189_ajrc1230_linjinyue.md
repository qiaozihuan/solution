## 题目大意
给定一排不同颜色的弹珠，当存在**大于等于 $K$ 个连续同色弹珠**时会自动消除，消除后左右两段拼接，可触发连锁消除。
可以在任意位置插入任意颜色的弹珠，求**将整排弹珠全部消除所需的最少插入数量**。

## 解题思路
普通二维区间 DP 无法处理消除后左右同色弹珠拼接、连锁消除的问题，因此采用**三维区间 DP**。

### 状态定义
$dp[i][j][k]$：消除区间 $[i,j]$，且区间左侧已有 $k$ 个与 $c[i]$ 颜色相同的弹珠时，所需的最少插入数量。
由于连续 $K$ 个即可消除，因此 $k$ 只需记录到 $K-1$，更大的数值无意义。

### 边界条件
对于单个弹珠 $i$，左侧已有 $k$ 个同色弹珠，需要插入的数量为补齐到 $K-1$ 个：
$$dp[i][i][k]=\max(0,K-1-k)$$

### 状态转移
1. 直接补齐消除第 $i$ 个弹珠
将第 $i$ 个弹珠单独补齐消除，剩余区间 $[i+1,j]$ 独立处理：
$$dp[i][j][k]=dp[i+1][j][0]+\max(0,K-1-k)$$

2. 寻找区间内同色弹珠，合并触发连锁消除
若存在位置 $m\ (i<m\le j)$ 满足 $c[m]=c[i]$，则先消除中间区间 $[i+1,m-1]$，让左右同色拼接，再合并处理：
$$dp[i][j][k]=\min\left(dp[i][j][k],\ dp[i+1][m-1][0]+dp[m][j][\min(k+1,K-1)]\right)$$

### 最终答案
初始状态下区间左侧没有额外弹珠，答案为：
$$ans=dp[1][n][0]$$

## 代码实现
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
using namespace std;

const int MAXN = 105;
const int INF = 0x3f3f3f3f;

int n, K;
int c[MAXN];
int dp[MAXN][MAXN][6];

int main()
{
    cin >> n >> K;
    for(int i = 1; i <= n; i++)
        cin >> c[i];
    memset(dp, 0x3f, sizeof(dp));

    for(int i = 1; i <= n; i++)
        for(int k = 0; k <= K; k++)
            dp[i][i][k] = max(0, K - 1 - k);

    for(int len = 2; len <= n; len++)
    {
        for(int i = 1; i + len - 1 <= n; i++)
        {
            int j = i + len - 1;
            for(int k = 0; k < K; k++)
            {
                dp[i][j][k] = dp[i+1][j][0] + max(0, K - 1 - k);
                for(int m = i + 1; m <= j; m++)
                {
                    if(c[m] == c[i])
                    {
                        dp[i][j][k] = min(dp[i][j][k],
                            dp[i+1][m-1][0] + dp[m][j][min(k+1, K-1)]);
                    }
                }
            }
        }
    }
    cout << dp[1][n][0] << endl;
    return 0;
}
