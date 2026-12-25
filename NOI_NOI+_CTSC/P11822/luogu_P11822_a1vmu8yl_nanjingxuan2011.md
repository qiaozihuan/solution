## 题意
给出 $n+1$ 个人以及每个人的能力值下标从 $0$ 到 $n$，$v_0$ 的值给定为 $10^{10^{100}}$，我们被要求对于 $k \in [1,n]$ 求最优的 $a$ 序列，$a$ 序列是指满足对于所有的 $0 \le i \le |a|-1$ 都有 $\sum_{j=a_i}^{a_{i+1}-1}v_j > \sum_{j=a_{i+1}}^{a_{i+2}-1}v_j$，$a$ 序列最优是指将 $a$ 序列反转后的字典序最大，答案以 $\sum_{i=0}^{|a|-1} (i \times a_i)$ 表示。


-----


不难注意到要使答案字典序最大只需按位贪心，取最靠右的符合限制的端点即可，直接暴力找显然没有前途，考虑二分查找，以下令 $sum$ 为 $v$ 的前缀和数组，设当前最后一个分割的区间为 $[i,j-1]$ 经过推式子发现我们需要找最大的 $r$ 使得 $sum_{r-1}<sum_{i-1} \times 2 - sum_{j-1}$ 显然可以二分得到。目前时间复杂度为 $O(n^2 \log n)$，接下来优化暴力，发现对状态根号分治后记忆化搜索为时间复杂度 $O(n \sqrt n \log n)$，设阈值为 $B$，记忆化部分状态数 $n \times B$ 时间复杂度为 $O(n \times B \log n)$，不记忆化部分状态数为 $n^2/B$ 时间复杂度为 $O(n^2/B \log n)$，理论 $B$ 取 $\sqrt n$ 最优实际取 $30$ 左右最优，因为本题步长大的状态极少。

## Code

~~~cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
constexpr int maxn=1e5+10;
constexpr int B=20+10;
constexpr int INF=1e18;
int n,v[maxn],sum[maxn];
pair<int,int> mp[maxn][B];
pair<int,int> dfs(int i,int j)
{
    if(j-i<B&&mp[i][j-i].first) return mp[i][j-i];
    if(2*sum[i-1]<=sum[j-1]) 
    {
        if(j-i<B) mp[i][j-i]={1,i};
        return {1,i};
    }
    int r=lower_bound(sum,sum+i,sum[i-1]*2-sum[j-1])-sum;
    pair<int,int> nxt=dfs(r,i);
    pair<int,int> cur;
    cur={nxt.first+1,nxt.second+(nxt.first+1)*i};
    if(j-i<B) mp[i][j-i]=cur;
    return cur;
}
signed main()
{
    // freopen("divide.in","r",stdin);
    // freopen("divide.out","w",stdout);
    scanf("%lld",&n);
    for(int i=1;i<=n;++i)
    {
        scanf("%lld",v+i);
        sum[i]=sum[i-1]+v[i];
    }
    for(int k=1;k<=n;++k)
    {
        pair<int,int> res=dfs(k,k+1);
        printf("%lld ",res.second+(res.first+1)*(k+1));
    }
    return 0;
}
~~~
