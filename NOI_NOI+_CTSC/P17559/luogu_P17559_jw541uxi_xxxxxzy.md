搞笑题，哈哈哈。

考虑一棵树可能有一个或者两个重心，我们发现，一次操作不会改变树的重心数量，因此如果两棵树重心个数不等肯定无解，接下来讨论：

+ 如果只有一个重心：那么有解的条件就是两棵树删掉重心后树可以匹配同构，把树哈希弄出来排个序即可。
+ 否则，两棵树一定可以操作同构，合法性构造如下：
	+ 我们不寻找中间状态，直接匹配。具体来说先把树分为两棵大小为一半的树分别匹配，下面考虑一侧的子树匹配，另一侧同理。
    + 我们给子树的点直接找一个任意的匹配关系 $x \to p_x$，特别地根节点需要相互对应。以根节点为根找出每个点的父亲。对于每个 $S$ 的点 $x$，设 $p_x$ 的父亲为 $p_y$，把 $x$ 节点移动到 $y$ 节点下方即可。

分析一下操作次数，把一个重心挪动到 $x$ 需要一次操作，把 $x$ 连到 $y$ 下方需要一次操作，总共操作 $2n-\epsilon $，在二中心点的菊花和链之间的互相操作取到极限。时间复杂度 $O(n \log n)$，瓶颈在 set。

