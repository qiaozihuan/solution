目前题解的细节部分都有点做复杂了，比如莫比乌斯反演和最后线段树合并的 dp。

首先考虑构造容斥系数 $c$ 满足 
$$b_i = \sum_{d | i} c_d$$

这个从小到大枚举 $d$，然后枚举 $d$ 的倍数剪掉就可以了。

我们再设 $dp_{u,i}$ 表示考虑 $u$ 子树内所有编号是 $i$ 的倍数的方案数。

有 $ans_u = \sum_i dp_{u,i} \times c_i$，考虑怎么求这个东西。

事实上我们可以取出所有编号是 $i$ 倍数的点构成的虚树，求出虚树上每个点的答案即可，不在虚树上的点的答案等于它第一个在虚树上的祖先的答案，在求出虚树答案之后差分即可。

考虑将点排序（值优先，然后编号），然后直接枚举最大值是第 $i$ 个点的方案。显然方案数是 $2^{i - 1}$。因为 $i$ 必须选，之后不能选，之前随便选。

然后统计所有 $k | a_i$ 的这些 $2$ 幂和即可。考虑线段树合并优化。

具体的维护每个点 $cnt,sum$ 表示其中的叶子节点个数，答案和，考虑 pushup：

$$cnt_{rt} = cnt_{ls} + cnt_{rs}$$
$$sum_{rt} = sum_{ls} + 2^{cnt_{ls}} sum_{rs}$$

于是做完了，复杂度 $O(n \ln n \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 100005, lg = 18, mod = 998244353;
int a[N], c[N], pw[N], ans[N], pos[N], rt[N];
int up[N][lg], tin[N], tout[N], tim, tot;
vector<int> g[N];

void add(int &x, int y) {
  x += y;
  if (x >= mod) x -= mod;
}

bool ancestor(int u, int v) {
  return tin[u] <= tin[v] && tin[v] <= tout[u];
}

int lca(int u, int v) {
  if (ancestor(u, v)) return u;
  if (ancestor(v, u)) return v;
  for (int j = lg - 1; j >= 0; j--)
    if (!ancestor(up[u][j], v)) u = up[u][j];
  return up[u][0];
}

struct node { int l, r, cnt, sum; } tr[N * lg];

int upd(int l, int r, int p, int w) {
  int x = ++tot;
  tr[x] = {0, 0, 1, w};
  if (l < r) {
    int mid = (l + r) >> 1;
    if (p <= mid) tr[x].l = upd(l, mid, p, w);
    else tr[x].r = upd(mid + 1, r, p, w);
  }
  return x;
}

int merge(int x, int y) {
  if (!x || !y) return x | y;
  tr[x].l = merge(tr[x].l, tr[y].l);
  tr[x].r = merge(tr[x].r, tr[y].r);
  int l = tr[x].l, r = tr[x].r;
  tr[x].cnt = tr[l].cnt + tr[r].cnt;
  tr[x].sum = (tr[l].sum + 1ll * pw[tr[l].cnt] * tr[r].sum) % mod;
  return x;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  int n, k; cin >> n >> k;
  for (int i = 1, u, v; i < n; i++) {
    cin >> u >> v;
    g[u].push_back(v), g[v].push_back(u);
  }
  for (int i = 1; i <= n; i++) cin >> a[i];
  for (int i = 1; i <= n; i++) cin >> c[i];
  pw[0] = 1; for (int i = 1; i <= n; i++) pw[i] = 2ll * pw[i - 1] % mod;
  for (int d = 1; d <= n; d++)
    for (int x = d + d; x <= n; x += d) add(c[x], mod - c[d]);

  auto dfs = [&](auto &&self, int u, int p) -> void {
    tin[u] = ++tim, up[u][0] = p;
    for (int j = 1; j < lg; j++)
      up[u][j] = up[up[u][j - 1]][j - 1];
    for (int v : g[u]) if (v != p) self(self, v, u);
    tout[u] = tim;
  }; dfs(dfs, 1, 1);

  for (int d = 1; d <= n; d++) {
    if (!c[d]) continue;
    int m = n / d;
    vector<int> v;
    v.reserve(2 * m + 1);
    bool flag = false;
    for (int u = d; u <= n; u += d)
      v.push_back(u), flag |= a[u] % k == 0;
    if (!flag) continue;

    sort(v.begin(), v.end(), [](int x, int y) { return a[x] < a[y]; });
    for (int i = 0; i < m; i++) pos[v[i]] = i + 1;
    auto cmp = [](int x, int y) { return tin[x] < tin[y]; };
    sort(v.begin(), v.end(), cmp);
    for (int i = 1; i < m; i++) v.push_back(lca(v[i - 1], v[i]));
    v.push_back(1);
    sort(v.begin(), v.end(), cmp);
    v.erase(unique(v.begin(), v.end()), v.end());

    tot = 0;
    for (int u : v) rt[u] = 0;
    for (int i = v.size() - 1; i >= 0; i--) {
      int u = v[i], p = i ? lca(v[i - 1], u) : 0;
      if (u % d == 0)
        rt[u] = merge(rt[u], upd(1, m, pos[u], a[u] % k == 0));
      int w = 1ll * c[d] * tr[rt[u]].sum % mod;
      add(ans[u], w);
      if (p) add(ans[p], mod - w), rt[p] = merge(rt[p], rt[u]);
    }
  }

  auto calc = [&](auto &&self, int u) -> void {
    for (int v : g[u]) if (v != up[u][0])
      self(self, v), add(ans[u], ans[v]);
  };
  calc(calc, 1);
  for (int i = 1; i <= n; i++) cout << ans[i] << " \n"[i == n];
  return 0;
}
```
