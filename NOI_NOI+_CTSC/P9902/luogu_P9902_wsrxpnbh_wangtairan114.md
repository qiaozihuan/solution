[题目传送门](https://www.luogu.com.cn/problem/P9902)


## 思路
最大流等于最小割，因此我们可以考虑将问题转化为将所有点分为两个点集，使得点集间割掉的边权值和最小。

我们考虑状压 dp，其中一位为零表示与源点处于同一点集，为一表示与汇点处于同一点集。我们记 dp 状态 $dp_{i,S}$ 表示点 $i$ 及其以前的 $k$ 个点的状态为 $S$ 的情况下，前缀的最小权值。由于网络流由源点流向汇点，所以只能从零到一转移，不能反过来。

最后统计答案时，选取第 $n$ 个点为一的所有状态下的最小值即可。

时间复杂度 $O(nk2^k)$。

## 代码
```
#include <bits/stdc++.h>
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 10000000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-x))
int n,m,k;
#define int ll
const int N=8e4+5,K=9;
int dp[N][1<<K];
int mp[N][K];
signed main(){
    sc("%d%d%d",&n,&m,&k);
    for (int i=1,x,y,w; i <= m; i++) {
        sc("%lld%lld%lld",&x,&y,&w);
        mp[y][y-x]+=w;
    }
    for (int i=2; i <= n; i++)
        for (int j=0; j < 1<<(k+1); j++)
            dp[i][j]=INF;//初始化为正无穷
    dp[1][0]=0;//当源点状态为0时，初始值为0
    for (int i=1; i < 1<<(k+1); i++)
        dp[1][i]=INF;
    for (int i=2; i <= n; i++) {
        for (int j=0; j < 1<<(k+1); j++) {
            int sum=0;
            for (int l=max(1ll,i-k); l <= i-1; l++) {
                int dis=i-l;//到当前点的距离
                if (((j>>dis)&1)==0&&(j&1)==1)
                    sum+=mp[i][dis];
            }
            dp[i][j]=min(dp[i][j],dp[i-1][j>>1]+sum);//枚举i-1的前第k个点状态
            dp[i][j]=min(dp[i][j],dp[i-1][(j>>1)|(1<<k)]+sum);
        }
    }
    int ans=INF;
    for (int j=0; j < 1<<(k+1); j++) {
        if (j&1)//当 n 号点为 1 时
            ans=min(ans,dp[n][j]);
    }
    cout << ans;
    return 0;
}
```
