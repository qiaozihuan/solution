> 非常好码量题，使我的键盘冒火星子！
>
> 警告：下文大多数推导使用 0-index.

考虑一个大小为 $n$ 的环 $\mathrm{C}$。记 $H_i,F_i$ 为环上第 $i$ 个小动物的欢乐值和感动值，发现题目中的柿子可以进行如下转换：

$$
\begin{aligned}
\text{Val(C)} \\
=&\sum _{i=0} ^{n-1} H_i \sum _{j=1}^{n-1}F_{i+j\text{ mod }{n}}\cdot (n-j) \\
=&\sum _{i=0} ^{n-1} F_i \sum _{j=\red{0}}^{n-1}H_{i+j\text{ mod }{n}}\cdot j \\
=& \sum _{i=0} ^{n-1} F_i (\sum _{j=i}^{n-1} H_j (j-i)+\sum _{j=0} ^{i-1} H_j(n-i+j)) \\
=& \sum _{i=0} ^{n-1} F_i (-i\sum _{j=0} ^{n-1}H_j + \sum_{j=0}^{n-1}jH_j + n\sum_{j=0}^{i-1}H_j) \\
=& (\sum _{i=0} ^{n-1} F_i)\cdot(\sum _{i=0} ^{n-1} jH_j) - (\sum _{i=0} ^{n-1} iF_i)\cdot(\sum _{i=0} ^{n-1} H_j) + n\sum _{i=0}^{n-1} \sum _{j=0}^{i-1}F_iH_j
\end{aligned}
$$

发现我们只要维护 $\sum{H_i},\sum{iH_i}, \sum{F_i}, \sum{iF_i}, \sum_{i>j}{F_iH_j}$ 即可。合并是简单的。

---

考虑变换队形操作带来的影响。记点 $p$ 在环上是第 $\text{id}(p)$ 个点，假设通过 $x,y$ 变换队形，分 $3$ 类讨论：

$\text{Type A:}$

> $x,y$ 位于同一环中，且 $y$ 在 $x$ 右手方向。

