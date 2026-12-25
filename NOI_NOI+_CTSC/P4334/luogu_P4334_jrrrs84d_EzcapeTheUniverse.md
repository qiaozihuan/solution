省流：圆方树&桥树的超级结合。

先建圆方树和桥树，这里浅谈一下：

* 圆方树是我们在 tarjan 的过程中找到割点时，把这个新点双的编号和该点双内的所有点连接后所形成的一个树结构，那么我们可以称”点双“的点是方点，原图的点是圆点，在这道题中，我们要判断 $c$ 是否在 $a\to b$ 的路径上，那么也就是如果 $dist(a,b)=dist(a,c)+dist(b,c)$，那么满足条件，反之亦然，这一点我们可以在圆方树上倍增 lca 解决。

* 桥树就是我们在 tarjan 的过程中找到割边时，标记出来，然后再跑一遍 dfs 找边双，然后把每一个边双缩成一个点连接成一个树的结构，那么判断 $a\to b$ 的路径上是否受 $c\to d$ 的影响，我们只需要看 $a,b$ 是否在 $c$ 或 $d$ 的同一侧，这个我们可以跑一边 dfs 处理出 dfn 序后直接判就好。

  ```cpp
  (din[d] <= din[a] && din[a] <= dout[d]) ^ (din[d] <= din[b] && din[b] <= dout[d])
  //默认d的深度比c大，这两个条件要么全假，要么全真，只要亦或结果为1，说明a,b在d异侧
  ```

那么这道题运用上面这两点应用就过了，总时间复杂度 $O(n\log n)$。

代码有点丑陋。。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define adde(a, b, c, d) (a)[b].push_back({c, (d)})
#define add(a, b, c) (a)[b].push_back(c)
const int N = 1e5 + 10, E = 5e5 + 10, T = N + E;
int n, m, et = 1, tot, U[E], V[E];
vector<pair<int, int>> lk[N];
int low[N], dfn[N], DFS, stk[N], top;
bool bri[E << 1];
vector<int> vg[T], eg[N];
void tj(int u, int fid) {
  stk[++top] = u;
  low[u] = dfn[u] = ++DFS;
  int ch = 0;
  for (pair<int, int> o : lk[u]) {
    int v = o.first, eid = o.second;
    if (!dfn[v]) {
      ++ch;
      tj(v, eid);
      low[u] = min(low[u], low[v]);
      if (low[v] >= dfn[u]) {
        int id = ++tot;
        while (1) {
          int w = stk[top--];
          add(vg, id, w), add(vg, w, id);
          if (w == v) break;
        }
        add(vg, id, u), add(vg, u, id);
      }
      if (low[v] > dfn[u]) bri[eid] = bri[eid ^ 1] = 1;
    } else if (eid != (fid ^ 1)) low[u] = min(low[u], dfn[v]);
  }
  if (!ch && !fid) {
    int id = ++tot;
    add(vg, id, u), add(vg, u, id);
  }
}
//边双
int vis[N], RT;
void dfs(int u, int f) {
  vis[u] = RT;
  for (pair<int, int> o : lk[u]) {
    int v = o.first, eid = o.second;
    if (v == f || bri[eid] || vis[v]) continue;
    dfs(v, u);
  }
}
//点双
int RT2, rt[T], anc[T][20], dep[T];
void efs(int u, int f) {
  rt[u] = RT2;
  for (int v : vg[u]) {
    if (rt[v] || v == f) continue;
    anc[v][0] = u;
    dep[v] = dep[u] + 1;
    efs(v, u);
  }
}
int lca(int u, int v) {
  if (u == v) return u;
  if (dep[u] < dep[v]) swap(u, v);
  int dt = dep[u] - dep[v];
  for (int i = 19; ~i; i--)
    if ((dt >> i) & 1)
      u = anc[u][i];
  if (u == v) return u;
  for (int i = 19; ~i; i--)
    if (anc[u][i] != anc[v][i])
      u = anc[u][i], v = anc[v][i];
  return anc[u][0];
}
int dis(int a, int b) {
  int l = lca(a, b);
  return dep[a] + dep[b] - 2 * dep[l];
}
int din[N], dout[N], timer, ddep[N];
void ffs(int u, int f) {
  din[u] = ++timer;
  for (int v : eg[u]) {
    if (v == f || din[v]) continue;
    ddep[v] = ddep[u] + 1;
    ffs(v, u);
  }
  dout[u] = timer;
}
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n >> m;
  tot = n;
  for (int i = 1; i <= m; i++) {
    int u, v;
    cin >> u >> v;
    U[i] = u, V[i] = v;
    adde(lk, u, v, ++et), adde(lk, v, u, ++et);
  }
  for (int i = 1; i <= n; i++) 
    if (!dfn[i]) 
      top = 0, tj(i, 0);
  for (int i = 1; i <= n; i++) 
    if (!vis[i]) 
      ++RT, dfs(i, 0);
  for (int i = 1; i <= m; i++)
    if (vis[U[i]] ^ vis[V[i]])
      add(eg, vis[U[i]], vis[V[i]]),
      add(eg, vis[V[i]], vis[U[i]]);
  for (int i = 1; i <= tot; i++)
    if (!rt[i])
      ++RT2, efs(i, 0);
  for (int i = 1; i < 20; i++)
    for (int j = 1; j <= tot; j++)
      anc[j][i] = anc[anc[j][i - 1]][i - 1];
  for (int i = 1; i <= n; i++)
    if (!din[i])
      ffs(i, 0);
  int q;
  cin >> q;
  for (int i = 1; i <= q; i++) {
    int op;
    cin >> op;
    if (op == 1) {
      int a, b, u, v;
      cin >> a >> b >> u >> v;
      a = vis[a], b = vis[b];
      int c = vis[u], d = vis[v];
      if (a == b || c == d) cout << "yes\n";
      else {
        if (ddep[c] > ddep[d]) swap(c, d);
        if ((din[d] <= din[a] && din[a] <= dout[d]) ^ (din[d] <= din[b] && din[b] <= dout[d]))
          cout << "no\n";
        else
          cout << "yes\n";
      }
    } else {
      int a, b, c;
      cin >> a >> b >> c;
      if (dis(a, c) + dis(b, c) == dis(a, b))
        cout << "no\n";
      else
        cout << "yes\n";
    }
  }
  return 0;
}
```
