从输出方案的角度考虑。若 $i \neq j$ 第 $i$ 个人必须在第 $j$ 人之前出发的充要条件是，$W_i$ 在从 $W_j$ 到 $H_j$ 的路径上。大力建图然后跑拓扑排序，若存在环则无解，否则拓扑序就是答案。期望得分 $50$。

考虑优化建图。考虑重链剖分之后上线段树优化，但这将一条链拆成 $O(\log n)$ 段，每段拆成 $O(\log n)$ 个线段树结点，有 $O(n \log^2 n)$ 级别的边数，看上去很难过。不过注意到不需要计数，重边不会产生影响，于是将线段树换为 ST 表即可。直接树上倍增是差不多的。

需要注意的是直接将代表 $W_i$ 到 $H_i$ 的一堆连向 $i$ 会爆，因为充要条件其实是 $i \neq j$，这样搞会得到一个 $(i, W_i)$ 的二元环，连边的路径实际上不能包括 $W_i$。

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
typedef long long LL;
typedef unsigned long long ull;
typedef pair<int, int> pii;
const int N = 2e5 + 5;

int n, m; vector<int> t[N];

// 树剖
int cnt, dfn[N], dep[N], fa[N], top[N], siz[N], wc[N];
void Dfs1(int u, int f) {
  siz[u] = 1, dep[u] = dep[fa[u] = f] + 1;
  for (int v : t[u]) if (v != f) {
    Dfs1(v, u), siz[u] += siz[v];
    if (siz[v] > siz[wc[u]]) wc[u] = v;
  }
}
void Dfs2(int u, int tp) {
  top[u] = tp, dfn[u] = ++cnt; if (wc[u]) Dfs2(wc[u], tp);
  for (int v : t[u]) if (v != fa[u] && v != wc[u]) Dfs2(v, v);
}

// ST 表优化建图
vector<int> e[N * 20], ans;
int tot, id[N], st[20][N], deg[N * 20];
void Add(int u, int v) { e[u].push_back(v), ++deg[v]; }
void Get(int l, int r, int x, int y) {
  if (l == y) ++l; if (r == y) --r;
  if (l > r) return ; int k = __lg(r - l + 1);
  Add(st[k][l], x), Add(st[k][r - (1 << k) + 1], x);
}
void Sol(int u, int v, int x, int y) {
  while (top[u] != top[v]) {
    if (dep[top[u]] < dep[top[v]]) swap(u, v);
    Get(dfn[top[u]], dfn[u], x, y), u = fa[top[u]];
  }
  if (dfn[u] < dfn[v]) swap(u, v);
  Get(dfn[v], dfn[u], x, y);
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n >> m;
  F(i, 1, n - 1) {
    int u, v; cin >> u >> v;
    t[u].push_back(v), t[v].push_back(u);
  }
  Dfs1(1, 0), Dfs2(1, 1);
  F(i, 1, m) id[i] = ++tot;
  F(i, 1, n) st[0][i] = ++tot;
  F(i, 1, 18) for (int j = 1; j + (1 << i) - 1 <= n; ++j)
    st[i][j] = ++tot,
    Add(st[i - 1][j], st[i][j]),
    Add(st[i - 1][j + (1 << i - 1)], st[i][j]);
  F(i, 1, m) {
    int u, v; cin >> u >> v;
    Add(id[i], st[0][dfn[u]]);
    Sol(u, v, id[i], dfn[u]);
  }
  // 跑拓扑排序
  queue<int> q;
  F(i, 1, tot) if (!deg[i]) q.push(i);
  while (!q.empty()) {
    int u = q.front(); q.pop();
    if (u <= m) ans.push_back(u);
    for (int v : e[u]) if (!--deg[v]) q.push(v);
  }
  F(i, 1, tot) if (deg[i])
    return cout << "No\n", 0;
  cout << "Yes\n";
  for (int u : ans) cout << u << " ";
  return 0;
}
```