![](https://cdn.luogu.com.cn/upload/image_hosting/pe8hgbu4.png?x-oss-process=image/resize,m_lfit,h_200)
![](https://cdn.luogu.com.cn/upload/image_hosting/a17dv04v.png?x-oss-process=image/resize,m_lfit,h_200)

$$\text{[change 1,4]}$$

相当于把环上 $(\text{id}(x),\text{id}(y))$ 之间的点拉出来新建一个环，环上剩下点成一个环。

$\text{Type B:}$

> $x,y$ 位于同一环中，且 $y$ 在 $x$ 左手方向。

![](https://cdn.luogu.com.cn/upload/image_hosting/pe8hgbu4.png?x-oss-process=image/resize,m_lfit,h_200)
![](https://cdn.luogu.com.cn/upload/image_hosting/1h8ksm5w.png?x-oss-process=image/resize,m_lfit,h_200)

$$\text{[change 4,1]}$$

相当于把环上 $[\text{id}(y),\text{id}(x)]$ 之间的点拉出来新建一个环，环上剩下点成一个环。


$\text{Type C:}$
> $x,y$ 位于两个环中。

![](https://cdn.luogu.com.cn/upload/image_hosting/m7tknn2u.png?x-oss-process=image/resize,m_lfit,h_120)
![](https://cdn.luogu.com.cn/upload/image_hosting/3wfwqfss.png?x-oss-process=image/resize,m_lfit,h_120)

$$\text{[change 1,6]}$$

相当于把两个环合并成一个，按照 $\blue{[0,\text{id}(x)]}\rightarrow \red{[\text{id}(y),n_y)} \rightarrow \red{[0, \text{id}(y))} \rightarrow \blue{(\text{id}(x), n_x)}$ 的顺序。

---

综上所述，我们需要一个支持维护区间信息，和快速分裂合并的数据结构，同时支持 $\text{findRoot}$ 和 $\text{rank}$ 操作。发现平衡树就很适合。

实现细节：

- 如果你写的是 FHQ-Treap，本题需要维护 `father`。
- 如果你写的是 Splay，大多数操作有着更优雅的实现（单点改单点 rank 都可以直接 splay 到根做）
- 注意 $\sum{iH_i}, \sum{iF_i}$ 合并时可能的下标变换。
- 注意区间的开闭。
- 注意 0-index 还是 1-index。
- 本题样例有一定强度，过了样例可能就过了（？）

---

Code:

```cpp
#include <bits/stdc++.h>

using namespace std;

#define il inline
#define fi first
#define se second
#define For(i, j, k) for (int i = (j); i <= (k); ++i)
#define ForDown(i, j, k) for (int i = (j); i >= (k); --i)

using ll = long long;
using uint = unsigned int;
using pii = pair<int, int>;

namespace {
constexpr ll MAXN = 1e5 + 5, mod = 1e9 + 7;

int cnt = 0;
mt19937 rnd(random_device{}());

struct Node {
  int fa, lc, rc;
  uint prio, sz;
  ll f, h, h1, h2, f1, f2, cross; // fi, hi, sigma hi, sigma i*hi, sigma fi, sigma i*fi, sigma [i>j] fi*hj 
  Node(ll _h = 0, ll _f = 0)
      : fa(0), lc(0), rc(0), prio(rnd()), sz(0), f(_f), h(_h), h1(0), h2(0),
        f1(0), f2(0), cross(0) {}
} T[MAXN];

#define Cmp(p, q) (T[p].prio > T[q].prio || T[p].prio == T[q].prio && (p) > (q))
#define lc(p) (T[p].lc)
#define rc(p) (T[p].rc)
#define fa(p) (T[p].fa)

il void pushUp(int p) {
  assert(p);
  (T[p].h1 = T[lc(p)].h1 + T[p].h + T[rc(p)].h1) %= mod;
  (T[p].f1 = T[lc(p)].f1 + T[p].f + T[rc(p)].f1) %= mod;
  (T[p].h2 = T[lc(p)].h2 + T[p].h * T[lc(p)].sz + T[rc(p)].h2 +
             T[rc(p)].h1 * (T[lc(p)].sz + 1)) %= mod; // 注意下标变换
  (T[p].f2 = T[lc(p)].f2 + T[p].f * T[lc(p)].sz + T[rc(p)].f2 +
             T[rc(p)].f1 * (T[lc(p)].sz + 1)) %= mod;
  (T[p].cross = T[lc(p)].cross + T[rc(p)].cross + T[lc(p)].h1 * T[rc(p)].f1 +
                T[p].h * T[rc(p)].f1 + T[p].f * T[lc(p)].h1) %= mod;
  T[p].sz = T[lc(p)].sz + T[rc(p)].sz + 1;
}
il void upd(int p, int q, int ch) {
  if (fa(q))
    ((lc(fa(q)) == q) ? lc(fa(q)) : rc(fa(q))) = 0;
  int &o = ((!ch) ? lc(p) : rc(p));
  fa(o) = 0, o = q, fa(q) = p;
}
il int merge(int p, int q) {
  if (!p || !q)
    return p | q;
  if (Cmp(p, q)) {
    int u = merge(rc(p), q);
    return upd(p, u, 1), pushUp(p), p;
  } else {
    int u = merge(p, lc(q));
    return upd(q, u, 0), pushUp(q), q;
  }
}
il pii split(int p, int k) {
  if (!p)
    return {};
  else if (T[lc(p)].sz >= k) {
    auto [x, y] = split(lc(p), k);
    upd(p, y, 0), pushUp(p);
    return {x, p};
  } else if (T[lc(p)].sz + 1 == k) {
    int y = rc(p);
    upd(p, 0, 1), pushUp(p);
    return {p, y};
  } else {
    auto [x, y] = split(rc(p), k - T[lc(p)].sz - 1);
    upd(p, x, 1), pushUp(p);
    return {p, y};
  }
}
il void updH(int p, ll nh) {
  T[p].h = nh;
  while (p)
    pushUp(p), p = fa(p);
}
il void updF(int p, ll nf) {
  T[p].f = nf;
  while (p)
    pushUp(p), p = fa(p);
}
il int find(int p) { // 找根
  while (fa(p))
    p = fa(p);
  return p;
}
il uint rank(int p) { // 单点 rank
  uint ans = T[lc(p)].sz + 1;
  while (fa(p)) {
    int u = fa(p);
    if (rc(u) == p)
      ans += T[lc(u)].sz + 1;
    p = u;
  }
  return ans;
}
il int newNode(pii val) { return T[++cnt] = {val.fi, val.se}, cnt; }
il void build(pii *st, pii *ed) { // 线性建树（即笛卡尔树建树方法）
  int n = ed - st;
  stack<int> cur;
  for (pii *i = st; i != ed; i++) {
    int p = newNode(*i), pre = -1;
    while (!cur.empty() && Cmp(p, cur.top()))
      pre = cur.top(), cur.pop();
    if (~pre)
      upd(p, pre, 0);
    if (!cur.empty())
      upd(cur.top(), p, 1);
    cur.emplace(p);
  }
  while (cur.size() > 1)
    cur.pop();
  assert(cur.size() == 1);
  function<void(int)> dfs = [&](int x) {
    if (!x)
      return;
    dfs(lc(x)), dfs(rc(x));
    pushUp(x);
  };
  dfs(cur.top());
  // debug(cur.top());
}
il ll getVal(int p) { // 求答案
  return (T[p].f1 * T[p].h2 % mod - T[p].f2 * T[p].h1 % mod +
          T[p].cross * T[p].sz % mod + mod) %
         mod;
}

int n, q;
pii a[MAXN];
ll Ans = 0;

void Main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  For(i, 1, n) { cin >> a[i].fi >> a[i].se; }
  build(a + 1, a + 1 + n), Ans = getVal(find(1));
  cin >> q;
  while (q--) {
    int op, x, y;
    cin >> op >> x >> y;
    switch (op) {
    case 1: {
      int p = find(x), q = find(y), rk1 = rank(x), rk2 = rank(y);
      if (p == q) {
        Ans -= getVal(p);
        if (rk1 < rk2) { // Type A
          auto [o1, o2] = split(p, rk1);
          auto [o3, o4] = split(o2, rk2 - rk1 - 1);
          int o5 = merge(o1, o4);
          Ans += getVal(o5) + getVal(o3);
        } else { // Type B
          auto [o1, o2] = split(p, rk2 - 1);
          auto [o3, o4] = split(o2, rk1 - rk2 + 1);
          int o5 = merge(o1, o4);
          Ans += getVal(o5) + getVal(o3);
        }
      } else { // Type C
        Ans -= getVal(p) + getVal(q);
        auto [o1, o2] = split(p, rk1);
        auto [o3, o4] = split(q, rk2 - 1);
        int o5 = merge(merge(o1, o4), merge(o3, o2));
        Ans += getVal(o5);
      }
      break;
    }
    case 2:
      Ans -= getVal(find(x));
      updH(x, y);
      Ans += getVal(find(x));
      break;
    case 3:
      Ans -= getVal(find(x));
      updF(x, y);
      Ans += getVal(find(x));
      break;
    }
    Ans = (Ans % mod + mod) % mod;
    cout << Ans << '\n';
  }
}
} // namespace
```
