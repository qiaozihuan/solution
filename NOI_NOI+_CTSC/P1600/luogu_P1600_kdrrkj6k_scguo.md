使用可持久化线段树（主席树）。

我们假设一名玩家的起点和终点分别为 $u, v$，令 $c = \operatorname{LCA}(u, v)$。

如果直接统计每个观测员能够观测哪些玩家，是不好做的：必定要枚举所有观测员，先产生一个 $O(n)$，而后续的统计又难以完成。

考虑转换统计的对象，考虑每个玩家能够被哪些观测员观测到。根据题目的定义可以得出：观测员 $i$ 能观测到玩家 $(u, v)$，当且仅当：

$$
\begin{cases}
w_i + dep_i = dep_u, & i \text{ 在 } u \to c \text{ 的路径上} \\
w_i - dep_i = dep_u - 2\,dep_c, & i \text{ 在 } c \to v \text{ 的路径上（不含 } c\text{）}
\end{cases}
$$

其中 $dep_i$ 为节点 $i$ 的深度。

推导：$i$ 在 $u \to c$ 上时，玩家到达 $i$ 的时刻为 $dep_u - dep_i$；$i$ 在 $c \to v$ 上时，时刻为 $(dep_u - dep_c) + (dep_i - dep_c) = dep_u + dep_i - 2dep_c$。令时刻等于 $w_i$ 整理即得两式。

画个图可能更好理解：

