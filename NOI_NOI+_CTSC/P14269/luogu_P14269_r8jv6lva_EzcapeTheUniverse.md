观察一下图，我们发现 $n$ 个点，$n-1$ 条边，这说明原图是 **树**。

这个性质很可观，我们继续观察，于是发现一个很暴力的方法：

$O(n^2)$ 建图，每一条有向边 $(u, v)$ 表示 $u$ 能覆盖 $v$，那么我们跑 Tarjan 缩点，最后数每个入度 $= 0$ 的 SCC 的个数。

思路没毛病，但是 $O(n^2)$ 巨慢，其他的优化不了，于是我们从 **建图** 入手。

先建个模，把每个房间看成一个点，走廊看作一条连通 $u, v$ 且边权为 $w$ 的无向边。

我们发现，若存在边 $(u, v)$，当且仅当 $u$ 到 $v$ 的距离不超过 $d_u$（$d_u$ 和题面定义一样）。

那么我们综合一下信息：

* 原图是个树
* 把距离不超过 $d_u$ 的点对 $(u, v)$ 连边。

显然 **点分治**。

> 不会点分治怎么做的看这里：
>
> 我们做点分治是先找到以当前这个点为根的子树的 **重心**，这样就一分为二了，然后我们做一些操作，这里只处理跨过重心的询问，最后再把递归分治 **重心** 的邻居解决不跨过重心的询问，这样就是 $O(n \log n)$。

那么怎么应用呢。显然我们要预处理出来当前树到重心（下记为 $c$）的距离，然后我们要找到所有 **跨过 $c$ 的点对 $(u, v)$ 而且 $u, v$ 距离不超过 $d_u$ 的 $v$ 编号**。

我们考虑把得到的 *距离以及其编号* 存储下来并从小到大排序，这样我们每一个 $u$ 能连到的点一定是这个数组的 **前缀**，但是我们直接连内存肯定不行，于是我们考虑 **引入虚拟节点** $P_i$，每一次我们让 $u$ 连接 $P_i$，代表 $u$ 连接了 $v_1, v_2, \dots, v_i$，这样一来内存就优化了。

上面这个技巧就是 **前缀和** 的另一种应用。

连边：

```cpp
    int S = D.size();
    for (int i = 0; i < S; i++) {
      d2[i + 1] = D[i].first;
    }
    int B = gc;
    gc += S;//当前加入的虚拟节点+[1,n]的真实节点总和
    for (int i = 1; i <= S; i++) {
      int P = B + i, v = D[i - 1].second;
      gra[P].push_back(v); //保证P连接自己管辖的v
      if (i > 1) {
        gra[P].push_back(P - 1); //P连接之前的，保证连接的前缀性
      }
    }
    for (int i = 1; i <= S; i++) {
      int u = D[i - 1].second;
      long long rem = d[u] - d2[i];
        //dis(u,cen)+dis(cen,v)<=d[u]
        //dis(cen,v)<=d[u]-dis(u,cen)
      if (rem < 0) {
        continue;
      }
      int pos = upper_bound(d2 + 1, d2 + S + 1, rem) - d2 - 1; //找到合法的位置， [1,pos]就是我们要连接的点集
      if (pos < 0) {
        continue;
      }
      gra[u].push_back(B + pos);//我们建出来的图
    }
```

那么建完图之后，我们在这个图上跑 tarjan 缩点计数即可。

计算答案：

```cpp
   for (int i = 1; i <= n; i++) {
      if (!dfn[i]) {
        tarjan(i);
      }
    }
    for (int i = 1; i <= gc; i++) {
      if (dfn[i]) {
        for (int j : gra[i]) {
          if (dfn[j]) {
            if (bel[i] ^ bel[j]) {
              ++ind[bel[j]];
            }
          }
        }
      }
    }
    int ans = 0;
    for (int i = 1; i <= cnt; i++) {
      ans += (!ind[i]);
    }
    cout << ans;
```

时间复杂度：$O(n\log n)$。

空间复杂度：$O(n\log n)$。

