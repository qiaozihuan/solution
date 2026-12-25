几乎板子。

## 题意简述
已知一个点在时间 $[l,r]$ 内存在，且 $t$ 时间的位置为 $-\frac{1}{2}g(t-l)^2 + v(t-l) + a$。多次询问，每次询问加点或给出 $t$，求出 $t$ 时刻最高的点的高度。

## 思路
$$\begin{aligned}-\frac{1}{2}g(t-l)^2 + v(t-l) + a &= -\frac{1}{2}gt^2 - \frac{1}{2}gl^2 + glt + vt - vl + a \\ &= (gl + v)t + (a - \frac{1}{2}gl^2 -vl) - \frac{1}{2}gt^2\end{aligned}$$

注意到 $\frac{1}{2}gt^2$ 只和询问有关，我们可以先将它提出来，并把第 $i$ 个篮球化成一条直线 $y = (gl_i + v_i) x + (a_i - \frac{1}{2}gl_i^2 - vl)$。

这样就可以用李超线段树解决 $x = t$ 时 $y$ 的最大值，减去 $\frac{1}{2}gt^2$ 即可。

由于数据右三位小数而李超线段树只能维护整数，令 $t' = 10^3t$，则可以把直线化为 $y = \frac{gl_i + v_i}{10^3}x + (a_i - \frac{1}{2}gl_i^2 - vl)$，查询时直接查 $10^3t$ 即可。

令 $V = 10^9$，则插入时空复杂度 $O(\log^2 V)$，查询时空复杂度 $O(\log V)$。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
using ld = long double;
constexpr ld g = 9.8;
struct seg {
  ld k, b;
  seg(ld _k = 0, ld _b = -1e100L) : k(_k), b(_b) {}
  inline ld operator()(ld x) { return k * x + b; }
} a[100007];
struct LiChao {
  int tree[40000000];
  int ls[40000000];
  int rs[40000000];
  int cur = 0;
  int rt = 0;
  void upd(int d, int l, int r, int &p) {
    if (!p)
      p = ++cur;
    int mid = (l + r) >> 1;
    if (a[d](mid) > a[tree[p]](mid))
      swap(d, tree[p]);
    if (a[d](l) > a[tree[p]](l))
      upd(d, l, mid, ls[p]);
    if (a[d](r) > a[tree[p]](r))
      upd(d, mid + 1, r, rs[p]);
  }
  void update(int s, int e, int d, int l, int r, int &p) {
    if (!p)
      p = ++cur;
    if (s <= l && r <= e) {
      upd(d, l, r, p);
      return;
    }
    int mid = (l + r) >> 1;
    if (s <= mid)
      update(s, e, d, l, mid, ls[p]);
    if (mid < e)
      update(s, e, d, mid + 1, r, rs[p]);
  }
  int query(int pos, int l, int r, int p) {
    if (!p)
      return 0;
    if (l == r)
      return tree[p];
    int mid = (l + r) >> 1;
    int ans = tree[p], tmp;
    if (pos <= mid) {
      tmp = query(pos, l, mid, ls[p]);
      if (tmp != 0 && a[tmp](pos) > a[ans](pos))
        ans = tmp;
    } else {
      tmp = query(pos, mid + 1, r, rs[p]);
      if (tmp != 0 && a[tmp](pos) > a[ans](pos))
        ans = tmp;
    }
    return ans;
  }
} t;
int q;
int cnt = 0;
string op;
ld x, v, l, r;
int idx;
signed main() {
  cin.tie(nullptr);
  cout.tie(nullptr);
  ios::sync_with_stdio(false);
  cin >> q;
  while (q--) {
    cin >> op;
    if (op == "add") {
      cin >> x >> v >> l >> r;
      a[++cnt] = seg(0.001L * (g * l + v), x - 0.5L * g * l * l - v * l);
      t.update(int(1000 * l), int(1000 * r), cnt, -1000000000, 1000000000,
               t.rt);
    } else if (op == "query") {
      cin >> x;
      idx = t.query(int(1000 * x), -1000000000, 1000000000, t.rt);
      if (idx == 0)
        cout << "Undefined\n";
      else
        cout << fixed << setprecision(9)
             << a[idx](1000.0L * x) - 0.5L * g * x * x << '\n';
    }
  }
}
```
