我们考虑按路径长度递增顺序逐渐加入每一条路径。  
那么只需考虑后加入的路径把前面路径包含的情况。

一个巧妙的转化：  
先将树看成 $n$ 个孤立点，每次加入一条路径再将这条路径上的边连上。

那么：一条加入的路径和前面所有路径无交或将其包含等价于加入新边后，路径所在连通块大小等于路径长度。

否则两路径必然有交且不包含。

具体实现用并查集写一个路径压缩即可。

复杂度 $O(n\alpha(n))$。

```cpp
struct DSU
{
  ve<int>f,g;
  DSU(int n){f.assign(n,0),g.assign(n,1),sd iota(all(f),0);}
  il int F(int x){return f[x]^x?f[x]=F(f[x]):x;}
  il void _M(int u,int v){if((u=F(u))^(v=F(v))) f[u]=v,g[v]+=g[u];}
  il bool _Q(int u,int v){return F(u)==F(v);}
  il int op[](int u){return g[F(u)];}
};
il void Solve()
{
  int n,m;rd(n),rd(m);
  ve<ve<int>>G(n);
  for(int u,v,i=1;i<n;++i) rd(u),rd(v),--u,--v,G[u].pb(v),G[v].pb(u);
  ve<int>sz(n),fa(n),d(n),h(n,-1),t(n);
  sd function<void(int,int)>dfs_1=[&](int u,int p)
  {
    sz[u]=1,fa[u]=p,d[u]=d[p]+1;
    for(int v:G[u]) if(v^p) {
      dfs_1(v,u),sz[u]+=sz[v];
      if(!~h[u]||sz[v]>sz[h[u]]) h[u]=v;
    }
  };
  dfs_1(0,0);
  sd function<void(int,int)>dfs_2=[&](int u,int p)
  {
    if(~h[u]) t[h[u]]=t[u],dfs_2(h[u],u);
    for(int v:G[u]) if(v^p&&v^h[u]) dfs_2(t[v]=v,u);
  };
  dfs_2(0,0);
  auto LCA=[&](int u,int v)
  {
    for(;t[u]^t[v];u=fa[t[u]]) {
      if(d[t[u]]<d[t[v]]) sd swap(u,v);
    }
    return d[u]<d[v]?u:v;
  };
  ve<sd array<int,4>>e(m);
  for(auto&f:e) rd(f[1]),rd(f[2]),--f[1],--f[2],f[3]=LCA(f[1],f[2]),f[0]=d[f[1]]+d[f[2]]-2*d[f[3]]+1;
  sd stable_sort(all(e));
  DSU S(n);
  for(auto[len,u,v,lca]:e) {
    for(u=S.F(u);d[lca]<d[u];) {
      S._M(u,fa[u]),u=S.F(u);
    }
    for(v=S.F(v);d[lca]<d[v];) {
      S._M(v,fa[v]),v=S.F(v);
    }
    if(len!=S[u]) {
      wrt("No");
      return;
    }
  }
  wrt("Yes");
  return;
}
```

[$\color{green}{\checkmark}$](https://www.luogu.com.cn/record/148570146)
