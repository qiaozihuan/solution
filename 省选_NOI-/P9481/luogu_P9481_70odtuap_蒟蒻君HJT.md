考虑 $\operatorname{dis}(x,y)$，当 $x$ 与 $y$ 不存在祖先后代关系的时候，$x$ 一定是先跑到 $\operatorname{lca}(x,y)$，再想办法到 $y$。这个问题几乎和计算从 $\operatorname{lca}(x,y)$ 到 $y$ 的最短路等价。当我们求出所有 $\operatorname{dis}(x,y)$，其中 $x$ 是 $y$ 的祖先或后代之后，就可以换根 dp 求出所有 $\operatorname{dis}(x,y)$ 之和。 

记 $d_x$ 表示 $1$ 到 $x$ 的距离。

这样一来我们需要求的点对数量就只有 $\mathcal{O}(n2^n)$。

枚举 $x$。记 $dis_v$ 为 $x$ 到 $v$ 的最短路。此时有用的点只有 $x$ 子树内的点和 $x$ 的祖先，后者容易求出（只能往上跑）。

对于前者的某个 $v$，考虑 $x$ 到 $v$ 的最短路的路径一定是先往上走若干步，再走一次第二类道路往下跳，再往上走若干步，再走一次第二类道路往下跳······再走一次第二类道路往下跳，最后往上走若干步。“若干”可以为 $0$。考虑每次走第二类道路的起点一定单调严格下移（否则一定不是最短路），所以如果把“往上走若干步”看成一步的话，总步数为 $w=\mathcal{O}(n)$ 级别。

直接暴力循环 $w$ 轮，进行松弛操作。用第二类道路松弛是简单的，把第二类道路挂在下面的那个点上，设其为 $(a,b,c)$，则令 $dis_b \leftarrow \min(dis_b,dis_a+c)$ 即可。

用第一类道路松弛的条件：$a$ 为 $b$ 的祖先。$dis_a\leftarrow\min(dis_a,dis_b+d_b-d_a)$，所以 dfs 求出 a 子树中最小的 $dis_b+d_b$ 即可。

实现里每一轮同时按顺序进行了两类松弛，因此跑 $19$ 轮肯定就够了。

时间复杂度：$\mathcal{O}(n^22^n)$，空间复杂度：$\mathcal{O}(n2^n)$。

code

```cpp
#include <bits/stdc++.h>
const long long inf = 1e18;
int n, m, fa[262144], dep[262144], cnt[262144];
long long d[262144], Dis[262144][18], dis[262144];
std::vector <int> vc[262144];
struct edge{
  int to, len;
};
std::vector <edge> cv[262144];
int tot = 0, df[262144];
long long mi[262144];
long long ans = 0ll, dp[262144];
const long long mod = 998244353;
void dfs1(int x){
  for(auto v : vc[x]){
    d[v] = d[x] + d[v];
    dep[v] = dep[x] + 1;
    dfs1(v);
  }
  return ;
}
void dfs2(int x){
  df[++tot] = x;
  if(tot != 1) dis[x] = inf;
  for(auto v : vc[x]) dfs2(v);
  return ;
}
void dfs4(int x, int u){
  if(Dis[x][dep[u]] != inf){
    dp[u] -= Dis[x][dep[u]];
    dp[u] %= mod;
    if(dp[u] < 0ll) dp[u] += mod;
    --cnt[u];
  }
  for(auto v : vc[x]) dfs4(v, u);
  return ;
}
void dfs5(int x, int u){
  if(Dis[x][dep[u]] != inf){
    dp[u] += Dis[x][dep[u]];
    dp[u] %= mod;
    ++cnt[u];
  }
  for(auto v : vc[x]) dfs5(v, u);
  return ;
}
void dfs3(int x){
  ans += dp[x];
  ans %= mod;
  int t = x;
  while(t){
    t = fa[t];
    if(t) ans += 1ll * cnt[t] * (d[x] - d[t]) + dp[t], ans %= mod;
  }
  if(!vc[x].size()) return ;
  int v1 = vc[x][0], v2 = vc[x][1];
  dfs4(v1, x);
  dfs3(v1);
  dfs5(v1, x);
  dfs4(v2, x);
  dfs3(v2);
  dfs5(v2, x);
  return ;
}
int main(){
  scanf("%d%d", &n, &m);
  for(int i = 2; i <= (1 << n) - 1; ++i){
    scanf("%lld", &d[i]);
    fa[i] = i / 2;
    vc[fa[i]].push_back(i);
  }
  for(int i = 1; i <= m; ++i){
    int a, b, c;
    scanf("%d%d%d", &a, &b, &c);
    cv[b].push_back((edge){a, c});
  }
  dfs1(1);
  for(int u = 1; u <= (1 << n) - 1; ++u){
    int t = u;
    while(t){
      dis[t] = d[u] - d[t];
      t = fa[t]; 
    }
    tot = 0;
    dfs2(u);
    for(int w = 0; w <= 18; ++w){
      for(int i = 1; i <= tot; ++i){
        for(auto e : cv[df[i]])
          dis[df[i]] = std::min(dis[df[i]], dis[e.to] + 1ll * e.len);
        mi[df[i]] = inf;
      }
      for(int i = tot; i >= 2; --i){
        mi[df[i]] = std::min(mi[df[i]], d[df[i]] + dis[df[i]]);
        if(mi[df[i]] != inf) dis[df[i]] = std::min(dis[df[i]], mi[df[i]] - d[df[i]]);
        mi[fa[df[i]]] = std::min(mi[fa[df[i]]], mi[df[i]]);
      }
    }
    for(int i = 1; i <= tot; ++i){
      if(dis[df[i]] == inf) Dis[df[i]][dep[u]] = inf;
      else {
        Dis[df[i]][dep[u]] = dis[df[i]], ++cnt[u];
        dp[u] += dis[df[i]];
        dp[u] %= mod;
      }
    }
  }
  dfs3(1);
  printf("%lld\n", ans);
  return 0;
}
```
