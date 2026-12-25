还有[三倍](https://www.luogu.com.cn/problem/P4099)[经验](https://www.luogu.com.cn/problem/P3757)/bx

设 $f_{u,j}$ 表示 $\text{subtree}(u)$ 中 $u$ 排在第 $j$ 位的方案数。

考虑转移，设 $p_v=u$ 满足 $a_u<a_v$（$a_u>a_v$ 同理，不表）。

则我们枚举 $f_{v,k}$，再考虑 $\text{subtree}(v)$ 中有多少个排在了 $u$ 前面。设有 $x$ 个排在了 $u$ 前面，则 $u$ 在遍历 $v$ 之前的那些结点还要拿出 $j-x-1$ 个排在 $u$ 前面。注意这里 $x < k$，因为 $\text{subtree}(v)$ 中的第 $k$ 位（即 $v$）需要排到 $u$ 后面。

$$f_{u,j} = \sum\limits_{k=1}^{\text{siz}_v}\sum\limits_{x=0}^{k-1} f_{u,j-x} \times f_{v,k} \times \binom{j-1}{x} \times \binom{\text{siz}_u+\text{siz}_v-j}{\text{siz}_v-x}$$

两个组合数分别是在 $u$ 前后选择一些填入 $\text{subtree}(v)$ 结点。这里 $\text{siz}_u$ 表示**目前遍历（不含 $\text{subtree}(v)$）的 $u$ 子树大小**，$\text{siz}_v$ 表示 $v$ 子树大小。

这里已经做到 $\mathcal O(n^3)$ 了。你注意到把 $k$ 枚举到里层，有

$$f_{u,j} = \sum\limits_{x=0}^{\text{siz}_v-1} f_{u,j-x} \times \left(\sum\limits_{k=x+1}^{\text{siz}_v}f_{v,k}\right) \times \binom{j-1}{x} \times \binom{\text{siz}_u+\text{siz}_v-j}{\text{siz}_v-x}$$

用后缀和做到 $\mathcal O(n^2)$ 是容易的。

~~为防止被喷~~，给出 $a_u>a_v$ 式子（即设有 $x$ 个 $\text{subtree}(v)$ 结点排在了 $u$ 后面）：

  $$\begin{aligned}f_{u,j} &= \sum\limits_{k=1}^{\text{siz}_v}\sum\limits_{x=0}^{\text{siz}_v-k} f_{u,j-\text{siz}_v+x} \times f_{v,k} \times \binom{j-1}{\text{siz}_v-x} \times \binom{\text{siz}_u+\text{siz}_v-j}{x} \\&= \sum\limits_{x=0}^{\text{siz}_v-1} f_{u,j-\text{siz}_v+x} \times \left( \sum\limits_{k=1}^{\text{siz}_v-x} f_{v,k} \right) \times \binom{j-1}{\text{siz}_v-x} \times \binom{\text{siz}_u+\text{siz}_v-j}{x} \end{aligned}$$

前缀和即可，其实没啥区别。注意代码中用滚动数组/kel

:::info[关于复杂度证明]
考虑复杂度是每个点对 $(u,v)$ 在 $\operatorname{lca}(u,v)$ 贡献一处，所以均摊是 $\mathcal O(n^2)$ 的。

注意千万要卡严不等式边界，不然就会退化到 $\mathcal O(n^3)$。你只能在 `dfs` 中枚举：

+ 一个 $\text{siz}_u$ 大小变量；
+ 一个 $\text{siz}_v$ 大小变量。

或其等价形式。
:::

![](https://cdn.luogu.com.cn/upload/image_hosting/542p9u6x.png)

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,char> PIC;
const int p=1e9+7,N=3005,M=6005;
int n,siz[N],f[N][N],pre[N][N],suf[N][N],g[N];
int inv[N],fac[N],invfac[N];
vector<PIC>e[N];
void init(int n){
    inv[1]=fac[0]=fac[1]=
        invfac[0]=invfac[1]=1;
    for(int i=2;i<=n;i++){
        inv[i]=1ll*(p-p/i)*inv[p%i]%p;
        fac[i]=1ll*fac[i-1]*i%p;
        invfac[i]=1ll*invfac[i-1]*inv[i]%p;
    }
}
void ad(int&x,int y){x+=y;if(x>=p)x-=p;}
int C(int n,int m){
    if(n<m||n<0||m<0)return 0;
    return 1ll*fac[n]*invfac[m]%p*invfac[n-m]%p;
}
void dfs(int u){
    siz[u]=1;f[u][1]=1;
    for(auto [v,c]:e[u]){
        dfs(v);
        for(int i=1;i<=siz[u];i++)g[i]=f[u][i],f[u][i]=0;
        for(int i=siz[u]+1;i<=siz[u]+siz[v];i++)f[u][i]=0;
        if(c=='<')for(int j=1;j<=siz[u]+siz[v];j++)
            for(int x=max(0,j-siz[u]);x<min(j,siz[v]);x++)
                ad(f[u][j],1ll*g[j-x]*suf[v][x+1]%p*
                  C(j-1,x)%p*C(siz[u]+siz[v]-j,siz[v]-x)%p);
        else for(int j=1;j<=siz[u]+siz[v];j++)
            for(int x=max(0,siz[v]-j);x<siz[v]+1+min(0,siz[u]-j);x++)
                ad(f[u][j],1ll*g[j-siz[v]+x]*pre[v][siz[v]-x]%p*
                  C(j-1,siz[v]-x)%p*C(siz[u]+siz[v]-j,x)%p);
        siz[u]+=siz[v];
    }
    for(int i=1;i<=siz[u];i++){pre[u][i]=pre[u][i-1];ad(pre[u][i],f[u][i]);}
    for(int i=siz[u];i;i--){suf[u][i]=suf[u][i+1],ad(suf[u][i],f[u][i]);}
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;init(n);char ch;
    for(int i=2,x;i<=n;i++){
        cin>>x>>ch;
        e[x].push_back({i,ch});
    }
    dfs(1);int ans=0;
    for(int i=1;i<=n;i++)ad(ans,f[1][i]);
    cout<<ans;
}
```
