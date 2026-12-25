首先有个 naive 的 $O(R2^RN^2)$ 做法，设 $dp_{S,i}$ 表示激活了 $S$ 内的机器人，当前在第 $i$ 个激活点的最小时间，转移枚举下一个激活点即可。

考虑转化一下，给所有东西加一个顺时针的，$\frac{1}{K}$ 单位每秒的速度，那么现在，机器人就不会动了，激活点会以该速度移动，人也还可以移动，只是顺时针和逆时针移动速度不一样。

假设我们想要在某个点放一个机器人，因为此时是激活点在动，所以我们的最优策略显然是等到第一个转过来的激活点然后操作，这个可以二分得到。

设 $dp_{S,i}$ 为激活了 $S$ 内的机器人，上一次激活的是 $i$，转移时枚举下一个激活的机器人，并二分算一下时间，复杂度 $O(2^RR^2\log n)$。

注意到我们可以先不二分，我们对于每个状态，先算出**不考虑等待时间的最小时刻**，等到计算完成后，再对着这个最小时刻二分得到 $dp_{S,i}$。

复杂度 $O(2^RR(R+\log n))$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5+7;
typedef long long LL;
template <typename T>inline void read(T &x)
{
    x=0;char c=getchar();bool f=0;
    for(;c<'0'||c>'9';c=getchar())f|=(c=='-');
    for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);
    x=(f?-x:x);
}
const int M = (1<<20)+7;
LL dp[M][22];
LL L,K,D;
int n,m;
LL a[N];
void ckmin(LL &x,LL v){x=min(x,v);}
LL ceil(LL x,LL y)
{
    return (x+y-1)/y;
}
LL dist(LL x,LL y)
{
    LL d=(x-y+L)%L;
    LL ans=ceil(K*d,K+1);
    if(K>1)ans=min(ans,ceil(K*(L-d),K-1));
    return ans;
}
LL solve(int i,LL t)
{
    LL P=(D*(i+1)+ceil(t,K))%L;
    int p=lower_bound(a+1,a+n+1,P)-a;
    LL d=a[p]-P;
    return K*(d+ceil(t,K));
}
LL dis[N];
int main()
{
    //freopen("a.in","r",stdin);
    //freopen("a.ans","w",stdout);
    read(L);read(m);read(n);read(K);D=L/m;
    for(int i=1;i<=n;i++)read(a[i]);
    sort(a+1,a+n+1);a[++n]=a[1]+L;
    for(int S=0;S<(1<<(m-1));S++)for(int i=0;i<m-1;i++)dp[S][i]=1e18;
    for(int i=0;i<m-1;i++)dp[(1<<i)][i]=dist(0,D*(i+1));
    for(int i=0;i<m;i++)dis[i]=dist(0,D*i);
    for(int S=0;S<(1<<(m-1));S++)
    for(int i=0;i<m-1;i++)if((S>>i)&1)
    {
        dp[S][i]=solve(i,dp[S][i]);
        for(int j=0;j<m-1;j++)if(!((S>>j)&1))
        ckmin(dp[S^(1<<j)][j],dp[S][i]+dis[(j-i+m)%m]);
    }
    LL mn=1e18;
    for(int i=0;i<m-1;i++)mn=min(mn,dp[(1<<(m-1))-1][i]);
    cout<<mn;
    return 0;
}
```
