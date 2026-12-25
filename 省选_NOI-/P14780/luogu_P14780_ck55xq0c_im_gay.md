**以下均取 $1$ 为根**。考虑一个**次级城市集合** $S$。

我们考虑限制要求等价于：

> 若以首都为根，不存在 $x,y \in S$ 有祖先关系。

那么考虑树形 dp。假设当前结点为 $u$，子树内选了 $i$ 个**没有祖先关系**的点，方案数记作 $f_{u,i}$。转移为朴素树形背包。

如何统计答案？

1. $S$ 在以 $1$ 为根时存在祖先关系

这个时候如果首都不是 $1$ 也有可能有贡献。设祖先关系中较浅的点为 $u$，则在 $u$ 处统计答案。

我们的方案形如：

![](https://cdn.luogu.com.cn/upload/image_hosting/8p28lwn0.png)

如图。如果我们选择了红色点放到 $S$，那么显然蓝色点不能被选。这就是说：

> **我们选择的 $S$ 必须在 $u$ 的同一个儿子子树内。**

那么枚举 $u$ 的儿子，比如 $v_a$。我们能选作首都的 $x$ 一定满足：

+ $x \in \text{subtree}(v_a)$
+ $x \notin \text{subtree}(v_1)$
+ $x \notin \text{subtree}(v_2)$

所以我们可以在转移 $f$ 的时候加入 $g$ 表示所有方案的 $\sum \text{siz}$ 之和。有

$$\sum\limits_{S} \left(\text{siz}_v - \sum\limits_{x \in S} \text{siz}_x\right) = \text{siz}_v f_{v,i} - g_{v,i}$$

那么我们把 $\text{siz}_v f_{v,i} - g_{v,i}$ 加入 $\text{ans}_{i+2}$ 即可（加的 $2$ 为 $u$ 和首都）。

2. $S$ 在以 $1$ 为根时不存在祖先关系

那这时候 $1$ 可以做首都，在 $1$ 处转移。

模仿上面的思路，将 $n f_{1,i}-g_{1,i}$ 加入 $\text{ans}_{i+1}$ 即可（加的 $1$ 为首都）。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=3005,p=1e9+7;
int n,siz[N],ans[N],dp[N][N],f[N][N],g[N][N];
int F[N],G[N];
vector<int>e[N];

void dfs(int u,int fa){
    f[u][0]=1;
    for(int v:e[u]){
        if(v==fa)continue;
        dfs(v,u);
        memset(F,0,sizeof F);
        memset(G,0,sizeof G);
        for(int i=0;i<=siz[u];i++)
            for(int j=0;j<=siz[v];j++){
                F[i+j]+=f[u][i]*f[v][j]%p;
                G[i+j]+=(g[u][i]*f[v][j]%p+f[u][i]*g[v][j]%p)%p;
                if(F[i+j]>=p)F[i+j]-=p;
                if(G[i+j]>=p)G[i+j]-=p;
            }
        memcpy(f[u],F,sizeof F);
        memcpy(g[u],G,sizeof G);
        siz[u]+=siz[v];
        for(int i=0;i<=siz[v];i++){
            ans[i+2]+=(f[v][i]*siz[v]%p-g[v][i]+p)%p;
            if(ans[i+2]>=p)ans[i+2]-=p;
        }
    }
    siz[u]++;
    f[u][1]++;
    g[u][1]+=siz[u];
    if(g[u][1]>=p)g[u][1]-=p;
}

signed main(){
    freopen("count.in","r",stdin);
    freopen("count.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs(1,0);
    cout<<n<<' '<<n*(n-1)<<' ';
    for(int i=1;i<=n;i++){
        ans[i+1]+=(n*f[1][i]%p-g[1][i]+p)%p;
        if(ans[i+1]>=p)ans[i+1]-=p;
    }
    for(int i=3;i<=n;i++)
        cout<<ans[i]<<' ';
}
```
