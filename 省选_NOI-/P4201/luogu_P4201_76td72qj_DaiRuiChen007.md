# P4201 题解

[Problem Links](https://www.luogu.com.cn/problem/P4201)

## **题目大意**

> 给个 $n$ 个点 $m$ 条边的图，保证每个 $u$ 向 $1\sim u-1$ 中的点至多连一条边，边权初始为 $1$，可以选若干点不交的路径，将这些路径上的边权设为 $0$。
>
> 这样一个方案的权值定义为 $1$ 到其他节点的最大距离，无解输出 $-1$，求可能最小的权值以及相应的方案数。
>
> 数据范围：$n,m\le 10^5$。

## **思路分析**

容易发现原图是一个森林，且如果原图不是树则无解，故只有树的情况需要处理。

很容易想到重链剖分的操作，因此可以证明答案的上界是 $\mathcal O(\log n)$ 级别的。

先考虑只有祖先 $\to$ 后代链的情况，可以设计一个简单的 dp，设 $dp_{u,i}$ 表示在 $u$ 的子树里操作使得到 $u$ 的距离至多为 $i$ 的方案数。

然后考虑树上路径的情况，容易发现问题在于无法区分路径 LCA 和中间点，因此加一维 $j$ 表示当前点选择路径的度数限制，显然 $j\in \{0,1,2\}$，先考虑度数恰好为 $j$ 的情况，最后再做前缀和优化。

容易写出如下转移：
$$
\begin{aligned}
dp_{u,i,0}&\gets dp_{u,i,0}\times dp_{v,i-1,2}\\
dp_{u,i,1}&\gets dp_{u,i,1}\times dp_{v,i-1,2}+dp_{u,i,0}\times dp_{v,i,1}\\
dp_{u,i,2}&\gets dp_{u,i,2}\times dp_{v,i-1,2}+dp_{u,i,1}\times dp_{v,i,1}
\end{aligned}
$$
边界条件为 $dp_{u,0\sim k,0}=1$，$k$ 为答案上界。

第一问可以在做第二问的时候顺便求出，也可以用类似的做法设计一个单独的 dp 提前求好。

时间复杂度 $\mathcal O(n\log n)$。

## **代码呈现**

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=1e5+5,INF=1e9;
int n,m,MOD,k,f[MAXN][3];
int dp[MAXN][20][3],tmp[20][3];
vector <int> G[MAXN];
inline void dfs0(int u,int fa) {
    f[u][0]=0,f[u][1]=f[u][2]=INF;
    for(int v:G[u]) if(v^fa) {
        dfs0(v,u);
        int g[3]={0,0,0};
        g[0]=max(f[u][0],f[v][2]+1);
        g[1]=min(max(f[u][1],f[v][2]+1),max(f[u][0],f[v][1]));
        g[2]=min(max(f[u][2],f[v][2]+1),max(f[u][1],f[v][1]));
        f[u][0]=g[0],f[u][1]=g[1],f[u][2]=g[2];
    }
    f[u][1]=min(f[u][0],f[u][1]),f[u][2]=min(f[u][1],f[u][2]);
}
inline void dfs1(int u,int fa) {
    for(int i=0;i<=k;++i) dp[u][i][0]=1;
    auto add=[&](int &x,int y) { x=(x+y>=MOD)?x+y-MOD:x+y; };
    for(int v:G[u]) if(v^fa) {
        dfs1(v,u);
        memset(tmp,0,sizeof(tmp));
        for(int i=0;i<=k;++i) {
            if(i>0) add(tmp[i][0],dp[u][i][0]*dp[v][i-1][2]%MOD);
            if(i>0) add(tmp[i][1],dp[u][i][1]*dp[v][i-1][2]%MOD);
            if(i>0) add(tmp[i][2],dp[u][i][2]*dp[v][i-1][2]%MOD);
            add(tmp[i][1],dp[u][i][0]*dp[v][i][1]%MOD);
            add(tmp[i][2],dp[u][i][1]*dp[v][i][1]%MOD);
        }
        memcpy(dp[u],tmp,sizeof(dp[u]));
    }
    for(int i=0;i<=k;++i) add(dp[u][i][1],dp[u][i][0]),add(dp[u][i][2],dp[u][i][1]);
}
signed main() {
    freopen("design.in","r",stdin);
    freopen("design.out","w",stdout);
    scanf("%lld%lld%lld",&n,&m,&MOD);
    if(m<n-1) return puts("-1\n-1"),0;
    for(int i=1,u,v;i<n;++i) {
        scanf("%lld%lld",&u,&v);
        G[v].push_back(u),G[u].push_back(v);
    }
    dfs0(1,0),k=f[1][2],dfs1(1,0);
    printf("%lld\n%lld\n",k,dp[1][k][2]);
    return 0;
}
```
