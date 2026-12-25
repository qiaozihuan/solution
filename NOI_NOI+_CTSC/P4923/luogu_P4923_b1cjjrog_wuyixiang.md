[题目传送门](https://www.luogu.com.cn/problem/P4923)

《输入共 $s + m + e + 6$ 行》

其实这题难点是输入，而且要时刻看看变量名是否写重以及你之前定义的一个变量是干什么的。

首先这道题肯定主要就是围绕着两个宝藏点的最短路来走。求最短路用 Floyd 就行了。

然后你发现宝藏数也是小的不正常于是直接上状压。记 $dp_{S,j,l}$ 表示当前已经走到了集合 $S$ 里的所有宝藏，其中最后一个被走到的下标是 $j$，还有 $l$ 次传送到任意点的机会，最少时间。转移的话你先要知道你走的最后一步能奖励的传送次数是多少，记为 $x$，然后你就随便将 $S$ 取出一位变成 $S'$，另外枚举一个数 $o$，从 $dp_{S',o,l - x}$ 或者 $dp_{S',o,l - x + 1}$ 转移即可，其中前者不使用传送次数，后面还要加一个 $o$ 到 $j$ 的最短路。初值先将其他状态赋成极大值，然后 $dp_{0,0,k}$ 设成 $0$，当然这个时候为了方便你需要记录 $0$ 号点（即初始位置）到每个宝藏的最短路是多少。

然后至于其他数组是干吗用的，无非分成两类，要么就是使状态不合法的，要么就是使转移不合法的，按题意模拟就可以了。

复杂度 $\mathcal{O}(n^3 + m^2 \cdot 2^m \cdot (k + w))$，其中 $w$ 是奖励的传送次数之和。

```cpp
#include <iostream>
#include <cstring>
using namespace std;
int n,m,k,s,e,st;
int huo[10],give[100],pos[100],dp[205][205],qian[100];
int tdp[4105][13][13];
int main()
{
    cin >> n >> m >> k;
    cin >> s;
    for(int i = 1,x,y;i <= s;i ++)
    {
        cin >> x;
        while(x --)
        {
            cin >> y;
            huo[i] |= (1 << (y - 1));
        }
    }
    for(int i = 1;i <= s;i ++)cin >> give[i];
    for(int i = 1;i <= m;i ++)cin >> pos[i];
    cin >> e;
    for(int i = 1;i <= n;i ++)
        for(int j = 1;j <= n;j ++)
            if(i != j)dp[i][j] = 1e9;
    for(int i = 1,x,y,z;i <= e;i ++)
    {
        cin >> x >> y >> z;
        dp[x][y] = dp[y][x] = min(dp[x][y],z);
    }
    for(int i = 1,x,y;i <= m;i ++)
    {
        cin >> x;
        while(x --)cin >> y,qian[i] |= (1 << (y - 1));
    }
    cin >> st;
    for(int k = 1;k <= n;k ++)
        for(int i = 1;i <= n;i ++)
            for(int j = 1;j <= n;j ++)dp[i][j] = min(dp[i][j],dp[i][k] + dp[k][j]);
    for(int i = 1;i <= n;i ++)dp[0][i] = dp[i][0] = dp[st][i];
    memset(tdp,0x3f,sizeof(tdp));
    tdp[0][0][k] = 0;
    for(int i = 1;i < (1 << m);i ++)
        for(int j = 1;j <= m;j ++)
        {
            if(((i >> (j - 1)) & 1) == 0)continue ;
            if((i & qian[j]) != qian[j])continue ;
            int mxn = 0,pre = i - (1 << (j - 1));
            for(int l = 1;l <= s;l ++)
                mxn += ((i & huo[l]) == huo[l] && (huo[l] >> (j - 1)) & 1) * give[l];
            for(int o = 0;o <= m;o ++)
            {
                if(o && (((i >> (o - 1)) & 1) == 0 || j == o))continue ;
                if(!o && __builtin_popcount(i) > 1)continue ;
                for(int l = mxn;l <= k + 8;l ++)
                {
                    tdp[i][j][l] = min(tdp[i][j][l],tdp[pre][o][l - mxn] + dp[pos[o]][pos[j]]);
                    tdp[i][j][l] = min(tdp[i][j][l],tdp[pre][o][l - mxn + 1]);
                }
            }
        }
    int ans = 1e9;
    for(int i = 1;i <= m;i ++)
        for(int j = 0;j <= k + 8;j ++)ans = min(ans,tdp[(1 << m) - 1][i][j]);
    cout << ans;
}
```
