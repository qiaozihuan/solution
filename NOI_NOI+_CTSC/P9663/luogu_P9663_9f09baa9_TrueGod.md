这些是题解中可能涉及到的基础组合数学知识。

::::info[插板法]
不定方程 $\sum_{i=1}^{n}x_i=m$ 的**正整数**解个数为 $\binom{m-1}{n-1}$，即在 $m-1$ 个空位上插 $n-1$ 个板。

不定方程 $\sum_{i=1}^{n}x_i=m$ 的**自然数**解个数为 $\binom{m+n-1}{n-1}$，令 $x_i\gets x_i+1$ 即转为求正整数解。
::::

本题即求有向树树上所有拓扑序 $p$ 的 $\sum_{i=1}^{n-1}|p_i-p_{i+1}|$ 的和。枚举 $x=1,2,\dots,n-1$，将大于 $x$ 的数标记为 $1$，否则标记为 $0$，则问题转为计算拓扑序相邻两数不同的个数。考虑树形 dp，设计以下状态：
- 设 $f_u$ 表示以 $u$ 为根的子树拓扑序个数。
- 设 $g_{u,i}$ 表示以 $u$ 为根的子树拓扑序中第 $i$ 个位置为 $1$ 的方案数。
- 设 $h_{u,i}$ 表示以 $u$ 为根的子树拓扑序中第 $i$ 与第 $i+1$ 个位置不同的方案数。

容易发现，对于单个 $x$，$\sum_{i=1}^{n-1}h_{r,i}$ 即为答案。接下来考虑如何转移。

记 $siz_u$ 为 $u$ 的子树大小。对于 $f_u$，由于 $u$ 一定在拓扑序的第一位，同时各子树内的拓扑序与 $u$ 无关，设 $u$ 的儿子分别为 $v_1,v_2,\dots v_k$，可得 

$$f_u=(\prod_{i=1}^k\binom{\sum_{j=i}^{k}siz_{v_j}}{siz_{v_i}})\times(\prod_{i=1}^kf_{v_i})$$

$g_{u,1}$ 可单独讨论。对于 $g_{u,i}$，每当递归到儿子 $v_k$ 时，令 $siz_u^\prime=\sum_{i=1}^{k-1}siz_i$。转移时需分第 $i$ 位是在 $v_k$ 子树内还是在子树 $v_1,v_2\dots v_{k-1}$ 内。

若在 $v_k$ 子树内，设其在 $v_k$ 内的拓扑序为第 $x$ 个点，而在 $u$ 内的拓扑序在其之前有 $y$ 个点，有 

$$g_{u,x+y}\gets g_{v_k,x}\times f_{u}\times \binom{x+y-2}{x-1}\times \binom{siz_u^\prime+siz_{v_k}-x-y}{siz_{v_k}-y}$$

其中 $\binom{x+y-2}{x-1}$ 由插板法可得。不在 $v_k$ 子树内的情况同理。

对于 $h_{u,i}$，与 $g_{u,i}$ 类似，$h_{u,1}$ 单独处理。但是需要分三种情况讨论：$i,i+1$ 均在 $v_k$ 子树内、$i,i+1$ 均不在 $v_k$ 子树内、$i,i+1$ 分别在 $v_k$ 子树内外。第一种情况由 $g_{u,i}$ 易得

$$h_{u,x+y}\gets h_{v_k,x}\times f_{u}\times \binom{x+y-2}{x-1}\times \binom{siz_u^\prime+siz_{v_k}-x-y-1}{siz_{v_k}-y}$$

第二种情况同理。第三种情况经过分类讨论后可得

$$h_{u,x+y-1}\gets 2\times \binom{x+y-3}{x-2}\times \binom{siz_u^\prime + siz_{v_k} - x-y}{siz_u^\prime-x}\times (g_{u,x}\times (f_{v_k}-g_{v_k,y})+g_{v_k,y}\times (f_u-g_{u,x}))$$

注意转移时的细节，对于 $i=1$ 的情况注意处理。

```cpp
#include<bits/stdc++.h>
using ll=long long;const int N=205,mod=1000000007;
ll n,r,x,ans;std::vector<int>G[N];
ll dp[N],siz[N],f[N][N],g[N][N],tpf[N][N],tpg[N][N],fac[N],inv[N];
ll pw(ll n,int m){ll res=1;for(;m;n=n*n%mod,m>>=1)res=res*(m&1?n:1)%mod;return res;}
ll C(int n,int m){return fac[n]*inv[m]%mod*inv[n-m]%mod;}
void DP(int u,int p){
    int tg=u>x;siz[u]=dp[u]=1;
    for(int v:G[u]){if(v==p)continue;DP(v,u); 

        for(int i=1;i<=n;i++)tpf[u][i]=f[u][i],tpg[u][i]=g[u][i],f[u][i]=g[u][i]=0;

        for(int i=2;i<=siz[u];i++)for(int j=0;j<=siz[v];j++)
        f[u][i+j]=(f[u][i+j]+tpf[u][i]*dp[v]%mod*C(i+j-2,i-2)%mod*C(siz[u]+siz[v]-i-j,siz[v]-j))%mod;
        for(int i=1;i<=siz[v];i++)for(int j=1;j<=siz[u];j++)
        f[u][i+j]=(f[u][i+j]+f[v][i]*dp[u]%mod*C(i+j-2,i-1)%mod*C(siz[u]+siz[v]-i-j,siz[v]-i))%mod;

        for(int i=2;i<siz[u];i++)for(int j=0;j<=siz[v];j++) 
        g[u][i+j]=(g[u][i+j]+tpg[u][i]*dp[v]%mod*C(i+j-2,i-2)%mod*C(siz[u]+siz[v]-i-j-1,siz[v]-j))%mod;
        for(int i=1;i<siz[v];i++)for(int j=1;j<=siz[u];j++)
        g[u][i+j]=(g[u][i+j]+g[v][i]*dp[u]%mod*C(i+j-2,i-1)%mod*C(siz[u]+siz[v]-i-j-1,siz[v]-i-1))%mod;

        for(int i=2;i<=siz[u];i++)for(int j=1;j<=siz[v];j++)
        g[u][i+j-1]=(g[u][i+j-1]+2*C(i+j-3,i-2)%mod*C(siz[u]+siz[v]-i-j,siz[u]-i)%mod*
        (tpf[u][i]*(dp[v]-f[v][j]+mod)%mod+(dp[u]-tpf[u][i]+mod)%mod*f[v][j]%mod)%mod)%mod;

        siz[u]+=siz[v];
        dp[u]=dp[u]*dp[v]%mod*C(siz[u]-1,siz[v])%mod;
        g[u][1]=(tg?(dp[u]-f[u][2]+mod)%mod:f[u][2]);
        
    }
    f[u][1]=tg*dp[u];
}
int main(){
    std::cin>>n>>r;for(int i=fac[0]=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
    inv[n]=pw(fac[n],mod-2);for(int i=n-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
    for(int i=1,u,v;i<n;i++)std::cin>>u>>v,G[u].push_back(v),G[v].push_back(u);
    for(x=1;x<n;x++){for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)f[i][j]=g[i][j]=0;
    DP(r,0);for(int i=1;i<n;i++)ans=(ans+g[r][i])%mod;}std::cout<<ans;
}
```