![](https://cdn.luogu.com.cn/upload/image_hosting/0dn2taws.webp)

也就是说：对路径上所有点，把等式右边的值计数加一；最后对每个观测员，查询他所处的点上、等于等式左边的值的计数，即为答案。因为只有满足上述公式，观测员 $i$ 才能看到玩家 $(u, v)$，所以把与 $i$ 有关的项统计出来后，就可以对每个点单独计算。

现在的目标转化为 **对路径上所有点的对应值进行计数**。路径修改自然想到重链剖分，把路径拆成若干段 dfn 上的连续区间；对一个定值计数，可以用主席树完成。配合序列差分（区间左端 $+1$、右端后一位 $-1$），区间修改就变成了单点修改，每个点的答案查询就是差分数组的前缀和。路径上的点需要分成两类统计（$u \to c$ 与 $c \to v$），两类的键值域错开后可以共用一棵主席树。

:::info[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int kMaxN = 3e5 + 25, kMaxM = 1.2e6 + 25;

int n, m, w[kMaxN], dep[kMaxN], siz[kMaxN], top[kMaxN], fa[kMaxN], son[kMaxN], dfn[kMaxN], seg[kMaxN], idx, ans[kMaxN], f[kMaxN][20];
vector<int> e[kMaxN];
vector<pair<int, int>> ev[2][kMaxN];

struct SegT {
  int s[kMaxM * 27], ls[kMaxM * 27], rs[kMaxM * 27], rt[kMaxM], idx;
  inline int Clone(int i) {
    idx++;
    s[idx] = s[i], ls[idx] = ls[i], rs[idx] = rs[i];
    return idx;
  }
  int Add(int i, int x, int v, int L, int R) {
    i = Clone(i);
    if (L == R) {
      s[i] += v;
      return i;
    }
    int m = L + R >> 1;
    if (x <= m) {
      ls[i] = Add(ls[i], x, v, L, m);
    }
    if (m < x) {
      rs[i] = Add(rs[i], x, v, m + 1, R);
    }
    s[i] = s[ls[i]] + s[rs[i]];
    return i;
  }
  int Ask(int i, int x, int L, int R) {
    if (!i) {
      return 0;
    }
    if (L == R) {
      return s[i];
    }
    int m = L + R >> 1, res = 0;
    if (x <= m) {
      res += Ask(ls[i], x, L, m);
    }
    if (m < x) {
      res += Ask(rs[i], x, m + 1, R);
    }
    return res;
  }
} t;

void S0(int x, int p) {
  dep[x] = dep[p] + 1, siz[x] = 1, fa[x] = p, f[x][0] = p;
  for (int i = 1; i < 20; i++) {
    f[x][i] = f[f[x][i - 1]][i - 1];
  }
  for (auto i : e[x]) {
    if (i != p) {
      S0(i, x);
      siz[x] += siz[i];
      if (siz[i] > siz[son[x]]) {
        son[x] = i;
      }
    }
  }
}

void S1(int x, int t) {
  dfn[x] = ++idx, seg[idx] = x, top[x] = t;
  if (son[x]) {
    S1(son[x], t);
  }
  for (auto i : e[x]) {
    if (i != fa[x] && i != son[x]) {
      S1(i, i);
    }
  }
}

inline int C(int x, int y) {
  for (; top[x] != top[y];) {
    if (dep[top[x]] >= dep[top[y]]) {
      x = fa[top[x]];
    } else {
      y = fa[top[y]];
    }
  }
  return (dep[x] < dep[y] ? x : y);
}

inline void PathAdd(int x, int y, int v, int f) {
  for (; top[x] != top[y];) {
    if (dep[x] >= dep[y]) {
      ev[f][dfn[top[x]]].emplace_back(v, 1);
      ev[f][dfn[x] + 1].emplace_back(v, -1);
      x = fa[top[x]];
    } else {
      ev[f][dfn[top[y]]].emplace_back(v, 1);
      ev[f][dfn[y] + 1].emplace_back(v, -1);
      y = fa[top[y]];
    }
  }
  ev[f][min(dfn[x], dfn[y])].emplace_back(v, 1);
  ev[f][max(dfn[x], dfn[y]) + 1].emplace_back(v, -1);
}

int main() {
  cin.tie(0)->sync_with_stdio(false);
  cin >> n >> m;
  for (int i = 1, x, y; i < n; i++) {
    cin >> x >> y, e[x].emplace_back(y), e[y].emplace_back(x);
  }
  S0(1, 0), S1(1, 1);
  for (int i = 1; i <= n; i++) {
    cin >> w[i];
  }
  for (int s, t; m--;) {
    cin >> s >> t;
    int c = C(s, t);
    PathAdd(s, c, dep[s], 0);
    int x = t;
    for (int i = 19; i >= 0; i--) {
      if (dep[f[x][i]] > dep[c]) {
        x = f[x][i];
      }
    }
    if (x != c) {
      PathAdd(t, x, dep[s] - 2 * dep[c] + 3 * n + 1, 1);
    }
  }
  for (int i = 1; i <= n; i++) {
    t.rt[i] = t.rt[i - 1];
    for (auto j : ev[0][i]) {
      t.rt[i] = t.Add(t.rt[i], j.first, j.second, 0, n * 4);
    }
    for (auto j : ev[1][i]) {
      t.rt[i] = t.Add(t.rt[i], j.first, j.second, 0, n * 4);
    }
    ans[seg[i]] = t.Ask(t.rt[i], w[seg[i]] + dep[seg[i]], 0, n * 4) + t.Ask(t.rt[i], w[seg[i]] - dep[seg[i]] + 3 * n + 1, 0, n * 4);
  }
  for (int i = 1; i <= n; i++) {
    cout << ans[i] << ' ';
  }
  return 0;
}
```
:::

注意一个细节：两段键域要 **完全不相交** ，而且检查时必须拿一段的 **查询范围** 对另一段的 **存储范围** 比对。

但是这份代码仍然无法通过：主席树每次单点修改需要 $O(\log V)$ 个新节点，而一条路径被重链剖分成的段数是 $O(\log n)$ 级别（在随机树上甚至接近路径长度），每段两次修改，总修改次数为 $O(m \log n)$，总空间 $O(m \log n \log V)$，在 #20 的大数据上节点数会爆炸，导致 MLE 或 RE。

考虑优化这个做法。修改次数有 $\Omega(m)$ 的下界（每个玩家至少贡献常数次修改），$\log V$ 又是主席树固有的开销，所以只能对重链剖分动刀，减小每个玩家的修改次数。

考虑对路径问题进行转化。对向上路径 $u \to c$ 上的点 $i$，可以发现：$i$ 在这条路径上，当且仅当 $u \in T_i$ 且 $fa_c \notin T_i$，其中 $T_i$ 表示以 $i$ 为根的子树的点集，$fa_c$ 表示 $c$ 的父节点。

这个转换比较容易看懂：$u \in T_i$ 说明 $i$ 是 $u$ 的祖先；$fa_c \notin T_i$ 说明 $i$ 严格在 $c$ 的下方（或其本身），两个条件合起来，恰好把 $i$ 卡在 $c \to u$ 之间。

路径转化成子树条件后，就可以再做一次差分：在当前点 $u$ 处 $+1$、$fa_c$ 处 $-1$（目前考虑的路径是 $u \to c$，而 $c \to v$ 同理），最终点 $i$ 的答案就是 $i$ 的子树内该键的净计数。这样一来，每个玩家只产生 4 次单点修改。（$v = c$ 时下半段的 $+1$ 和 $-1$ 挂在同一点，自动抵消，无需特判。）

那么，我们再维护一个 dfn 序即可解决。按 dfn 顺序把每个点的事件施加到主席树上得到每个时间的前缀版本，每次用 $dfn_i + |T_i| - 1$ 的版本减去 $dfn_i - 1$ 的版本，就是 $i$ 的子树和，即答案。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

const int kMaxN = 3e5 + 25, kMaxNode = 27000025;

int n, m, w[kMaxN], dep[kMaxN], fa[kMaxN], f[kMaxN][20], dfn[kMaxN], tout[kMaxN], ans[kMaxN], id[kMaxN], st[kMaxN], sp, oi;
vector<int> e[kMaxN];
vector<pair<int, int>> ev[kMaxN];

struct SegT {
  int s[kMaxNode], ls[kMaxNode], rs[kMaxNode], rt[kMaxN], idx;
  inline int Clone(int i) {
    idx++;
    s[idx] = s[i], ls[idx] = ls[i], rs[idx] = rs[i];
    return idx;
  }
  int Add(int i, int x, int v, int L, int R) {
    i = Clone(i);
    if (L == R) {
      s[i] += v;
      return i;
    }
    int m = L + R >> 1;
    if (x <= m) {
      ls[i] = Add(ls[i], x, v, L, m);
    }
    if (m < x) {
      rs[i] = Add(rs[i], x, v, m + 1, R);
    }
    s[i] = s[ls[i]] + s[rs[i]];
    return i;
  }
  int Ask(int i, int x, int L, int R) {
    if (!i) {
      return 0;
    }
    if (L == R) {
      return s[i];
    }
    int m = L + R >> 1;
    if (x <= m) {
      return Ask(ls[i], x, L, m);
    }
    if (m < x) {
      return Ask(rs[i], x, m + 1, R);
    }
    return 0;
  }
} t;

int C(int x, int y) {
  if (dep[x] < dep[y]) {
    swap(x, y);
  }
  for (int i = 19; i >= 0; i--) {
    if (dep[f[x][i]] >= dep[y]) {
      x = f[x][i];
    }
  }
  if (x == y) {
    return x;
  }
  for (int i = 19; i >= 0; i--) {
    if (f[x][i] != f[y][i]) {
      x = f[x][i], y = f[y][i];
    }
  }
  return f[x][0];
}

int main() {
  cin.tie(0)->sync_with_stdio(false);
  cin >> n >> m;
  for (int i = 1, x, y; i < n; i++) {
    cin >> x >> y, e[x].emplace_back(y), e[y].emplace_back(x);
  }
  st[sp++] = 1, dep[1] = 1;
  for (; sp;) {
    int x = st[--sp];
    id[++oi] = x, dfn[x] = oi;
    for (auto y : e[x]) {
      if (y != fa[x]) {
        fa[y] = x, dep[y] = dep[x] + 1, f[y][0] = x;
        for (int i = 1; i < 20; i++) {
          f[y][i] = f[f[y][i - 1]][i - 1];
        }
        st[sp++] = y;
      }
    }
  }
  for (int i = oi; i >= 1; i--) {
    int x = id[i];
    tout[x] = dfn[x];
    for (auto y : e[x]) {
      if (fa[y] == x && tout[y] > tout[x]) {
        tout[x] = tout[y];
      }
    }
  }
  for (int i = 1; i <= n; i++) {
    cin >> w[i];
  }
  for (int s, t; m--;) {
    cin >> s >> t;
    int c = C(s, t);
    ev[s].emplace_back(dep[s], 1);
    if (fa[c]) {
      ev[fa[c]].emplace_back(dep[s], -1);
    }
    ev[t].emplace_back(dep[s] - 2 * dep[c] + 3 * n + 1, 1);
    ev[c].emplace_back(dep[s] - 2 * dep[c] + 3 * n + 1, -1);
  }
  for (int i = 1; i <= n; i++) {
    t.rt[i] = t.rt[i - 1];
    for (auto j : ev[id[i]]) {
      t.rt[i] = t.Add(t.rt[i], j.first, j.second, 1, n * 4);
    }
  }
  for (int i = 1; i <= n; i++) {
    int x = id[i];
    ans[x] = t.Ask(t.rt[tout[x]], w[x] + dep[x], 1, n * 4) - t.Ask(t.rt[dfn[x] - 1], w[x] + dep[x], 1, n * 4) + t.Ask(t.rt[tout[x]], w[x] - dep[x] + 3 * n + 1, 1, n * 4) - t.Ask(t.rt[dfn[x] - 1], w[x] - dep[x] + 3 * n + 1, 1, n * 4);
  }
  for (int i = 1; i <= n; i++) {
    cout << ans[i] << ' ';
  }
  return 0;
}
```
:::

**复杂度**：时间 $O((n + m) \log n)$，空间 $O((n + m) \log n)$，约 $2.55 \times 10^7$ 个节点。
