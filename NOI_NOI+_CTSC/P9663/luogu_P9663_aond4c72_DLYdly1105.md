### P9663 [ICPC 2021 Macao R] Permutation on Tree
拆贡献 可以拆成 $p_i=a,p_{i+1}=b$ 也就是 $a,b$ 在所有拓扑序中相邻的个数再乘上差的绝对值。

然后就是先设 $dp_{u,i,x}$ 表示 $u$ 的子树的各个拓扑序中点 $x$ 排在第 $i$ 位的方案。这个 $dp$ 如果我们实现得好一点是 $n^3$ 的。

大概就是设 $f_u$ 表示 $u$ 的子树的总拓扑方案， $g_u$ 表示 $u$ 的子树外的总拓扑方案（并假定 $u$ 内已经有一对点绑定在一起了）。

然后你注意到前面两层和树形背包一样是 $n^2$，后面一层是 $n$。

那么 $dp$ 的核心代码就是

```c++
for(int i=1;i<=sz[v];i++)
{
    for(int j=0;j<sz[u]-sz[v];j++)
    {
        for(int x=1;x<=n;x++)
        {
            add(dp[u][1+i+j][x],1ll*dp[v][i][x]*C(i+j-1,j)%mod*C(sz[u]-i-j-1,sz[v]-i)%mod*tmp%mod);
        }
    }
}
```

感觉应该是，好理解的。

然后是统计答案的部分 ，最暴力当然是在每个 $u$ 处枚举 $v,w,i,j,x,y$ 表示 $u$ 的两个儿子 $v,w$ 中分别有一个点 $x$ 排在第 $i$ 位，和一个点 $y$ 排在第 $j$ 位。

然后枚举 $v,w,i,j$ 的部分事实上和树形背包一样是 $n^2$ 的，也就是后面枚举的两个 $x,y$ 拖了后腿。

但是注意到我们是可以优化掉一个的，只要对于 $dp_{u,i,x}$ 按 $x$ 从小到大做个前缀和就行了。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=210,mod=1e9+7;
int kasumi(int a,int b)
{
    int res=1;
    while(b)
    {
        if(b&1)res=1ll*res*a%mod;
        a=1ll*a*a%mod,b>>=1;
    }
    return res;
}
vector<int>e[N];
int n,s,ans,f[N],g[N],sz[N],fac[N],inv[N],dp[N][N][N],pre[N][N][N];
void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
int C(int n,int m){return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;}
void dfs1(int u,int fa)
{
    f[u]=1;
    for(int v:e[u])
    {
        if(v==fa)continue;
        dfs1(v,u),sz[u]+=sz[v],f[u]=1ll*f[u]*f[v]%mod*C(sz[u],sz[v])%mod;
    }
    sz[u]++;
    return;
}
void dfs2(int u,int fa)
{
    for(int v:e[u])
    {
        if(v==fa)continue;
        g[v]=g[u];
        int siz=0;
        for(int w:e[u])
        {
            if(w==fa||w==v)continue;
            siz+=sz[w],g[v]=1ll*g[v]*C(siz,sz[w])%mod*f[w]%mod;
        }
        siz+=sz[v]-1,g[v]=1ll*g[v]*C(siz,sz[v]-1)%mod,dfs2(v,u);
    }
}
void dfs3(int u,int fa)
{
    dp[u][1][u]=f[u];
    for(int v:e[u])
    {
        if(v==fa)continue;
        dfs3(v,u);
        int siz=0,tmp=1;
        for(int w:e[u])
        {
            if(w==fa||w==v)continue;
            siz+=sz[w],tmp=1ll*tmp*C(siz,sz[w])%mod*f[w]%mod;
        }
        for(int i=1;i<=sz[v];i++)
        {
            for(int j=0;j<sz[u]-sz[v];j++)
            {
                for(int x=1;x<=n;x++)
                {
                    add(dp[u][1+i+j][x],1ll*dp[v][i][x]*C(i+j-1,j)%mod*C(sz[u]-i-j-1,sz[v]-i)%mod*tmp%mod);
                }
            }
        }
    }
    for(int i=1;i<=sz[u];i++)for(int x=1;x<=n;x++)pre[u][i][x]=pre[u][i][x-1],add(pre[u][i][x],dp[u][i][x]);
    /*
    统计答案
    1.u->v v是u儿子
    2.v w i j
    */
    for(int v:e[u])
    {
        if(v==fa)continue;
        add(ans,1ll*abs(u-v)*dp[u][2][v]%mod*g[u]%mod);
    }
    for(int v:e[u])
    {
        if(v==fa)continue;
        for(int w:e[u])
        {
            if(w==fa||v==w)continue;
            int sum=0,siz=sz[v]+sz[w]-1;
            for(int i=1;i<=sz[v];i++)
            {
                for(int j=1;j<=sz[w];j++)
                {
                    for(int x=1,o;x<=n;x++)
                    {
                        o=1ll*C(i+j-2,i-1)*C(sz[v]+sz[w]-i-j,sz[v]-i)%mod;
                        //v更大
                        add(sum,1ll*o*x%mod*dp[v][i][x]%mod*pre[w][j][x]%mod);
                        add(sum,1ll*o*(mod-x)%mod*dp[w][j][x]%mod*(pre[v][i][n]+mod-pre[v][i][x])%mod);
                        //w更大
                        add(sum,1ll*o*x%mod*dp[w][j][x]%mod*pre[v][i][x]%mod);
                        add(sum,1ll*o*(mod-x)%mod*dp[v][i][x]%mod*(pre[w][j][n]+mod-pre[w][j][x])%mod);
                    }
                }
            }
            for(int o:e[u])
            {
                if(o==fa||o==v||o==w)continue;
                siz+=sz[o],sum=1ll*sum*C(siz,sz[o])%mod*f[o]%mod;
            }
            add(ans,1ll*sum*g[u]%mod);
        }
    }
    return;
}
int main()
{
    scanf("%d%d",&n,&s),fac[0]=1;
    for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod;
    inv[n]=kasumi(fac[n],mod-2);
    for(int i=n-1;i>=0;i--)inv[i]=1ll*inv[i+1]*(i+1)%mod;
    for(int i=1,u,v;i<n;i++)
    {
        scanf("%d%d",&u,&v);
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs1(s,0),g[s]=1,dfs2(s,0),dfs3(s,0),printf("%d",ans);
    return 0;
}
```
