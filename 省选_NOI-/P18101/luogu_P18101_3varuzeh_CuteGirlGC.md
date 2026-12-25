常数极大的写法，应该随便卡，但是我过去了。

## Solution

首先，考虑将所有询问离线，将每个询问 $[l, r]$ 归类至 $r$。

首先考虑假设全部处理 $[1,m]$ 的询问怎么搞，这个显然可以用珂朵莉树处理。

然后考虑处理了 $[1,r]$ 之后，询问的左端点是 $l$ 如何处理。

发现珂朵莉树的所有段中，当前仅当这个段的颜色 $c\ge k$ 才会产生贡献。所以说我们扫描线一下就做完了。

均摊下来复杂度应该是 $O((m+q)\log n)$，因为我这里使用链表实现的珂朵莉树。

还是有问题的可以看看代码。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

const int kMaxN = 5e5 + 1;

int n, m, q, ans[kMaxN];
struct mod {
  int o, x;
} que[kMaxN];
struct qry {
  int l, id;
};
vector<qry> v[kMaxN];
struct node {
  node *nxt;
  int l, r, v;

  node() {}
  node(node *nxt, int l, int r, int v) : nxt(nxt), l(l), r(r), v(v) {}

  friend bool operator<(node a, node b) { return a.v < b.v; }
} *st;
unordered_map<int, int> h;

inline node *split(int m) {
  for (node *i = st; i; i = i->nxt) {
    if (i->l == m + 1) {
      return i;
    }
    if (i->l <= m && m + 1 <= i->r) {
      i->nxt = new node(i->nxt, m + 1, i->r, i->v);
      i->r = m;
      return i->nxt;
    }
  }
  return 0;
}

inline void assign(int l, int r, int v) {
  node *a = split(l - 1), *b = split(r);
  a->r = r, a->v = v, a->nxt = b;
}

inline int query(int l) {
  h.clear();
  for (node *i = st; i; i = i->nxt) {
    if (i->v >= l) {
      h[i->v] = 1;
    }
  }
  return h.size();
}

int main() {
  cin >> n >> m >> q;
  node a = node(nullptr, 1, n, 0);
  st = &a;
  for (int i = 1; i <= m; i++) {
    cin >> que[i].o >> que[i].x;
  }
  for (int i = 1, l, r; i <= q; i++) {
    cin >> l >> r;
    v[r].push_back({l, i});
  }
  for (int i = 1; i <= m; i++) {
    assign(que[i].o ? que[i].x : 1, que[i].o ? n : que[i].x, i);
    for (auto j : v[i]) {
      ans[j.id] = query(j.l);
    }
  }
  for (int i = 1; i <= q; i++) {
    cout << ans[i] << '\n';
  }
  return 0;
}
```