总代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace A {
  const int N = 3e5 + 10;
  #define pil pair<int, long long>
  int n, gc;
  long long d[N];
  vector<pil> lk[N];
  void read() {
    cin >> n;
    gc = n;
    for (int i = 1; i <= n; i++) {
      cin >> d[i];
    }
    for (int i = 1; i < n; i++) {
      int u, v;
      long long w;
      cin >> u >> v;
      cin >> w;
      lk[u].push_back({v, w});
      lk[v].push_back({u, w});
    }
  }
}
namespace B {
  using namespace A;
  const int M = N * 19;
  #define pli pair<long long, int>
  vector<int> gra[M];
  int sz[N];
  long long d2[N];
  bool del[N];
  void dsize(int u, int f) {
    sz[u] = 1;
    for (pil o : lk[u]) {
      int v = o.first;
      if (v == f || del[v]) {
        continue;
      }
      dsize(v, u);
      sz[u] += sz[v];
    }
  }
  int dcen(int u, int f, int tot) {
    for (pil o : lk[u]) {
      int v = o.first;
      if (del[v] || v == f) {
        continue;
      }
      if (sz[v] > tot / 2) {
        return dcen(v, u, tot);
      }
    }
    return u;
  }
  void ddep(int u, int f, long long d, vector<pli> &di) {
    di.push_back({d, u});
    for (pil o : lk[u]) {
      int v = o.first;
      long long w = o.second;
      if (del[v] || v == f) {
        continue;
      }
      ddep(v, u, d + w, di);
    }
  }
  void calc(int node) {
    dsize(node, 0);
    int cen = dcen(node, 0, sz[node]);
    vector<pli> D;
    ddep(cen, 0, 0, D);
    sort(D.begin(), D.end());
    int S = D.size();
    for (int i = 0; i < S; i++) {
      d2[i + 1] = D[i].first;
    }
    int B = gc;
    gc += S;
    for (int i = 1; i <= S; i++) {
      int P = B + i, v = D[i - 1].second;
      gra[P].push_back(v);
      if (i > 1) {
        gra[P].push_back(P - 1);
      }
    }
    for (int i = 1; i <= S; i++) {
      int u = D[i - 1].second;
      long long rem = d[u] - d2[i];
      if (rem < 0) {
        continue;
      }
      int pos = upper_bound(d2 + 1, d2 + S + 1, rem) - d2 - 1;
      if (pos < 0) {
        continue;
      }
      gra[u].push_back(B + pos);
    }
    del[cen] = 1;
    for (pil o : lk[cen]) {
      if (del[o.first]) {
        continue;
      }
      calc(o.first);
    }
  }
}
namespace C {
  using namespace B;
  int low[M], dfn[M], DFS;
  int stk[M], top;
  bool ins[M];
  int cnt, bel[M];
  void tarjan(int u) {
    low[u] = dfn[u] = ++DFS;
    stk[++top] = u;
    ins[u] = 1;
    for (int v : gra[u]) {
      if (!dfn[v]) {
        tarjan(v);
        low[u] = min(low[u], low[v]);
      } else if (ins[v]) {
        low[u] = min(low[u], dfn[v]);
      }
    }
    if (low[u] == dfn[u]) {
      ++cnt;
      while (true) {
        int v = stk[top--];
        bel[v] = cnt;
        ins[v] = 0;
        if (v == u) {
          break;
        }
      }
    }
  }
  int ind[M];
  void run() {
    for (int i = 1; i <= n; i++) {
      if (!dfn[i]) {
        tarjan(i);
      }
    }
    for (int i = 1; i <= gc; i++) {
      if (dfn[i]) {
        for (int j : gra[i]) {
          if (dfn[j]) {
            if (bel[i] ^ bel[j]) {
              ++ind[bel[j]];
            }
          }
        }
      }
    }
    int ans = 0;
    for (int i = 1; i <= cnt; i++) {
      ans += (!ind[i]);
    }
    cout << ans;
  }
}
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  A::read();
  B::calc(1);
  C::run();
  return 0;
}
```
