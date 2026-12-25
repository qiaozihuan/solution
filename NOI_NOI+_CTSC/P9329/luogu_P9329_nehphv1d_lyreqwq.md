建主席树，然后二分出最大的 $L$，只用银币能解决花费在 $[0, L]$ 的所有收费站。

然后看剩下的银币能解决多少收费为 $L + 1$ 的收费站。

主席树上二分不难做到 $O((n + q)\log V)$。

```cppp
# include <bits/stdc++.h>

using namespace std;

namespace lyre {
  constexpr int nmax = 100'100;
  constexpr int V = 1'000'000'000;
  constexpr int Lg = __lg(nmax) + 1;
  int n, m, q;
  vector<int> buc[nmax];
  pair<int, int> e[nmax];
  int dfn[nmax], par[nmax];
  int root[nmax];
  vector<int> G[nmax];
  pair<int, int> st[Lg][nmax];
  namespace seg {
    struct info {
      int cnt; long sum;
      constexpr info() : cnt(), sum() {}
      constexpr info(int c, long s) : cnt(c), sum(s) {}
      constexpr info operator+(info const &o) const
      { return info(cnt + o.cnt, sum + o.sum); }
      constexpr info operator-(info const &o) const
      { return info(cnt - o.cnt, sum - o.sum); }
      constexpr info operator*(int const x) const
      { return info(cnt * x, sum * x); }
    } tr[120 * nmax];
    int ch[2][120 * nmax], index = 0;
    void ins(int &u, int l, int r, int x) {
      auto pre = u; u = ++index;
      tr[u] = tr[pre] + info(1, x);
      ch[0][u] = ch[0][pre];
      ch[1][u] = ch[1][pre];
      if (l == r) return;
      auto mid = (l + r) / 2;
      if (x <= mid) ins(ch[0][u], l, mid, x);
      else ins(ch[1][u], mid + 1, r, x);
    }
    int find(int u, int v, int w, int l, int r, long k) {
      if (l == r) return l;
      auto mid = (l + r) / 2;
      auto t = tr[ch[0][u]].sum + tr[ch[0][v]].sum - 2 * tr[ch[0][w]].sum;
      if (k < t) return find(ch[0][u], ch[0][v], ch[0][w], l, mid, k);
      return find(ch[1][u], ch[1][v], ch[1][w], mid + 1, r, k - t);
    }
    info qsum(int u, int v, int w, int l, int r, int x, int y) {
      if (l == x && r == y) return tr[u] + tr[v] - tr[w] * 2;
      auto mid = (l + r) / 2;
      if (y <= mid) {
        return qsum(ch[0][u], ch[0][v], ch[0][w], l, mid, x, y);
      } else if (x > mid) {
        return qsum(ch[1][u], ch[1][v], ch[1][w], mid + 1, r, x, y);
      } else {
        return qsum(ch[0][u], ch[0][v], ch[0][w], l, mid, x, mid)
             + qsum(ch[1][u], ch[1][v], ch[1][w], mid + 1, r, mid + 1, y);
      }
    }
  }
  void search0(int x, int o) {
    static auto index = 0;
    dfn[x] = ++index, par[x] = o;
    st[0][dfn[x]] = make_pair(dfn[o], o);
    for (auto y : G[x]) {
      if (y == o) continue;
      search0(y, x);
    }
  }
  void search1(int x, int o) {
    root[x] = root[o];
    for (auto i : buc[x])
      seg::ins(root[x], 0, V, i);
    for (auto y : G[x]) {
      if (y == o) continue;
      search1(y, x);
    }
  }
  int lca(int x, int y) {
    if (x == y) return x;
    if ((x = dfn[x]) > (y = dfn[y])) swap(x, y);
    auto k = __lg(y - x++);
    return min(st[k][x], st[k][y - (1 << k) + 1]).second;
  }
  void main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> m >> q;
    for (int i = 1; i < n; ++i) {
      auto &[x, y] = e[i];
      cin >> x >> y;
      G[x].push_back(y);
      G[y].push_back(x);
    }
    search0(1, 0);
    for (int i = 0; i < __lg(n); ++i) {
      for (int j = 1; j + (1 << (i + 1)) - 1 <= n; ++j)
        st[i + 1][j] = min(st[i][j], st[i][j + (1 << i)]);
    }
    for (int i = 0; i < m; ++i) {
      int p, c;
      cin >> p >> c;
      auto [x, y] = e[p];
      if (par[y] == x) swap(x, y);
      buc[x].push_back(c);
    }
    search1(1, 0);
    for (int i = 0; i < q; ++i) {
      int u, v; long x, y;
      cin >> u >> v >> x >> y;
      auto w = lca(u, v);
      auto l = seg::find(root[u], root[v], root[w], 0, V, y) - 1;
      y -= seg::qsum(root[u], root[v], root[w], 0, V, 0, l).sum;
      auto r = seg::qsum(root[u], root[v], root[w], 0, V, l + 1, l + 1);
      auto t = min(r.cnt, int(y / (l + 1)));
      y -= 1l * t * (l + 1), x += t;
      x -= seg::qsum(root[u], root[v], root[w], 0, V, l + 1, V).cnt;
      cout << max(x, -1l) << '\n';
    }
  }
}

int main() { lyre::main(); }
```
