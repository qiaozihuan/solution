对于旗杆，分析其高度，我们发现，贡献其实只由每一个高度上面，棋子的个数决定，若为 $c$ 则答案为 $\frac{c \times (c - 1)}{2}$。

那么答案就由高度上的棋子决定，我们需要使得每一个高度上面的旗子个数尽量小。

那么很容易想到直接对高度进行排序，从小到大处理每一个旗杆，由于所有高度上需要旗子的个数最小，那么对于每一个旗杆，需要加上 $x$ 个旗子，那么我们就需要当前的高度中找到当前旗子数量最少的 $x$ 个加上旗子，这样子贪心一定是最优的。

那么由于是从小到大的高度排序，那么每次由于高度的提升，一定会选择那些新的高度先加上旗子，那么每次可以发现，其实加上这个旗子的操作，是对最后 $x$ 个高度进行的。

我们如果维护这个高度序列是不增的，那么就可以保证最优，但是有可能有相等的情况，那么对每一个相同的从前往后加就可以保证不增性质。

那么二分加上区间加线段树即可。


```cpp
#include <bits/stdc++.h> 
#define int long long
#define sum(x) x * (x - 1) / 2

using namespace std;

const int kMaxN = 1e5 + 5;

struct Node {
  int h, k;
} a[kMaxN];
int n, ans;

struct Seg {
  int T[kMaxN << 2], g[kMaxN << 2];
  void Down(int x, int tl, int tr) {
    if (!g[x]) return;
    int mi = tl + tr >> 1;
    T[x * 2] += (mi - tl + 1) * g[x], T[x * 2 + 1] += (tr - mi) * g[x];
    g[x * 2] += g[x], g[x * 2 + 1] += g[x], g[x] = 0; 
  }
  void Add(int x, int tl, int tr, int l, int r) {
    if (l > r) return;
    if (l <= tl && tr <= r) {
      T[x] += (tr - tl + 1), g[x]++;
      return; 
    }
    Down(x, tl, tr);
    int mi = tl + tr >> 1;
    if (l <= mi) Add(x * 2, tl, mi, l, r);
    if (r > mi) Add(x * 2 + 1, mi + 1, tr, l, r);
    T[x] = T[x * 2] + T[x * 2 + 1]; 
  }
  int Ask(int x, int tl, int tr, int t) {
    if (tl == t && t == tr) return T[x];
    Down(x, tl, tr);
    int mi = tl + tr >> 1;
    if (t <= mi) return Ask(x * 2, tl, mi, t);
    else return Ask(x * 2 + 1, mi + 1, tr, t);
  }
} T;

signed main() {
  freopen("sails.in", "r", stdin);
  freopen("sails.out", "w", stdout);
  cin.tie(0)->sync_with_stdio(0);
  cin >> n;
  for (int i = 1; i <= n; i++) cin >> a[i].h >> a[i].k;
  sort(a + 1, a + n + 1, [](Node x, Node y) { return x.h < y.h; });
  for (int i = 1; i <= n; i++) {
    int val = T.Ask(1, 1, kMaxN - 1, a[i].h - a[i].k + 1), ql, qr;
    int l = 0, r = a[i].h + 1;
    for (; l + 1 < r; ) {
      int mi = l + r >> 1;
      if (T.Ask(1, 1, kMaxN - 1, mi) <= val) r = mi;
      else l = mi;
    }
    ql = r, l = 0, r = a[i].h + 1;
    for (; l + 1 < r; ) {
      int mi = l + r >> 1;
      if (T.Ask(1, 1, kMaxN - 1, mi) >= val) l = mi;
      else r = mi;
    }
    qr = l;
    int cnt = a[i].k - (a[i].h - qr);
    T.Add(1, 1, kMaxN - 1, ql, ql + cnt - 1), T.Add(1, 1, kMaxN - 1, qr + 1, a[i].h);
  }
  for (int i = 1; i < kMaxN; i++) ans += sum(T.Ask(1, 1, kMaxN - 1, i));
  cout << ans << '\n';
  return 0;
}
```
