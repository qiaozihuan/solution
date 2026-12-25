背包大杂烩题。

注意到魔法相当于给了药水别的价格，而这个价格可以 DP 求。

具体地，定义 $f_{i,j}$ 表示使用 $i$ 次魔法合成 $j$ 的最小花费。考虑在记搜 $(i,j)$ 时，对每种魔法分别求 $pre_{k,l}$ 表示获得前 $k$ 种原料使用了 $l$ 次魔法的最小花费，易得 $pre_{k,l} \leftarrow pre_{k-1,l-t}+f_{t,a_k}$，可以滚掉 $k$ 一维。最后 $f_{i,j}$ 即为所有魔法的 $pre_{i-1}$ 最小值。

由于 $i$ 转移过程中不断减少，因此不会出现环。这部分复杂度为 $O(mk^3n)$。

接下来对答案直接 DP，定义 $g_{i,j,k}$ 表示前 $i$ 个物品花费为 $j$，用了 $k$ 次魔法的最小代价。每种药水相当于有 $k+1$ 种不同的价格，完全背包即可，复杂度为 $O(nVk^2)$。

故时间复杂度为 $O(mk^3n+nk^2V)$，空间复杂度为 $O(mk^2+kV)$，可以通过本题。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define inf 1e18
#define rep(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define per(i,a,b) for(int i=(a);i>=(int)(b);i--)
#define int long long
#define pb emplace_back
using namespace std;
int n,m,V,K;
int p[64],v[64];
int f[32][64],g[1024][32];
vector<vector<int>> mgc[64];

int dfs(int cst,int x)
{
    if(cst==0) return p[x];
    int &res=f[cst][x];
    if(res!=-1) return res;
    res=inf;
    for(auto &S:mgc[x])
    {
        vector<int> pre(32,inf);
        pre[0]=0;
        for(auto &y:S)
            per(i,cst-1,0)
            {
                int cur=inf;
                rep(t,0,i) cur=min(cur,pre[i-t]+dfs(t,y));
                pre[i]=cur;
            }
        res=min(res,pre[cst-1]);
    }
    return res;
}
signed main()
{
    memset(f,-1,sizeof(f));
    cin>>n>>m>>V>>K;
    rep(i,1,n) cin>>p[i]>>v[i];
    rep(i,1,m)
    {
        int x,y,z;
        cin>>x>>y;
        vector<int> tmp;
        rep(j,1,y) cin>>z,tmp.pb(z);
        mgc[x].pb(tmp);
    }
    rep(i,0,K) rep(j,1,n) f[i][j]=dfs(i,j);
    rep(j,0,V) rep(k,0,K) g[j][k]=-inf;
    g[0][0]=0;
    rep(i,1,n)
        rep(t,0,K)
            rep(k,0,K-t)
                rep(j,0,V-f[t][i]) g[j+f[t][i]][k+t]=max(g[j+f[t][i]][k+t],g[j][k]+v[i]);
    int ans=-inf;
    rep(j,0,V) rep(k,0,K) ans=max(ans,g[j][k]-j);
    cout<<ans<<"\n";
}
``````
::::
