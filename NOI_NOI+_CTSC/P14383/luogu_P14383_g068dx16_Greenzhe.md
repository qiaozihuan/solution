首先出入栈序列合法，当且仅当对于被放进同一个栈的线段两两之间是**包含**或**不交**关系。

对于除上述两种情况的线段（以下称为“相交”），我们建一个图，相交线段对应的点间两两连边，当且仅当该图可以 $2-$ 染色时有解。方案数即为 $2$ 的联通块个数次幂。

暴力连边加二分图染色是 $\mathcal O(n^2)$ 的，不能接受。

---

注意到我们对一个图做 $2-$ 染色只要拉出它的一棵生成树就行了！判断是否合法留到最后做。思考如何优化连边数量。

尝试挖掘一些“线段相交”的性质。对所有线段 $[L_i,R_i]$ 按右端点 $R_i$ 排序，线段 $j(R_j<R_i)$ 与 $i$ 相交当且仅当 $L_j < L_i < R_j$。

对于一条线段 $[L_i,R_i]$，将满足 $L_j < L_i < R_j$ 的若干线段向 $i$ 连边。这时找出 $L_j$ 最小的一条线段 $k$；对于后面的线段 $x$，若 $x \cap j$ 则有 $x \cap i$ 或 $x \cap k$，而 $i,k,j$ 已经连通，所以我们可以直接删去除 $j$ 以外的其他相交线段而不影响连通性。

![](https://cdn.luogu.com.cn/upload/image_hosting/vg6yvzz6.png)

用线段树维护每个右端点的最小左端点即可。

分析复杂度：

- 每个 $i$ 找到左端点最小的相交线段并连边，对每个不同的右端点 $1$ 次；

- 其他相交线段，连完后直接删除，每条线段至多 $1$ 次。

时间复杂度为 $\mathcal O(n \log n)$。

连完边以后跑二分图染色，最后直接用两个栈模拟一下题目过程判断是否合法即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 2e6 + 5;
const ll MOD = 1e9 + 7;

int n, col[N], cnt, st[N], top;
vector<int> G[N];
vector<pair<int, int>> t[2];

struct Node {
  int l, r, id;
  Node() : l(MOD), id(0) {}
  Node(int l, int r, int id) : l(l), r(r), id(id) {}
  friend Node operator+(Node ls, Node rs) { return ls.l < rs.l ? ls : rs; }
} tr[N << 2], s[N];

void build(int p = 1, int l = 1, int r = 2 * n) {
  tr[p] = Node();
  if (l == r) return;
  int mid = (l + r) >> 1;
  build(p << 1, l, mid);
  build(p << 1 | 1, mid + 1, r);
}

void update(Node x, int p = 1, int cl = 1, int cr = 2 * n) {
  if (cl == cr) return tr[p] = x, void();
  int cmid = (cl + cr) >> 1;
  if (x.r <= cmid)
    update(x, p << 1, cl, cmid);
  else
    update(x, p << 1 | 1, cmid + 1, cr);
  tr[p] = tr[p << 1] + tr[p << 1 | 1];
}

Node query(int l, int r, int p = 1, int cl = 1, int cr = 2 * n) {
  if (l <= cl && cr <= r) return tr[p];
  int cmid = (cl + cr) >> 1;
  if (r <= cmid) return query(l, r, p << 1, cl, cmid);
  if (l > cmid) return query(l, r, p << 1 | 1, cmid + 1, cr);
  return query(l, r, p << 1, cl, cmid) + query(l, r, p << 1 | 1, cmid + 1, cr);
}

void add(int u, int v) { G[u].push_back(v), G[v].push_back(u); }

void dfs(int u, int c) {
  col[u] = c;
  for (int v : G[u])
    if (col[v] < 0) dfs(v, c ^ 1);
}

int main() {
  scanf("%d", &n);
  for (int i = 1; i <= n; ++i) scanf("%d%d", &s[i].l, &s[i].r), s[i].id = i;

  sort(s + 1, s + n + 1, [](auto x, auto y) { return x.r < y.r; });
  for (int i = 1; i <= n; ++i) {
    Node lst;
    while (1) {
      Node res = query(s[i].l, s[i].r);
      if (res.l >= s[i].l) break;
      add(res.id, s[i].id);
      update({MOD, res.r, 0});
      if (!lst.id) lst = res;
    }
    if (lst.id) update(lst);
    update(s[i]);
  }

  memset(col, -1, sizeof(col));
  for (int i = 1; i <= n; ++i)
    if (col[i] < 0) dfs(i, 0), cnt++;

  for (int i = 1; i <= n; ++i)
    t[col[s[i].id]].emplace_back(s[i].l, s[i].id),
        t[col[s[i].id]].emplace_back(s[i].r, -s[i].id);
  sort(t[0].begin(), t[0].end());
  for (auto [x, i] : t[0]) {
    if (i > 0)
      st[++top] = i;
    else if (st[top] == -i)
      top--;
    else
      return puts("0"), 0;
  }
  sort(t[1].begin(), t[1].end());
  for (auto [x, i] : t[1]) {
    if (i > 0)
      st[++top] = i;
    else if (st[top] == -i)
      top--;
    else
      return puts("0"), 0;
  }

  ll ans = 1;
  while (cnt--) ans = ans * 2 % MOD;
  printf("%lld\n", ans);
  return 0;
}
```
