首先我们用一棵区间赋值查区间 $\max$ 的线段树求出每块积木落下后底边的纵坐标。

然后我们对于高度扫描线，用一棵线段树维护区间中不封口洞的个数，这可以通过维护（纵坐标，洞的个数，左边是否有空，右边是否有空）来轻松维护。

![](https://cdn.luogu.com.cn/upload/image_hosting/0gno1jh7.png)

如上图中洞 $1,2$，我们少考虑了两种情况，我们只需查询 $l_i,r_i+1$ 上的积木编号即可解决，细节并不多，时间复杂度 $\mathcal O(n\log n)$，常数略大。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,l,r) for (int i = l; i <= r; i ++)
#define rrp(i,l,r) for (int i = l; i >= r; i --)
const int N = 1e6 + 5, mod = 1e9 + 7;
bool st;
struct Sgt {
  int tg1[N << 2], tg2[N << 2], id[N << 2];
  struct val {
    int mx, cnt, l, r;
    val operator+(val o) {
      int mm = max(mx, o.mx);
      if (o.mx < mm) return {mx, cnt, l, 1};
      if (mx < mm) return {o.mx, o.cnt, 1, o.r};
      return {mm, cnt + o.cnt + (r || o.l), l, o.r};
    }
  } a[N << 2];
  void init(int c, int l, int r) {
    a[c] = {0, 0, 0, 0}, tg1[c] = tg2[c] = id[c] = 0;
    if (l == r) return ;
    int mid = l + r >> 1;
    init(c << 1, l, mid), init(c << 1 | 1, mid + 1, r);
  }
  void tag1(int c, int v) { a[c] = {v, 0, 0, 0}, tg1[c] = v; }
  void tag2(int c, int v) { id[c] = tg2[c] = v; }
  void down(int c) {
    if (tg1[c]) tag1(c << 1, tg1[c]), tag1(c << 1 | 1, tg1[c]), tg1[c] = 0;
    if (tg2[c]) tag2(c << 1, tg2[c]), tag2(c << 1 | 1, tg2[c]), tg2[c] = 0;
  }
  void upd1(int x, int y, int v, int c, int l, int r) {
    if (x <= l && r <= y) return tag1(c, v);
    int mid = l + r >> 1; down(c);
    if (x <= mid) upd1(x, y, v, c << 1, l, mid);
    if (mid < y) upd1(x, y, v, c << 1 | 1, mid + 1, r);
    a[c] = a[c << 1] + a[c << 1 | 1];
  }
  void upd2(int x, int y, int v, int c, int l, int r) {
    if (x <= l && r <= y) return tag2(c, v);
    int mid = l + r >> 1; down(c);
    if (x <= mid) upd2(x, y, v, c << 1, l, mid);
    if (mid < y) upd2(x, y, v, c << 1 | 1, mid + 1, r);
    a[c] = a[c << 1] + a[c << 1 | 1];
  }
  int qq(int p, int c, int l, int r) {
    if (l == r) return id[c];
    int mid = l + r >> 1; down(c);
    if (p <= mid) return qq(p, c << 1, l, mid);
    return qq(p, c << 1 | 1, mid + 1, r);
  }
  val qry(int x, int y, int c, int l, int r) {
    if (x <= l && r <= y) return a[c];
    int mid = l + r >> 1; down(c);
    if (y <= mid) return qry(x, y, c << 1, l, mid);
    if (mid < x) return qry(x, y, c << 1 | 1, mid + 1, r);
    return qry(x, y, c << 1, l, mid) + qry(x, y, c << 1 | 1, mid + 1, r);
  }
} T;
int n, V = 1e5, id[N], ans[N];
struct node { int l, r, h, s; } a[N];
void fakemain() {
  cin >> n;
  rep (i, 1, n) {
    cin >> a[i].l >> a[i].r >> a[i].h, id[i] = i;
    a[i].s = T.qry(a[i].l + 1, a[i].r, 1, 0, V).mx;
    T.upd1(a[i].l + 1, a[i].r, a[i].h + a[i].s, 1, 0, V);
  }
  T.init(1, 0, V);
  sort(id + 1, id + 1 + n, [&](int x, int y) { 
    return a[x].s != a[y].s ? a[x].s < a[y].s : x < y; 
  });
  rep (_, 1, n) { int i = id[_];
    auto tmp = T.qry(a[i].l + 1, a[i].r, 1, 0, V);
    ans[i] += tmp.cnt;
    if (tmp.l && T.qry(a[i].l, a[i].l, 1, 0, V).mx >= a[i].s) {
      int id = T.qq(a[i].l, 1, 0, V);
      if (a[id].s + a[id].h >= a[i].s) ans[max(i, id)] ++;
    }
    if (tmp.r && T.qry(a[i].r + 1, a[i].r + 1, 1, 0, V).mx >= a[i].s) {
      int id = T.qq(a[i].r + 1, 1, 0, V);
      if (a[id].s + a[id].h >= a[i].s) ans[max(i, id)] ++;
    }
    T.upd1(a[i].l + 1, a[i].r, a[i].s + a[i].h, 1, 0, V);
    T.upd2(a[i].l + 1, a[i].r, i, 1, 0, V);
  }
  rep (i, 1, n) cout << ans[i] << '\n';
}
bool ed;
signed main() {
cin.tie(0)->ios::sync_with_stdio(0);
  int T = 1;
  while (T --) fakemain();
  cerr << 1. * clock() / 1000000 << "s\n";
  return 0;
}
```
