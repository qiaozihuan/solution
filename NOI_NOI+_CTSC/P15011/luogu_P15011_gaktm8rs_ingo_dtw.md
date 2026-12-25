考虑 $s=1$ 且是无向图是好做的，容易想到直接考虑对于那些 $t$ 做最短路，然后直接判断即可。

还容易发现，如果是有向图，建反边继续对于 $t$ 做最段路也是好做的。

好了，那么当 $s>1$ 的时候我们怎么做呢？我们考虑二分这个时间，因为这个时间只能是最大的这个过去的时间，那么我们怎么 `check` 呢？令 $dis_{j,i}$ 表示 $i$ 到达 $t_j$ 的最短路，考虑定义 $a_s$ 表示对于所有的 $i$ 对于所有 $s$ 中为 $1$ 的位置都存在一条 $\le x$ 的路径可以到达的 $p_i$ 之和。

固定时间 $x$，令 $M_i=\{j\mid dis_{j,i}\le x\}$。定义 $a_M=\sum_{i:M_i=M}p_i$，即在时间 $x$ 内可达目标集合恰好为 $M$ 的物体数。用子集和 DP 求
$$
dp_S=\sum_{M\subseteq S}a_M,
$$
它表示全部可达目标都在 $S$ 内的物体数。令 $cr_S=\sum_{j\in S}c_j$。根据带容量的 Hall 条件，当前时间可行，当且仅当对每个目标集合 $S$，都有 $dp_S\le cr_S$。

:::success[[Ac Code](https://www.luogu.com.cn/record/300658736)]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
// #define int long long

#define _ read<int>()
#define rint register int
inline bool blank(const char &x)
{
    return !(x^13)||!(x^9)||!(x^32)||!(x^10);
}
template<class T>inline T read()
{
    T r=0,f=1;char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(long long x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();(x^-1)&&blank(x);x=gc());
}
const int N=1e5+5;
const long long inf=0x3f3f3f3f3f3f3f3f;
int n,m,s;
int p[N],c[N],t[N];
long long dp[1<<20],cr[1<<20],dis[20][N];
vector<pair<int,int>>g[N];
inline void dij(rint s,rint j)
{
    memset(dis[j],0x3f,sizeof(dis[j]));
    dis[j][s]=0;
    priority_queue<pair<long long,int>,vector<pair<long long,int>>,greater<pair<long long,int>>>q;
    q.push({0,s});
    while(!q.empty())
    {
        long long u=q.top().second,d=q.top().first;q.pop();
        if(d>dis[j][u]) continue;
        for(auto qwq:g[u])
        {
            rint v=qwq.first;long long w=qwq.second;
            if(dis[j][v]>dis[j][u]+w)
            {
                dis[j][v]=dis[j][u]+w;
                q.push({dis[j][v],v});
            }
        }
    }
}
inline bool check(long long x)
{  
    memset(dp,0,sizeof(long long)*(1<<s));
    for(rint i=1;i<=n;++i)
    {
        if(!p[i]) continue;
        rint ms=0;
        for(rint j=1;j<=s;++j)
        {
            if(dis[j][i]<=x) ms|=(1<<j-1);
        }
        if(!ms) return 0;
        dp[ms]+=p[i];
    }
    for(rint j=1;j<=s;++j)
    {
        for(rint ms=0;ms<(1<<s);++ms)
        {
            if(ms&(1<<j-1)) dp[ms]+=dp[ms^(1<<j-1)];
        }
    }
    for(rint ms=0;ms<(1<<s);++ms) if(cr[ms]<dp[ms]) return 0;
    return 1;
}
signed main()
{   
    // freopen("escape.in","r",stdin);
    // freopen("escape.out","r",stdout);
    n=_,m=_,s=_;
    for(rint i=1;i<=n;++i) p[i]=_;
    for(rint i=1,u,v,w;i<=m;++i)
    {
        u=_,v=_,w=_;
        g[v].push_back({u,w});
    }
    for(rint i=1;i<=s;++i) t[i]=_,c[i]=_,dij(t[i],i);
    for(rint ms=0;ms<(1<<s);++ms)
    {
        for(rint j=1;j<=s;++j)
        {
            if(ms&(1<<j-1)) cr[ms]+=c[j];
        }
    }
    long long l=0,r=1e14,mid,ans=-1;
    while(l<=r)
    {
        mid=l+r>>1;
        if(check(mid)) r=mid-1,ans=mid;
        else l=mid+1;
    }
    out(ans);
    return 0;
}//穗穗平安~
```
:::
