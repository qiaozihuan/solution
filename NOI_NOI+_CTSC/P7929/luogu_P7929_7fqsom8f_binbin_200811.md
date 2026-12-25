## [P7929 COCI2021-2022#1 Logičari](https://www.luogu.com.cn/problem/P7929)

基环树 dp，从更方便的角度思考，看做树和多出来的一条边，要注意一个被染色的点周围也要有一个点被染色。

考虑树证明处理，设 $dp[i][0/1][0/1]$ 表示第 $i$ 个点是否染色，$i$ 是否有一个儿子染色。

有转移：
$$
dp[u][0][0]=\sum_{v\in u.sons} dp[v][0][1]\\
dp[u][0][1]=\sum_{v\in u.sons} dp[v][0][1]+\min(dp[v][1][1]-dp[v][0][1])\\
dp[u][1][0]=1+\sum_{v\in u.sons} dp[v][0][0]\\
dp[u][0][0]=\sum_{v\in u.sons} dp[v][0][1]+\min(dp[v][1][0]-dp[v][0][0])
$$
对于叶子节点：$dp[u][0][0]=0,dp[u][0][1]=+\infty,dp[u][1][0]=1,dp[u][1][1]=+\infty$。

接着分类讨论一下通过多出来的边连接的两个点，其中其中一个为根（$rt$）（确实也要从 $rt$ 开始 dp），一个为根的兄弟（$rt-bro$）。

下面的 $1$ 表示被染色，$0$ 表示未被染色。

1. $rt=1,rt-bro=0$：

   $dp[rt-bro][1][1]=+\infty,dp[rt-bro][1][0]=+\infty,dp[rt-bro][0][1]=dp[rt-bro][0][0],dp[rt-bro][0][0]=+\infty$。

   其中 $dp[rt-bro][0][1]=dp[rt-bro][0][0]$ 表示 $dp[rt-bro][0][1]$ 需要通过 $dp[rt-bro][0][0]$ 的方程转移，下同。

   答案为 $dp[rt][1][1]$。

2. $rt=1,rt-bro=1$：

   $dp[rt-bro][1][1]=dp[rt-bro][1][0],dp[rt-bro][1][0]=+\infty,dp[rt-bro][0][1]=+\infty,dp[rt-bro][0][0]=+\infty$。

   答案为 $dp[rt][1][0]$。

3. $rt=0,rt-bro=0$：

   $dp[rt-bro][1][1]=+\infty,dp[rt-bro][1][0]=+\infty$。

   答案为 $dp[rt][0][1]$。

4. $rt=0,rt-bro=1$：

   $dp[rt-bro][0][1]=+\infty,dp[rt-bro][0][0]=+\infty$。

   答案为 $dp[rt][0][0]$。

若上述四种情况均为 $+\infty$，则无解。

否则取最小值即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define ll long long

#define inf 1e9

const int maxn=1e5+5;

struct Edge
{
    int tot;
    int head[maxn];
    struct edgenode{int to,nxt;}edge[maxn*2];
    inline void add(int x,int y)
    {
        tot++;
        edge[tot].to=y;
        edge[tot].nxt=head[x];
        head[x]=tot;
    }
}T;

int n,rt,rt_bro,flg;
int f[maxn];

ll ans=inf;
ll dp[maxn][2][2];

inline int fr(int u){return f[u]==u?u:f[u]=fr(f[u]);}

inline void dfs(int u,int f)
{
    dp[u][0][1]=dp[u][1][1]=inf;
    for(int i=T.head[u];i;i=T.edge[i].nxt)
    {
        int v=T.edge[i].to;
        if(v==f) continue;
        dfs(v,u);
        dp[u][0][0]+=dp[v][0][1];
        if(dp[v][1][1]<inf) dp[u][0][1]=min(dp[u][0][1],dp[v][1][1]-dp[v][0][1]);
        dp[u][1][0]+=dp[v][0][0];
        if(dp[v][1][0]<inf) dp[u][1][1]=min(dp[u][1][1],dp[v][1][0]-dp[v][0][0]);
    }
    dp[u][0][1]=dp[u][0][0]+dp[u][0][1];
    dp[u][1][0]++;
    dp[u][1][1]=dp[u][1][0]+dp[u][1][1];
    if(u==rt_bro)
    {
        if(flg==1)
        {
            dp[u][1][1]=inf,dp[u][1][0]=inf,dp[u][0][1]=dp[u][0][0],dp[u][0][0]=inf;
        }
        else if(flg==2)
        {
            dp[u][1][1]=dp[u][1][0],dp[u][1][0]=inf,dp[u][0][1]=inf,dp[u][0][0]=inf;
        }
        else if(flg==3)
        {
            dp[u][1][0]=inf,dp[u][1][1]=inf;
        }
        else
        {
            dp[u][0][0]=inf,dp[u][0][1]=inf;
        }
    }
}

int main()
{
    scanf("%d",&n);
    for(int i=1;i<=n;i++) f[i]=i;
    for(int i=1;i<=n;i++)
    {
        int u,v;
        scanf("%d%d",&u,&v);
        int fu=fr(u),fv=fr(v);
        if(fu==fv) {rt=u,rt_bro=v;continue;}
        T.add(u,v),T.add(v,u);
        f[fu]=fv;
    }
    memset(dp,0,sizeof(dp));
    flg=1;
    dfs(rt,0);
    ans=min(ans,dp[rt][1][1]);
    memset(dp,0,sizeof(dp));
    flg=2;
    dfs(rt,0);
    ans=min(ans,dp[rt][1][0]);
    memset(dp,0,sizeof(dp));
    flg=3;
    dfs(rt,0);
    ans=min(ans,dp[rt][0][1]);
    memset(dp,0,sizeof(dp));
    flg=4;
    dfs(rt,0);
    ans=min(ans,dp[rt][0][0]);
    printf("%lld",ans<inf?ans:-1);
}
```
