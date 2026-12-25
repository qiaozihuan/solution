树形 DP、拆贡献。

## 题意

已知一棵有 $n$ 个点的树，有 $q$ 次询问，每次给定两个节点 $(u,v)$，求有多少中不同的非空的**连通**子图与 $u$ 到 $v$ 的路径有交。

## 思路

对于一棵树，子图是一片森林，而连通子图一定也是一棵树，所以它有一个根节点，我们可以根据根节点来划分贡献。

可以将 $u\leadsto v$ 拆成 $u\leadsto {\rm LCA}(u,v)\leadsto v$，对于在 $u\leadsto {\rm LCA}(u,v)$ 除了 ${\rm LCA}(u,v)$ 的所有点可以统计出来以此点 $x$ 为根的连通子图数量，${\rm LCA}(u,v)\leadsto v$ 除了 ${\rm LCA}(u,v)$ 的所有点同理。

这可以简单的树形 DP 计算出来，设 $f_u$ 表示以 $u$ 为根的方案数，则有转移式

$$
f_u=\prod_{v\in {\rm son}(u)}(f_v+1)
$$

接下来只剩下 ${\rm LCA}(u,v)$ 的贡献，此时我们要算出来包含这个点的连通子图数量，而不单单以此点为根。

考虑算出来从 $u$ 的父亲到 $u$ 的方案数 $g_u$ 然后 $f_u\times(g_u+1)$ 即为贡献。

考虑如何计算 $g_u$，由于我们需要当前节点的兄弟的状态，所以不妨在处理 $u \leftrightarrow v$ 的时候来转移 $v$。则有转移

$$
g_v=(g_u+1)\prod_{w\in {\rm son}(u)\land w\ne v}(f_w+1)
$$

可以用前后缀乘积优化。

对于查询来说，不必遍历路径累加，而是对于边 $u \leftrightarrow v$，然后把 $u$ 到根的贡献加到 $v$ 上，做树上前缀和可以做到线性。

::::success[代码]

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int N=100010,LOG=20,MOD=998244353;
int n,q,T;
vector<int> son[N];
int fa[LOG][N],dep[N],ord[N],tot;
long long f[N],h[N],g[N],pre[N];
int lca(int u,int v)
{
  if(dep[u]<dep[v])swap(u,v);
  for(int i=LOG-1; i>=0; --i)
    if(dep[u]-(1<<i)>=dep[v])u=fa[i][u];
  if(u==v)return u;
  for(int i=LOG-1; i>=0; --i)
    if(fa[i][u]!=fa[i][v])
    {
      u=fa[i][u];
      v=fa[i][v];
    }
  return fa[0][u];
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>T;
  while(T--)
  {
    cin>>n>>q;
    for(int i=1; i<=n; ++i)son[i].clear();
    fa[0][1]=0;
    dep[1]=0;
    for(int i=2; i<=n; ++i)
    {
      cin>>fa[0][i];
      son[fa[0][i]].push_back(i);
      dep[i]=dep[fa[0][i]]+1;
    }
    for(int j=1; j<LOG; ++j)
      for(int i=1; i<=n; ++i)
        fa[j][i]=fa[j-1][fa[j-1][i]];
    tot=0;
    ord[++tot]=1;
    for(int i=1; i<=tot; ++i)
      for(int v:son[ord[i]])
        ord[++tot]=v;
    for(int i=n; i>=1; --i)
    {
      int u=ord[i];
      f[u]=1;
      for(int v:son[u])
        f[u]=f[u]*(f[v]+1)%MOD;
    }
    h[1]=0;
    for(int i=1; i<=n; ++i)
    {
      int u=ord[i],k=son[u].size();
      vector<long long> pre1(k+1),suf(k+1);
      pre1[0]=1;
      suf[k]=1;
      for(int j=0; j<k; ++j)
        pre1[j+1]=pre1[j]*(f[son[u][j]]+1)%MOD;
      for(int j=k-1; j>=0; --j)
        suf[j]=suf[j+1]*(f[son[u][j]]+1)%MOD;
      g[u]=f[u]*(1+h[u])%MOD;
      for(int j=0; j<k; ++j)
      {
        int v=son[u][j];
        h[v]=(1+h[u])*pre1[j]%MOD*suf[j+1]%MOD;
      }
    }
    for(int i=1; i<=n; ++i)
    {
      int u=ord[i];
      pre[u]=(pre[fa[0][u]]+f[u])%MOD;
    }
    while(q--)
    {
      int u,v;
      cin>>u>>v;
      int z=lca(u,v);
      long long ans=(pre[u]+pre[v]-2*pre[z]+g[z])%MOD;
      cout<<(ans+MOD)%MOD<<'\n';
    }
  }
  return 0;
}
```

::::