还是给个代码。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define Debug(fmt, args...) fprintf(stderr, "(func %s, line #%d): " fmt, __func__, __LINE__, ##args), fflush(stderr)
#define debug(fmt, args...) fprintf(stderr, fmt, ##args), fflush(stderr)
#define ll long long
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define pii pair<int, int>
#define mp make_pair
#define pb push_back 
#define eb emplace_back
#define ld lower_bound
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define drep(i, a, b) for (int i = (a); i >= (b); i--)
#define U(i, a, b) for (int i = (a); i < (b); i++)
#define ud upper_bound
#define mem(s, k) memset(s, k, sizeof(s))
#define fi first
#define se second
#define ull unsigned long long
#define vi vector <int>
#define fv inline void
#define fn inline static
#define sz(x) (int)(x.size())
#define bp(x) __builtin_popcount(x)
using u8 = unsigned char; using u16 = unsigned short; using u32 = unsigned; using u64 = unsigned ll;
using i16 = short; using i32 = int; using i64 = ll; using db = long double;
using namespace std;
const i32 N = 5e5 + 5;
set <i32> G[2][N];
i32 n, u, v, tp, fat[N], siz[2][N], rt[2][2];
vector <array <i32, 3> > A;
fv flush() {
  while (tp < A.size()) {
    auto [u, v, w] = A[tp++];
    G[0][u].erase(v), G[0][v].erase(u), G[0][u].insert(w), G[0][w].insert(u);
  }
}
fv operate(i32 u, i32 v, i32 w) { A.pb({u, v, w}); }
fv dfs(i32 o, i32 u, i32 fa) {
  i32 mx = 0; siz[o][u] = 1;
  for (i32 v : G[o][u]) {
    if (v == fa) continue;
    dfs(o, v, u);
    siz[o][u] += siz[o][v], mx = max(mx, siz[o][v]);
  }
  mx = max(mx, n - siz[o][u]);
  if (mx <= n / 2) {
    if (rt[o][0] == -1) rt[o][0] = u;
    else rt[o][1] = u;
  }
}
u64 val, C, f[2][N], g[2][N], siz0[2][N], pos[2], mat[N], revmat[N];
u64 shift(u64 x) { x ^= val, x ^= (x >> 5), x ^= (x << 3), x ^= (x >> 9), x ^= (x << 3); return x + 1145141919810893ull; }
fv dfs1(i32 o, i32 u, i32 fa) {
  f[o][u] = C, siz0[o][u] = 1;
  for (i32 v : G[o][u]) if (v ^ fa) dfs1(o, v, u), siz0[o][u] += siz0[o][v], f[o][u] += shift(f[o][v]);
}
fv dfs2(i32 o, i32 u, i32 fa) {
  for (i32 v : G[o][u]) if (v ^ fa) g[o][v] = f[o][v] + shift(g[o][u] - shift(f[o][v])), dfs2(o, v, u);
  if (g[o][u] > g[o][pos[o]]) pos[o] = u;
}
vi H[2];
fn bool cmp0(i32 x, i32 y) { return g[0][x] < g[0][y]; }
fn bool cmp1(i32 x, i32 y) { return g[1][x] < g[1][y]; }
fv dfs3(i32 o, i32 u, i32 fa) { H[o].pb(u); for (i32 v : G[o][u]) if (v ^ fa) dfs3(o, v, u); }
mt19937_64 rd(time(0));
fv dfsMatch(i32 u0, i32 u1, i32 fa0, i32 fa1) {
  // cerr << "dfs " << u0 << " " << u1 << " " << G[0][u0].size() << " " << G[1][u1].size() << "\n";
  vi e[2]; mat[u0] = u1;
  for (i32 x : G[0][u0]) if (x != fa0) e[0].pb(x);
  for (i32 x : G[1][u1]) if (x != fa1) e[1].pb(x);
  sort(e[0].begin(), e[0].end(), cmp0);
  sort(e[1].begin(), e[1].end(), cmp1);
  i32 pos = 0;
  for (i32 v0 : e[0]) {
    i32 v1 = e[1][pos++];
    mat[v0] = v1, dfsMatch(v0, v1, u0, u1);
  }
}
fv solve1() {
  i32 rt1 = rt[0][0], rt2 = rt[1][0]; C = rd(), val = rd();
  if (G[0][rt1].size() != G[1][rt2].size()) return cout << "No\n", void();
  vector <tuple <u64, i32, i32> > S[2];
  mat[rt1] = rt2, revmat[rt2] = rt1;
  for (i32 v : G[0][rt1]) pos[0] = 0, dfs1(0, v, rt1), g[0][v] = f[0][v], dfs2(0, v, rt1), S[0].pb({g[0][pos[0]], siz0[0][v], v});
  for (i32 v : G[1][rt2]) pos[1] = 0, dfs1(1, v, rt2), g[1][v] = f[1][v], dfs2(1, v, rt2), S[1].pb({g[1][pos[1]], siz0[1][v], v});
  sort(S[0].begin(), S[0].end()), sort(S[1].begin(), S[1].end());
  U (i, 0, S[0].size()) {
    auto [a, b, c] = S[0][i]; auto [d, e, f] = S[1][i];
    if (a != d || b != e) return cout << "No\n", void();
    i32 x = c, y = f;
    H[0].clear(), dfs3(0, x, rt1), H[1].clear(), dfs3(1, y, rt2);
    sort(H[0].begin(), H[0].end(), cmp0), sort(H[1].begin(), H[1].end(), cmp1);
    U (j, 0, H[0].size()) mat[H[0][j]] = H[1][j], revmat[H[1][j]] = H[0][j];
    operate(rt1, x, revmat[y]), flush(), x = revmat[y];
    U (j, 0, H[0].size()) mat[H[0][j]] = 0, revmat[H[1][j]] = 0;
    dfsMatch(x, y, rt1, rt2);
  }
  flush();
  cout << "Yes\n" << A.size() << "\n";
  for (auto [x, y, z] : A) cout << x << " " << y << " " << z << "\n";
  rep (i, 1, n) cout << mat[i] << " ";
  cout << "\n";
}
vi S[2];
fv DFS(i32 o, i32 u, i32 fa) {
  S[o].pb(u); if (o) fat[u] = fa;
  for (i32 v : G[o][u]) if (v ^ fa) DFS(o, v, u);
}
i32 p[N], revp[N], vis[N];
i32 Rt, now;
fv move(i32 x) { if (now ^ x) operate(Rt, now, x), now = x; }
fv match(i32 u, i32 fa, bool f = 0) {
  if (f) {
    i32 nxt = revp[fat[p[u]]];
    if (nxt != fa) move(u), operate(u, fa, nxt);
  }
  for (i32 v : G[0][u]) {
    if (v == fa || !vis[v]) continue;
    match(v, u, 1);
  }
}
i32 maxc = 0;
fv solve2() {
  S[0].clear(), S[1].clear();
  DFS(0, rt[0][0], rt[0][1]), DFS(1, rt[1][0], rt[1][1]);
  U (i, 0, S[0].size()) p[S[0][i]] = S[1][i], revp[S[1][i]] = S[0][i], vis[S[0][i]] = 1;
  Rt = rt[0][1], now = rt[0][0], match(rt[0][0], rt[0][1]),  move(rt[0][0]);
  for (i32 x : S[0]) vis[x] = 0; flush();
  S[0].clear(), S[1].clear(), swap(rt[0][0], rt[0][1]), swap(rt[1][0], rt[1][1]);
  DFS(0, rt[0][0], rt[0][1]), DFS(1, rt[1][0], rt[1][1]);
  for (i32 x : S[0]) vis[x] = 1;
  U (i, 0, S[0].size()) p[S[0][i]] = S[1][i], revp[S[1][i]] = S[0][i];
  Rt = rt[0][1], now = rt[0][0], match(rt[0][0], rt[0][1]), move(rt[0][0]);
  for (i32 x : S[0]) vis[x] = 0; flush();
  cout << "Yes\n" << A.size() << "\n"; maxc = max(maxc, (i32)A.size());
  for (auto [x, y, z] : A) cout << x << " " << y << " " << z << "\n";
  rep (i, 1, n) cout << p[i] << " ";
  cout << "\n";
}
i32 cnt = 0;
fv sol() {
  // cnt++, cerr << cnt << "\n";
  cin >> n, A.clear(), tp = 0;
  U (o, 0, 2) rep (i, 1, n) G[o][i].clear();
  U (o, 0, 2) U (i, 1, n) cin >> u >> v, G[o][u].insert(v), G[o][v].insert(u);
  mem(rt, -1);
  U (o, 0, 2) dfs(o, 1, 0);
  if (rt[0][1] == -1 && rt[1][1] != -1 || rt[0][1] != -1 && rt[1][1] == -1) return cout << "No\n", void();
  if (rt[0][1] != -1 && rt[1][1] != -1) solve2();
  else solve1();
}
int main() {
  IOS;
  i32 T; cin >> T;
  while (T--) sol();
  cerr << maxc << "\n";
}
```
::::
