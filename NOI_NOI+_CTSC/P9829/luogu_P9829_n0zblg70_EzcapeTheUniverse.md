我们定义**异色边**为形如 L-H 或者 H-L 类型的边，**同色边**为形如 H-H 或 L-L 类型的边。

通过读题，我们能够发现，走过一条异色边，则就不能**按照原边往回走了**（因为走过的点会变，原先是 L-H 现在是 H-H 了）。

通过这个观察，我们发现：如果存在这样的无限路径，则这个无限路径一定是**若干个异色边相连且最后闭环的边是同色边**。

不妨把同色边和异色边分离，假设存在一条同色边 $(u,v)$，那么其能够成为**闭环的边**，当且仅当在**异色边构成的图**中，存在一条 $0\to\dots\to u\to\dots\to v$ 的简单路径。这是因为我们从 $0$ 出发（题面规定），需要满足 *若干个异色边相连且最后闭环的边是同色边* 这个限制，也就是我们要有一条链使得链头是 $u$ 且链尾是 $v$，然后从起点出发可以到达这条链的链头，那么 *若干个异色边相连* 这个限制就完成了，最后只需要同色边 $(u,v)$ 收尾就行（可以抽象理解为树上的一条路径然后有一个点连了一条返祖边）。

那么问题转化为在**异色边构成的图**中，是否存在一条同色边 $(u,v)$，使得在这个图里有 $0\to\dots\to u\to\dots\to v$ 的简单路径。

我们对这个图构建 DFS 树，不难发现，如果在树上 $lca(u,v)$ 和 $u$ 或者 $v$ 在同一个点双里，那么就满足限制。

因为我们在从起点出发走的时候，已经走过了 $lca(u,v)$ 到 $u$ 这个路径，现在想要从 $u$ 走回 $v$，也就是我们在返回的过程中可以**绕开**之前走的路，这和点双恰好契合，所以我们用点双判断。

那么代码逻辑就很显然了，先分离异色边，构造 DFS 树，倍增处理这棵树的 lca，然后再跑 tarjan 构造圆方树，判断两个点是否在同一个点双内，就是看这两个点在圆方树上的简单路径是否经过同一个方点（就是他们的 lca 是一个方点）而且路径距离等于 2。

都是一些模块化的东西，总体还是很好写的。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define adde(a, b, c, d) (a)[b].push_back({c, (d)})
#define add(a, b, c) (a)[b].push_back(c)
const int N = 2e5 + 10, T = N << 1;
int DFS, top, RT, tot, n, m, et;
int dfn[N], low[N], stk[N], dep[N], fa[N][20], rt[N];
vector<pair<int, int>> lk[N];
vector<int> tr[T];
void tj(int u, int fid) {
  low[u] = dfn[u] = ++DFS;
  stk[++top] = u;
  for (pair<int, int> o : lk[u]) {
    int v = o.first, eid = o.second;
    if (!dfn[v]) {
      tj(v, eid);
      low[u] = min(low[u], low[v]);
      if (low[v] >= dfn[u]) {
        int id = ++tot;
        while (1) {
          int w = stk[top--];
          add(tr, id, w), add(tr, w, id);
          if (w == v) break;
        }
        add(tr, id, u), add(tr, u, id);
      }
    } else if (eid != (fid ^ 1)) low[u] = min(low[u], dfn[v]);
  }
}
void dfs(int u, int f) {
  rt[u] = 1;
  for (pair<int, int> o : lk[u]) {
    int v = o.first;
    if (v == f || rt[v]) continue;
    dep[v] = dep[u] + 1;
    fa[v][0] = u;
    dfs(v, u);
  }
}
int RT2, rt2[T], dep2[T], fa2[T][20];
void dfs2(int u, int f) {
  rt2[u] = 1;
  for (int v : tr[u]) {
    if (v == f || rt2[v]) continue;
    dep2[v] = dep2[u] + 1;
    fa2[v][0] = u;
    dfs2(v, u);
  }
}
int lca(int u, int v) {
  if (u == v) return u;
  if (dep[u] < dep[v]) swap(u, v);
  int dt = dep[u] - dep[v];
  for (int i = 19; ~i; i--)
    if ((dt >> i) & 1)
      u = fa[u][i];
  if (u == v) return u;
  for (int i = 19; ~i; i--)
    if (fa[u][i] != fa[v][i])
      u = fa[u][i], v = fa[v][i];
  return fa[u][0];
}
int lca2(int u, int v) {
  if (u == v) return u;
  if (dep2[u] < dep2[v]) swap(u, v);
  int dt = dep2[u] - dep2[v];
  for (int i = 19; ~i; i--)
    if ((dt >> i) & 1)
      u = fa2[u][i];
  if (u == v) return u;
  for (int i = 19; ~i; i--)
    if (fa2[u][i] != fa2[v][i])
      u = fa2[u][i], v = fa2[v][i];
  return fa2[u][0];
}
void cle() {
  for (int i = 1; i <= n; i++) {
    dfn[i] = low[i] = 0, lk[i].clear();
    dep[i] = rt[i] = 0;
    for (int j = 0; j < 20; j++)
      fa[i][j] = 0;
  }
  for (int i = 1; i <= tot; i++) {
    dep2[i] = rt2[i] = 0;
    tr[i].clear();
    for (int j = 0; j < 20; j++)
      fa2[i][j] = 0;
  }
  top = DFS = RT = RT2 = 0;
}
bool in(int u, int v) {
  int l = lca2(u, v);
  int d = dep2[u] + dep2[v] - 2 * dep2[l];
  return (d == 2 && l > n) || u == v;
}
void sol() {
  et = 1;
  cin >> n >> m;
  tot = n;
  string s;
  cin >> s;
  s = " " + s;
  vector<pair<int, int>> same;
  for (int i = 1; i <= m; i++) {
    int u, v;
    cin >> u >> v;
    ++u, ++v;
    if (s[u] == s[v]) same.push_back({u, v});
    else adde(lk, u, v, ++et), adde(lk, v, u, ++et);
  }
  tj(1, 0);
  dfs(1, 0);
  for (int j = 1; j < 20; j++)
    for (int i = 1; i <= n; i++)
      fa[i][j] = fa[fa[i][j - 1]][j - 1];
  for (int i = 1; i <= tot; i++)
    if (!rt2[i])
      ++RT2, dfs2(i, 0);
  for (int j = 1; j < 20; j++)
    for (int i = 1; i <= tot; i++)
      fa2[i][j] = fa2[fa2[i][j - 1]][j - 1];
  bool ok = false;
  for (pair<int, int> o : same) {
    int u = o.first, v = o.second;
    if (rt[u] != rt[1] || rt[v] != rt[1]) continue;
    int l = lca(u, v);
    if (in(l, v) || in(l, u)) ok = true;
    if (ok) break;
  }
  cout << (ok ? "yes\n" : "no\n");
  cle();
}
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int t;
  cin >> t;
  while (t--) sol();
  return 0;
}
```
