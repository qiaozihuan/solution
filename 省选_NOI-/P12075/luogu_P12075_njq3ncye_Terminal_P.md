对一个固定的树，可以考虑如下的算法：

令初始时树根 $r = 1$，它的直系儿子集合为 $S$。对唯一的 $x \in S$ 满足 $\forall y \in S, s_x \ge s_y$，从 $S$ 中删除 $x$，并加入 $x$ 的所有儿子，循环直至取到 $x = v$。

将非根结点 $u$ 的 $s_u$ 设为 $0$，会把 $\operatorname{subtree}(u)$ 整体移到序列末尾，子树内外各自的相对顺序不变。

我们先不经修改地跑一遍上述算法，变换序列为 $(R_1, R_2, R_3, \cdots, R_n)$，$R_1$ 是第 $0$ 天的根。那么对 $R_i$，最优策略就是令使得 $j < i \land R_i \not \in \mathrm{subtree}(R_j) \land \#\{k : 1 \le k < i \land R_k \in \mathrm{subtree}(R_j)\}$ 最大的那个 $j$，它的 $s_{R_j} \gets 0$。答案就是 $i - \#\{1 \le k < i : R_k \in \mathrm{subtree}(R_j)\} - 1$。

枚举这个 $R_i$，对每个结点 $u$ 维护 $w_u = \#\{1 \le k < i : R_k \in \mathrm{subtree}(u)\}$，表示 $1 \sim (i - 1)$ 中有多少以 $u$ 为根的子树中的结点。

对 $R_i$，求根到 $R_i$ 的路径之外的最大 $w_u$，再给此路径上的所有 $w_u$ 加 $1$。

路径加与路径补集最大值，HLD 后线段树维护即可。时间 $\mathcal O(n \log^2 n)$，空间线性。

:::success[Sample]
```cpp
void solve(i32 _) {
  i32 n, q, cnt = 0;
  std::cin >> n >> q;
  std::vector<i32> fa(n + 2, 0), a(n + 2, 0), b(n + 2, 0), c(n + 2, 0);
  std::vector g(n + 2, std::vector<i32>());
  for (i32 i = 2; i <= n; i++) std::cin >> fa[i], g[fa[i]].push_back(i);
  for (i32 i = 1; i <= n; i++) std::cin >> a[i];
  std::priority_queue<p32> pq;
  pq.push({a[1], 1});
  while (pq.size()) {
    i32 u = pq.top().second;
    b[++cnt] = u, pq.pop();
    for (i32 v : g[u]) pq.push({a[v], v});
  }
  std::vector<i32> siz(n + 2, 1), wc(n + 2, 0), top(n + 2, 0), dfn(n + 2, 0);
  siz[0] = 0;
  for (i32 u = n; u >= 2; u--) {
    i32 p = fa[u];
    siz[p] += siz[u];
    if (siz[u] > siz[wc[p]]) wc[p] = u;
  }
  std::vector<i32> stk = {1};
  i32 tot = 0;
  while (stk.size()) {
    i32 u = stk.back();
    stk.pop_back();
    for (i32 v = u; v; v = wc[v]) {
      top[v] = u, dfn[v] = ++tot;
      for (i32 w : g[v])
        if (w != wc[v]) stk.push_back(w);
    }
  }
#define mid ((l + r) >> 1)
#define ls (pos << 1)
#define rs (pos << 1 | 1)
  std::vector<i32> t(n * 4 + 2, 0), tag(n * 4 + 2, 0);
  auto pushup = [&](i32 pos) { t[pos] = tag[pos] + std::max(t[ls], t[rs]); };
  auto update = [&](auto&& self, i32 st, i32 ed, i32 l, i32 r,
                    i32 pos) -> void {
    if (st <= l and r <= ed) return t[pos]++, tag[pos]++, void();
    if (st <= mid) self(self, st, ed, l, mid, ls);
    if (mid + 1 <= ed) self(self, st, ed, mid + 1, r, rs);
    pushup(pos);
  };
  auto query = [&](auto&& self, i32 st, i32 ed, i32 l, i32 r, i32 pos) -> i32 {
    if (st <= l and r <= ed) return t[pos];
    i32 ret = 0;
    if (st <= mid) ret = self(self, st, ed, l, mid, ls);
    if (mid + 1 <= ed) ret = std::max(ret, self(self, st, ed, mid + 1, r, rs));
    return ret + tag[pos];
  };
#undef mid
#undef ls
#undef rs
  for (i32 i = 1; i <= n; i++) {
    i32 ret = 0, last = n;
    for (i32 u = b[i]; u; u = fa[top[u]]) {
      i32 l = dfn[top[u]], r = dfn[u];
      if (r < last) ret = std::max(ret, query(query, r + 1, last, 1, n, 1));
      update(update, l, r, 1, n, 1);
      last = l - 1;
    }
    c[b[i]] = i - 1 - ret;
  }
  for (i32 i = 1, v; i <= q; i++) {
    std::cin >> v;
    std::cout << c[v] << " ";
  }
  std::cout << endl;
  return void();
}
```
:::
