我们称「节日」为「事件」，举办城市编号为 $u_i$，举办日期为 $t_i$。

首先 $O(n^2)$ 的做法是显然的，对事件按照事件从小到大排序后，记 $f(i)$ 表示「只考虑前 $i$ 个事件，第 $i$ 个事件必选的最大选择数量」，那么转移即为

$$
f(i)=1+\max_{j\in[1,i)\land d(u_i,u_j)\le t_i-t_j}f(j)
$$

考虑如何刻画 $d(u_i,u_j)\le t_i-t_j$ 的性质，有一个显然成立的结论：
$$
d(u_i,u_j)\le d(u_i,v)+d(u_j,v)
$$
其中取到等号当且仅当 $v$ 在 $u_i,u_j$ 的简单路径上。

假设当前树高为 $O(\log n)$，那么只需要枚举 $1\leadsto u$ 路径上的结点 $v$，考虑 $v$ 的子树中满足

$$
d(u_j,v)+t_j\le t_i-d(u_i,v)
$$

的 $j$，然后取最大值即可。

> 我们可以证明，并不需要排除掉 $v$ 中包含 $u$ 的子树。
>
> 假使存在一个点 $k$ 满足上面的条件，同时有 $\operatorname{lca}(u,k)\in\operatorname{subtree}(v)\setminus v$，那么 $d(u,k)<d(u,v)+d(k,v)\le t_u-t_k$，同样会被计入答案。而最大值不会被重复计入同一个数所影响。

上面的式子可以离散化后使用树状数组简单维护。注意每个结点上的树状数组只需要开离散化点数同阶的大小，就可以将空间复杂度降到 $O(m\log n)$。

考虑树高并不是 $O(\log n)$ 的情况，由于在原树上跳祖先的目的等价于枚举每一个结点，故该 DP 与树的具体形态无关，施加点分树即可使树高变为 $O(\log n)$。

时间复杂度 $O(n\log^2 n)$，空间复杂度 $O(n\log n)$，可以通过。

:::success[AC Code]
```cpp
using lint = int64_t;
using ii = std::pair<int32_t, int32_t>;
using ll = std::pair<int64_t, int64_t>;
using il = std::pair<int32_t, int64_t>;
template <typename _Tp1, typename _Tp2>
__attribute__((always_inline)) inline _Tp1 &chkmin(_Tp1 &a, const _Tp2 &b) { return b < a && (a = b, 0), a; }
template <typename _Tp1, typename _Tp2>
__attribute__((always_inline)) inline _Tp1 &chkmax(_Tp1 &a, const _Tp2 &b) { return b > a && (a = b, 0), a; }
constexpr int N = 2e5 + 10, M = 20;

int n, m;
ii a[N]; // {时间，结点}

std::vector<il> G[N];

lint s[N];
int idx, dfn[N], f[M][N];

std::vector<lint> val[N]; // 离散化用

int dp[N];

int fa[N];
bool del[N];

__attribute__((always_inline)) inline int get(int x, int y) { return dfn[x] < dfn[y] ? x : y; }
void dfs(int u, int father) {
  f[0][dfn[u] = ++idx] = father;
  for (auto [v, w] : G[u]) if (v != father)
    s[v] = s[u] + w, dfs(v, u);
}
int lca(int u, int v) {
  if (u == v) return u;
  if ((u = dfn[u]) > (v = dfn[v])) std::swap(u, v);
  int d = std::__lg(v - u++);
  return get(f[d][u], f[d][v - (1 << d) + 1]);
}
__attribute__((always_inline)) inline lint dist(int u, int v) { return s[u] + s[v] - 2 * s[lca(u, v)]; }
int get_siz(int u, int father) {
  if (del[u]) return 0;
  int res = 1;
  for (auto [v, w] : G[u]) if (v != father) res += get_siz(v, u);
  return res;
}
int get_son(int u, int father, int siz, int &son) {
  if (del[u]) return 0;
  int res = 0, max = 0;
  for (auto [v, w] : G[u]) {
    if (v == father) continue;
    int t = get_son(v, u, siz, son);
    res += t, chkmax(max, t);
  }
  chkmax(max, siz - res);
  if (max <= siz / 2) son = u;
  return res;
}
void build(int u, int father) { // 点分树
  if (del[u]) return ;
  get_son(u, -1, get_siz(u, -1), u);
  fa[u] = father, del[u] = true;
  for (auto [v, w] : G[u]) build(v, u);
}

std::vector<int> max[N];
void modify(std::vector<int> &now, int pos, int vv) {
  for (int i = pos; i < (int)now.size(); i += i & -i) chkmax(now[i], vv);
}
int ask(const std::vector<int> &now, int pos, int res = 0) {
  for (int i = pos; i; i -= i & -i) chkmax(res, now[i]);
  return res;
}

void SOLVE() {
  cin >> n;
  for (int i = 1, u, v, w; i < n; ++i)
    cin >> u >> v >> w, G[u].emplace_back(v, w), G[v].emplace_back(u, w);
  dfs(1, 0);
  for (int i = 1; i <= std::__lg(n); ++i) for (int j = 1; j + (1 << i) - 1 <= n; ++j)
    f[i][j] = get(f[i - 1][j], f[i - 1][j + (1 << (i - 1))]);
  build(1, 0);
  cin >> m;
  for (int i = 1; i <= m; ++i) cin >> a[i].second >> a[i].first;
  std::sort(a + 1, a + m + 1);
  for (int i = 1; i <= m; ++i) {  
    int u = a[i].second;
    while (u) val[u].emplace_back(dist(u, a[i].second) + a[i].first), u = fa[u];
  }
  for (int i = 1; i <= n; ++i) {
    std::sort(val[i].begin(), val[i].end());
    val[i].erase(std::unique(val[i].begin(), val[i].end()), val[i].end());
    max[i].resize(val[i].size() + 5);
  }
  for (int i = 1; i <= m; ++i) {
    int u = a[i].second;
    while (u) chkmax(dp[i], ask(max[u],
              std::upper_bound(val[u].begin(), val[u].end(), a[i].first - dist(u, a[i].second)) - val[u].begin())), u = fa[u];
    ++dp[i], u = a[i].second;
    while (u) modify(max[u],
              std::lower_bound(val[u].begin(), val[u].end(), dist(u, a[i].second) + a[i].first) - val[u].begin() + 1, dp[i]), u = fa[u];
  }
  cout << *std::max_element(dp + 1, dp + m + 1) << endl;
}
:::
