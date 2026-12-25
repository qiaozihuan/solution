题目要求最大流，转化为最小割。

注意到 $k$ 很小，考虑状压。

设 $f_S$ 表示只有 $S$ 中的点与 $1$ 联通的最小答案，则转移时只需考虑第 $i$ 个点是否与 $1$ 联通即可。若联通，直接转移，否则必须割掉所有 $i$ 与点集联通的边。

割掉若干边的代价可以预处理，转移也是 $2^k$ 的，总复杂度 $O(n2^k)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int inf=0x3f3f3f3f;
typedef pair<int,int> P;
#define infi 0x3f3f3f3f
template<typename T1,typename T2>
void dmin(T1&x,const T2&y)
{
    if(x>y)
        x=y;
}
template<typename T1,typename T2>
void dmax(T1&x,const T2&y)
{
    if(x<y)
        x=y;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n,m,k;
    cin>>n>>m>>k;
    vector<vector<P> >G(n+10);
    while(m--)
    {
        int u,v,w;
        cin>>u>>v>>w;
        G[v].emplace_back(u,w);
    }
    vector<int>dp(1<<k,inf);
    dp[1]=0;
    const int b=(1<<k-1)-1;
    for(int i=2;i<=n;++i)
    {
        vector<int>cost(1<<k);
        int p=0;
        for(auto[v,w]:G[i])
            if(v!=i)
                cost[1<<i-v-1]+=w,p|=1<<i-v-1;
        for(int S=1;S<1<<k;++S)
            cost[S]=cost[S&-S]+cost[S&S-1];
        vector<int>f(1<<k,inf);
        for(int S=0;S<1<<k;++S)
        {
            if(S&p)
                dmin(f[(S&b)<<1|1],dp[S]),dmin(f[(S&b)<<1],dp[S]+cost[p&S]);
            else
                dmin(f[(S&b)<<1],dp[S]);
        }
        swap(f,dp);
    }
    int ans=inf;
    for(int S=0;S<1<<k;++S)
        if(~S&1)
            ans=min(ans,dp[S]);
    cout<<ans<<endl;
    return 0;
}

```
