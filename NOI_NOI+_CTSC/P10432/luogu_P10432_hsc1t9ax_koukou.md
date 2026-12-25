比较难的 DP 都是看状态设计，一般状态转移方程是容易的。参考了一下题解。

考虑这个状态怎么设，首先有个必要的就是当前的接口个数。接着你发现我们不知道要用哪些点需要处理，哪些点需要抬升高度，所以有个很直接的就是设 $dp_{i,j,k}$ 表示当前处理高度 $\le i$ 的点，有 $j$ 个接口，有 $k$ 个点需要把高度从 $i$ 抬升到高度 $i+1$。

那状态转移是比较简单的，根据题目的两种操作转移（设 $cnt_i$ 表示高度为 $i$ 的点的个数）：
- 提升海拔：因为当前有 $k$ 个点需要提升海拔，考虑第 $i+1$ 层有多少个点需要提升海拔，显然是 $\max(cnt_{i+1}+k-j,0)$ 个，每个有 $K$ 的代价，即 $dp_{i+1,j,\max(cnt_{i+1}+k-j,0)}\gets dp_{i,j,k}+K\times\max(cnt_{i+1}+k-j,0)$。
- 建造连接设施：显然每一高度都只需要建立一个连接设施，那么每次都选择代价最小的那一个建立，于是有 $dp_{i,j+1,k}\gets dp_{i,j,k}+$ 所有高度 $\le i$ 的 $c$ 的最小值。

把该预处理的预处理出来时间复杂度为 $O(Hn^2)$，但是我们发现本质不同的 $H$ 只有 $O(n)$ 个，用一个类似离散化的方式即可。具体的，考虑一个高度的贡献只有 $i,i+1,i+2,\dots,i+cnt_i-1$，直接保留相对差即可。

参考了题解的实现。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 3e2 + 5;
const ll inf = 0x3f3f3f3f3f3f3f3fll;
int n, cnt[N];
vector<ll> lsh;
ll K, minc[N], dp[N][N][N];
struct node
{
    ll h, c;
}a[N];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0); 
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> K;
    for(int i = 1; i <= n; i++) cin >> a[i].h >> a[i].c, lsh.push_back(a[i].h);
    sort(lsh.begin(), lsh.end());
    memset(minc, inf, sizeof(minc));
    ll len = lsh.size();
    for(int i = 1; i < len; i++) lsh[i] = max(lsh[i - 1] + 1, lsh[i]);
    for(int i = 1; i <= n; i++) a[i].h = lower_bound(lsh.begin(), lsh.end(), a[i].h) - lsh.begin() + 1, cnt[a[i].h]++, minc[a[i].h] = min(minc[a[i].h], a[i].c);
    for(int i = 1; i <= n; i++) minc[i] = min(minc[i], minc[i - 1]);
    memset(dp, inf, sizeof(dp));
    dp[0][1][0] = 0;
    for(int i = 0; i < n; i++)
    {
        for(int j = 1; j <= n; j++)
        {
            for(int k = 0; k <= n; k++)
            {
                if(dp[i][j][k] == inf) continue;
                dp[i + 1][j][max(0, cnt[i + 1] + k - j)] = min(dp[i + 1][j][max(0, cnt[i + 1] + k - j)], dp[i][j][k] + K * max(0 , cnt[i + 1] + k - j)), dp[i][j + 1][k] = min(dp[i][j + 1][k], dp[i][j][k] + minc[i]);
            }
        }
    }
    ll ans = inf;
    for(int i = 1; i <= n; i++) ans = min(ans, dp[n][i][0]);
    cout << ans;
    return 0;
}
```
:::
