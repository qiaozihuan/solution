并非紫题吧。

很显然，这个跳的过程就是从起点开始，每次在可以到达的点之间找到一个最高的，直到能够跳到终点。

注意到每次能够到达的集合是不断增加的，那么这就可以理解成一颗树。又因为直接去做并不好做，启发我们做点预处理。

显然可以毛毛虫做火箭可持久化并查集，但是没必要。

一个非常典的 Trick 就是排个序然后连边建树（本质上就是 Kruskal 重构树）。这里我们把每个位置按照值从小到大排完序后，往四周连边。这一环节可以维护一个并查集快速找到一个集合的根。此时记我们建出来的树上的点 $u$ 的父亲为 $fa_u$。考虑倍增求出仅仅跳一次能够到达最浅的父亲，记为 $fa'_u$。

思考查询怎么做。本质上就是一直跳 $fa'$ 使得起点和终点在同一个子树内，直接倍增即可。

时间复杂度：$\operatorname{O}((n + q) \log n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; i++)
#define per(i, x, y) for (int i = x; i >= y; i--)
#define chkmax(x, y) (x = max(x, y))
#define chkmin(x, y) (x = min(x, y))
// #define int long long
using namespace std;

const int MAXN = 3e5 + 5;
const int KD[4][2] = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};

int h, w, L, q;
vector<vector<int>> a;

int getid(int x, int y) { return (x - 1) * w + y; }
pair<int, int> getpos(int id) { return {(id - 1) / w + 1, (id - 1) % w + 1}; }

int p[MAXN];
int Fa[MAXN];
vector<int> e[MAXN];
int Find(int x) { return Fa[x] == x ? x : Fa[x] = Find(Fa[x]); }
bool vis[MAXN];

int f[MAXN][26], dep[MAXN];
int _f[MAXN][26];
void dfs(int u, int fa) {
  f[u][0] = fa, dep[u] = dep[fa] + 1;
  rep(i, 0, 20) f[u][i + 1] = f[f[u][i]][i];
  int now = u;
  per(i, 20, 0) {
    if (f[now][i] && a[getpos(f[now][i]).first][getpos(f[now][i]).second] - a[getpos(u).first][getpos(u).second] <= L) {
      now = f[now][i];
    }
  }
  if (now != u) {
    _f[u][0] = now;
    rep(i, 0, 20) _f[u][i + 1] = _f[_f[u][i]][i];
  }
  for (int v : e[u]) {
    if (v == fa) continue;
    dfs(v, u);
  }
}
int lca(int u, int v) {
  if (dep[u] < dep[v]) swap(u, v);
  per(i, 20, 0) if ((dep[u] - dep[v]) >> i & 1) u = f[u][i];
  if (u == v) return u;
  per(i, 20, 0) if (f[u][i] != f[v][i]) u = f[u][i], v = f[v][i];
  return f[u][0];
}

signed main() {
#ifndef ONLINE_JUDGE
  freopen(".in", "r", stdin);
#endif
  cin.tie(0)->ios::sync_with_stdio(0);
  cin >> h >> w >> L;
  a.resize(h + 1, vector<int>(w + 1, 0));
  rep(i, 1, h * w) p[i] = i, Fa[i] = i;
  rep(i, 1, h) rep(j, 1, w) cin >> a[i][j];
  sort(p + 1, p + 1 + h * w, [](int x, int y) {
    return a[getpos(x).first][getpos(x).second] < a[getpos(y).first][getpos(y).second];
  });
  rep(i, 1, h * w) {
    rep(j, 0, 3) {
      int x = getpos(p[i]).first, _x = x + KD[j][0];
      int y = getpos(p[i]).second, _y = y + KD[j][1];
      vis[p[i]] = 1;
      if (_x >= 1 && _x <= h && _y >= 1 && _y <= w) {
        if (vis[getid(_x, _y)]) {
          if (Find(getid(_x, _y)) != p[i]) {
            e[p[i]].push_back(Find(getid(_x, _y)));
            Fa[Find(getid(_x, _y))] = p[i];
          }
        }
      }
    }
  }
  dfs(p[h * w], 0);
  for (cin >> q; q--;) {
    int sx, sy, tx, ty;
    cin >> sx >> sy >> tx >> ty;
    int u = getid(sx, sy);
    int rt = lca(u, getid(tx, ty));
    if (rt == u) {
      cout << 1 << '\n';
      continue;
    }
    int now = u, ans = 0;

    per(j, 20, 0) {
      if (_f[now][j] && dep[_f[now][j]] > dep[rt]) {
        now = _f[now][j], ans += 1ll << j;
      }
    }
    if (_f[now][0] && dep[_f[now][0]] <= dep[rt]) {
      cout << ans + 1 << '\n';
    } else {
      cout << -1 << '\n';
    }
  }
  return 0;
}
// 1
```
