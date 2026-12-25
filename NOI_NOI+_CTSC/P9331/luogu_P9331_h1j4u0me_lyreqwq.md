考虑 $X = 1$ 怎么做：设 $p_0 = n$，每次找最左的能到达 $p_{i - 1}$ 的点 $p_i$，直到 $p_i = 1$。

这启发我们从 $n$ 开始向左扩展，计算从每个点出发到 $n$ 的距离。从 $1$ 开始向右扩展同理。

具体地，对于 $x \in [L_i, R_i]$，可以用 $dis_x + 1$ 来更新 $dis_i$，同时建出 bfs 树。

现在我们有两棵 bfs 树，它们之间可能会有影响。

假设我们要先从 $X$ 到达 $n$，经过从 $X$ 到 $n$ 的反祖链上的点。简单推一下可以发现，在中途选一个不在反祖链上的点，一定不会优于先走到 $n$ 再选不在反祖链上的点。另一侧也同理。

于是只需要分别考虑先走到 $n$ 和先走到 $1$ 的两种情况。先走到其中一个端点，然后查询前缀 / 后缀向另一侧走的 $dis$ 最小值。

若 bfs 树有多种形态，要选择能向另一侧扩展的最远的。把 $dis$ 记成 pair 即可解决这个问题。

实现上，不需要树套树 / 序列分块，直接线段树优化建反图，然后 01bfs 就行了。

注意若 pair 的第一维相同，更新第二维时只能 push_back。因为后面可能有一个更优的值把 push_front 的复杂度卡爆。

```cpp
# include <bits/stdc++.h>

using namespace std;

namespace lyre {
  constexpr int nmax = 200'100;
  constexpr int inf = INT_MAX / 4;
  using pair = std::pair<int, int>;
  int n, q, index;
  int X[nmax], ans[nmax];
  struct interval {
    int l, r;
    constexpr interval() : l(inf), r(-inf) {}
    constexpr interval(int l, int r) : l(l), r(r) {}
  } v[2 * nmax];
  vector<pair> G[2 * nmax];
  pair f[2][2 * nmax];
  pair g[2][2 * nmax];
  bool vis[2 * nmax];
  int suff[nmax], preg[nmax];
  namespace seg {
    int tr[4 * nmax];
    void build(int u, int l, int r) {
      if (l == r) {
        tr[u] = l;
        return;
      }
      tr[u] = ++index;
      auto mid = (l + r) / 2;
      build(u << 1, l, mid);
      build(u << 1 | 1, mid + 1, r);
      G[tr[u << 1]].emplace_back(tr[u], 0);
      G[tr[u << 1 | 1]].emplace_back(tr[u], 0);
    }
    void ins(int u, int l, int r, int x, int y, int v) {
      if (l == x && r == y) {
        G[tr[u]].emplace_back(v, 1);
        return;
      }
      auto mid = (l + r) / 2;
      if (y <= mid) {
        ins(u << 1, l, mid, x, y, v);
      } else if (x > mid) {
        ins(u << 1 | 1, mid + 1, r, x, y, v);
      } else {
        ins(u << 1, l, mid, x, mid, v);
        ins(u << 1 | 1, mid + 1, r, mid + 1, y, v);
      }
    }
  }
  int solveR(pair (&g)[2 * nmax], int x) {
    if (g[x].second >= inf) return inf;
    return suff[g[x].second] + g[x].first;
  }
  int solveL(pair (&f)[2 * nmax], int x) {
    if (f[x].second <= 0) return inf;
    return preg[f[x].second] + f[x].first;
  }
  void calcL(pair (&f)[2 * nmax], pair s) {
    fill(f + 1, f + index + 1, pair(inf, 0));
    deque<int> q;
    f[1] = s;
    q.push_back(1), vis[1] = true;
    while (!q.empty()) {
      auto x = q.front();
      q.pop_front(), vis[x] = false;
      for (auto [y, w] : G[x]) {
        if (f[y].first > f[x].first + w) {
          f[y].first = f[x].first + w;
          f[y].second = max(f[x].second, v[y].r);
          if (!vis[y] && w) q.push_back(y), vis[y] = true;
          else if (!vis[y]) q.push_front(y), vis[y] = true;
        } else if (f[y].first == f[x].first + w) {
          if (f[y].second < max(f[x].second, v[y].r)) {
            f[y].second = max(f[x].second, v[y].r);
            if (!vis[y]) q.push_back(y), vis[y] = true;
          }
        }
      }
    }
  }
  void calcR(pair (&g)[2 * nmax], pair s) {
    fill(g + 1, g + index + 1, pair(inf, inf));
    deque<int> q;
    g[n] = s;
    q.push_back(n), vis[n] = true;
    while (!q.empty()) {
      auto x = q.front();
      q.pop_front(), vis[x] = false;
      for (auto [y, w] : G[x]) {
        if (g[y].first > g[x].first + w) {
          g[y].first = g[x].first + w;
          g[y].second = min(g[x].second, v[y].l);
          if (!vis[y] && w) q.push_back(y), vis[y] = true;
          else if (!vis[y]) q.push_front(y), vis[y] = true;
        } else if (g[y].first == g[x].first + w) {
          if (g[y].second > min(g[x].second, v[y].l)) {
            g[y].second = min(g[x].second, v[y].l);
            if (!vis[y]) q.push_back(y), vis[y] = true;
          }
        }
      }
    } 
  }
  void check(int x, int y) {
    suff[n] = f[x][n].first;
    for (int i = n - 1; i >= 1; --i)
      suff[i] = min(suff[i + 1], f[x][i].first);
    preg[1] = g[y][1].first;
    for (int i = 2; i <= n; ++i)
      preg[i] = min(preg[i - 1], g[y][i].first);
    for (int i = 1; i <= q; ++i) {
      ans[i] = min(ans[i], solveL(f[x], X[i]));
      ans[i] = min(ans[i], solveR(g[y], X[i]));
    }
  }
  void main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n, index = n;
    seg::build(1, 1, n);
    for (int i = 1; i <= n; ++i) {
      cin >> v[i].l >> v[i].r;
      seg::ins(1, 1, n, v[i].l, v[i].r, i);
    }
    cin >> q;
    for (int i = 1; i <= q; ++i)
      cin >> X[i];
    fill(ans + 1, ans + n + 1, inf);
    calcL(f[0], pair(0, 0)), calcL(f[1], pair(1, v[1].r));
    calcR(g[0], pair(0, inf)), calcR(g[1], pair(1, v[n].l));
    check(0, 0), check(0, 1), check(1, 0), check(1, 1);
    for (int i = 1; i <= q; ++i)
      cout << (ans[i] < inf ? ans[i] : -1) << '\n';
  }
}

int main() { lyre::main(); }
```
