坏消息：不会动态带权重心\
好消息：找到了一些奇妙性质，会做了\
坏消息：太久没打 OI，场上打了 $1.5\text{h}$ 没调出来，荣获 $ 0\text{pts} $

# 思路

知周所众：重心是最深的子树权值和 $ \ge {s \over 2} $ 的节点。只知道这条性质也可以通过本题。\
结论 $ 1 $ : 对路径 $ P $ 链加后新的重心要么是原重心的祖先，要么其子树包含路径 $ P $。否则其子树权值和一定 $ < {s \over 2} $。\
结论 $ 2 $ : 对子树 $ S $ 子树加后新的重心要么是原重心的祖先，要么是 $ S $ 的不带权重心的祖先。否则其子树权值一定 $ < {s \over 2} $。

预处理出每个节点的子树的不带权重心，叶子节点的即其本身，非叶子节点的从重儿子的暴力转移，复杂度显然只有 $ \mathcal{O}(n) $。初始时的重心暴力枚举每个点即可，用树剖维护子树权值和，每次修改后从关键点倍增找重心。时复 $ \mathcal{O}(n \log^2 n) $，瓶颈在树剖链加。

::::success[Code]

```cpp line-numbers
#include <bits/stdc++.h>

using u32 = unsigned; using u64 = unsigned long long; constexpr u32 N{100001}, Lg{17};

u32 t, n, q, fa[N][Lg], d[N], sz[N], hs[N], tp[N], id[N], g[N]; u64 a[N], b[N]; std::vector<u32> tr[N];

void DFS0(u32 u)
{ sz[u] = 1; hs[u] = 0; for (u32 v : tr[u]) { if (v != fa[u][0]) { fa[v][0] = u; d[v] = d[u] + 1; DFS0(v); sz[u] += sz[v]; if (sz[v] > sz[hs[u]]) { hs[u] = v; } } } }
void DFS1(u32 u)
{
  id[u] = ++*id; b[id[u]] = a[u]; for (u32 i{1}; i < Lg; i++) { fa[u][i] = fa[fa[u][i - 1]][i - 1]; }
  if (!hs[u]) { g[u] = u; return; } tp[hs[u]] = tp[u]; DFS1(hs[u]); for (u32 v : tr[u]) { if (v != fa[u][0] && v != hs[u]) { tp[v] = v; DFS1(v); } }
  g[u] = g[hs[u]]; while ((sz[g[u]] << 1) < sz[u]) { g[u] = fa[g[u]][0]; }
}

struct segment_tree
{
  struct { u32 l; u64 s, t; } _[N << 2];
#define ls (i << 1)
#define rs (ls | 1)
#define m ((l + r) >> 1)
#define LS ls, l, m
#define RS rs, m + 1, r 
  inline void apply(u32 i, u64 v) { _[i].t += v; _[i].s += v * _[i].l; } inline void push_down(u32 i) { if (_[i].t) { apply(ls, _[i].t); apply(rs, _[i].t); _[i].t = 0; } }
  void build(u32 i, u32 l, u32 r) { _[i].l = r - l + 1; _[i].t = 0; if (l == r) { _[i].s = b[l]; return; } build(LS); build(RS); _[i].s = _[ls].s + _[rs].s; }
  void query(u32 i, u32 l, u32 r, u32 L, u32 R, u64 &s)
  { if (L <= l && r <= R) { s += _[i].s; return; } push_down(i); if (L <= m) { query(LS, L, R, s); } if (m < R) { query(RS, L, R, s); } }
  void modify(u32 i, u32 l, u32 r, u32 L, u32 R, u64 v)
  { if (L <= l && r <= R) { apply(i, v); return; } push_down(i); if (L <= m) { modify(LS, L, R, v); } if (m < R) { modify(RS, L, R, v); } _[i].s = _[ls].s + _[rs].s; }
  inline u64 sub(u32 u) { u64 s{0}; query(1, 1, n, id[u], id[u] + sz[u] - 1, s); return s; } inline void modify(u32 L, u32 R, u64 v) { modify(1, 1, n, L, R, v); }
} st;

inline bool f(u32 u) { return (st.sub(u) << 1) >= st._[1].s; } inline void chk(u32 &g, u32 u) { if (d[u] > d[g]) { g = u; } }
inline u32 find(u32 u) { if (f(u)) { return u; } for (u32 i{Lg - 1}; ~i; i--) { if (fa[u][i] && !f(fa[u][i])) { u = fa[u][i]; } } return fa[u][0]; }

inline void solve(void)
{
  std::cin >> n >> q; for (u32 i{1}; i <= n; i++) { std::cin >> a[i]; tr[i].clear(); tr[i].shrink_to_fit(); }
  for (u32 i{1}, u, v; i < n; i++) { std::cin >> u >> v; tr[u].emplace_back(v); tr[v].emplace_back(u); }
  DFS0(1); *id = 0; DFS1(1); st.build(1, 1, n); u32 G{1}; for (u32 i{1}; i <= n; i++) { if (f(i)) { chk(G, i); } }
  for (u32 o, u, v, w; q; q--)
  {
    std::cin >> o; if (o == 2) { std::cin >> u >> w; st.modify(id[u], id[u] + sz[u] - 1, w); G = find(G); chk(G, find(g[u])); }
    if (o == 1)
    {
      std::cin >> u >> v >> w; u32 x{u}, y{v}; while (tp[u] != tp[v]) { if (d[tp[v]] > d[tp[u]]) { std::swap(u, v); } st.modify(id[tp[u]], id[u], w); u = fa[tp[u]][0]; }
      if (d[v] < d[u]) { std::swap(u, v); } st.modify(id[u], id[v], w); G = find(G); chk(G, find(x)); chk(G, find(y));
    }
    if ((st.sub(G) << 1) == st._[1].s) { std::cout << std::min(G, fa[G][0]) << ' ' << std::max(G, fa[G][0]) << '\n'; } else { std::cout << G << '\n'; }
  }
}

signed main(void) { std::cin.tie(nullptr) -> sync_with_stdio(false); tp[1] = 1; for (std::cin >> t; t; t--) { solve(); } }

```

::::
