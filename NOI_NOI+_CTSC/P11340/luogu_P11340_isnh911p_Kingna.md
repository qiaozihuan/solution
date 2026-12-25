> 引理 $1$：每一个场地的可能获胜选手是一个前缀。
>
> 证明：如果存在 $x,y$，若 $y$ 可能获胜且 $x$ 不可能获胜，那么可以让 $y$ 先把除了 $x$ 的全部打败，再让 $x$ 打败 $y$。则 $x$ 可以获胜。矛盾。

> 引理 $2$：三个场地的可能获胜的前缀集合相同。
>
> 证明：如果前缀集合不相同，意味着有一个集合 $x$ 可以获胜，而另一个集合 $x$ 不能获胜。一个人可以获胜那么在三个集合中都应该获胜。矛盾。

一个重大发现：如果我们找到第一个前缀长度 $x$ 使得前缀集合相同，那么 $[x+1,n]$ 后面的那些数不可能成为获胜选手。

所以我们找到第一个前缀集合相同的 $x$，可以使用哈希加分块做到 $O(q\sqrt n)$。但是我们有一种更优的做法，我们定义 $f(i)$ 表示有多少人的 $\max\{r_{j,1},r_{j,2},r_{j,3}\}\leq i$。我们找到第一个 $f(i)=i$ 的 $i$ 即可。使用线段树维护可以做到 $O(n\log n)$。

::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 3e5 + 5;

int n, a[N], b[N], c[N], posa[N], posb[N], posc[N], q, l[N], r[N], f[N], g[N];

struct tt {
  int op, x, y, p;
}ed[N];

struct edge {
  int l, r, lazy, minn;  
}tree[N * 4];

void push_up(int p) {
  tree[p].minn = min(tree[p << 1].minn, tree[p << 1 | 1].minn);
}

void push_down(int p) {
  if (tree[p].lazy) {
    tree[p << 1].lazy += tree[p].lazy; tree[p << 1].minn += tree[p].lazy;
    tree[p << 1 | 1].lazy += tree[p].lazy; tree[p << 1 | 1].minn += tree[p].lazy;
    tree[p].lazy = 0;
  }
}

void build(int p, int l, int r) {
  tree[p].l = l, tree[p].r = r;
  if (l == r) return;
  int mid = (l + r) >> 1;
  build(p << 1, l, mid);
  build(p << 1 | 1, mid + 1, r);
}
 
void modify(int p, int l, int r, int v) {
  if (l <= tree[p].l && tree[p].r <= r) {
    tree[p].lazy += v;
    tree[p].minn += v;
    return;
  }
  push_down(p);
  int mid = (tree[p].l + tree[p].r) >> 1;
  if (l <= mid) modify(p << 1, l, r, v);
  if (r > mid) modify(p << 1 | 1, l, r, v);
  push_up(p); 
}

int query(int p, int l, int r) {
  if (l == r) return l;
  push_down(p);
  int mid = (l + r) >> 1;
  if (tree[p << 1].minn == 0) return query(p << 1, l, mid);
  return query(p << 1 | 1, mid + 1, r);
}

signed main() {
//  freopen("match.in", "r", stdin);
//  freopen("match.out", "w", stdout);
  cin >> n >> q;
  _for(i, 1, n) l[i] = n + 1;
  _for(i, 1, n) cin >> a[i], posa[a[i]] = i, l[a[i]] = min(l[a[i]], i), r[a[i]] = max(r[a[i]], i);
  _for(i, 1, n) cin >> b[i], posb[b[i]] = i, l[b[i]] = min(l[b[i]], i), r[b[i]] = max(r[b[i]], i);
  _for(i, 1, n) cin >> c[i], posc[c[i]] = i, l[c[i]] = min(l[c[i]], i), r[c[i]] = max(r[c[i]], i);
//  _for(i, 1, n) f[l[i]]++;
//  _for(i, 1, n) f[i] += f[i - 1];
  _for(i, 1, n) g[r[i]]++;
  _for(i, 1, n) g[i] += g[i - 1];
  build(1, 1, n);
  _for(i, 1, n) modify(1, i, i, i - g[i]);
  _for(i, 1, q) {
    cin >> ed[i].op;
    if (ed[i].op == 1) {
      cin >> ed[i].x;
      int t = query(1, 1, n);
      if (posa[ed[i].x] <= t) puts("DA");
      else puts("NE");
    }
    else {
      cin >> ed[i].p >> ed[i].x >> ed[i].y;
      int rnew = max({posa[ed[i].x], posb[ed[i].x], posc[ed[i].x]});
      modify(1, rnew, n, 1);
      rnew = max({posa[ed[i].y], posb[ed[i].y], posc[ed[i].y]});
      modify(1, rnew, n, 1);
      if (ed[i].p == 1) {
        int t1 = posa[ed[i].x], t2 = posa[ed[i].y];
        swap(a[t1], a[t2]);
        swap(posa[ed[i].x], posa[ed[i].y]);
      }
      if (ed[i].p == 2) {
        int t1 = posb[ed[i].x], t2 = posb[ed[i].y];
        swap(b[t1], b[t2]);
        swap(posb[ed[i].x], posb[ed[i].y]);
      }
      if (ed[i].p == 3) {
        int t1 = posc[ed[i].x], t2 = posc[ed[i].y];
        swap(c[t1], c[t2]);
        swap(posc[ed[i].x], posc[ed[i].y]);
      }
      rnew = max({posa[ed[i].x], posb[ed[i].x], posc[ed[i].x]});
      modify(1, rnew, n, -1);
      rnew = max({posa[ed[i].y], posb[ed[i].y], posc[ed[i].y]});
      modify(1, rnew, n, -1);
    }
  }
}
```
::::
