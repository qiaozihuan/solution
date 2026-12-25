可以发现当串内存在 `110` 或 `101` 时就会继续改变，`101` 在一次操作后就会变为 `100` 不再移动，而 `110` 则会变化为 `111` 并将该子串后面的字符变为 $0$，重新出现 `110`，也就是要操作 $0$ 到序列末尾的长度次操作才能不再改变。

考虑用线段树找出 `101` 和出现最早的 `110`，记录线段树上每个节点对应的区间最前面的两个字符和最后面的两个字符，合并的时候判断有没有合并出 `101` 和 `110` 即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int kMaxN = 4000005;
int tr[4 * kMaxN], rt[4 * kMaxN];
char trl[4 * kMaxN], trll[4 * kMaxN], trr[4 * kMaxN], trrr[4 * kMaxN];
bool tr1[4 * kMaxN], rt1[4 * kMaxN], tag[4 * kMaxN];
string a;
int n, q;
void pushup(int x, int y) {
  tr[x] = min(tr[x << 1], tr[x << 1 | 1]);
  rt[x] = min(rt[x << 1], rt[x << 1 | 1]);
  tr1[x] = tr1[x << 1] | tr1[x << 1 | 1];
  rt1[x] = rt1[x << 1] | rt1[x << 1 | 1];
  trl[x] = trl[x << 1], trr[x] = trr[x << 1 | 1];
  trll[x] = (trll[x << 1] == '2' ? trl[x << 1 | 1] : trll[x << 1]);
  trrr[x] = (trrr[x << 1 | 1] == '2' ? trr[x << 1] : trrr[x << 1 | 1]);
  if (trr[x << 1] == '1' && trl[x << 1 | 1] == '0' && trll[x << 1 | 1] == '1') tr1[x] = 1;
  if (trr[x << 1] == '0' && trl[x << 1 | 1] == '1' && trll[x << 1 | 1] == '0') rt1[x] = 1;
  if (trrr[x << 1] == '1' && trr[x << 1] == '0' && trl[x << 1 | 1] == '1') tr1[x] = 1;
  if (trrr[x << 1] == '0' && trr[x << 1] == '1' && trl[x << 1 | 1] == '0') rt1[x] = 1;
  if (trr[x << 1] == '1' && trl[x << 1 | 1] == '1' && trll[x << 1 | 1] == '0') tr[x] = min(tr[x], y + 2);
  if (trr[x << 1] == '0' && trl[x << 1 | 1] == '0' && trll[x << 1 | 1] == '1') rt[x] = min(rt[x], y + 2);
  if (trrr[x << 1] == '1' && trr[x << 1] == '1' && trl[x << 1 | 1] == '0') tr[x] = min(tr[x], y + 1);
  if (trrr[x << 1] == '0' && trr[x << 1] == '0' && trl[x << 1 | 1] == '1') rt[x] = min(rt[x], y + 1);
 // cout << x << " " << tr[x] << " " << rt[x] << " " << trr[x << 1] << " " << trl[x << 1 | 1] << " " << trll[x << 1 | 1] << "!!\n";
}
char flip(char c) {
  return (c == '1' ? '0' : (c == '2' ? '2' : '1'));
}
void up(int x) {
  tag[x] ^= 1;
  swap(tr[x], rt[x]), swap(tr1[x], rt1[x]);
  trl[x] = flip(trl[x]), trll[x] = flip(trll[x]), trr[x] = flip(trr[x]), trrr[x] = flip(trrr[x]);
}
void build(int x, int l, int r) {
  tag[x] = 0;
  if (l == r) {
    tr[x] = rt[x] = n + 1;
    tr1[x] = rt1[x] = 0;
    trl[x] = trr[x] = a[l];
    trll[x] = trrr[x] = '2';
    return;
  }
  int mid = (l + r) >> 1;
  build(x << 1, l, mid), build(x << 1 | 1, mid + 1, r);
  pushup(x, mid);
}
void pushdown(int x) {
  if (tag[x]) {
    tag[x] = 0;
    up(x << 1), up(x << 1 | 1);
  }
}
void change(int x, int l, int r, int ql, int qr) {
  if (ql <= l && r <= qr) {
    up(x);
   // cout << x << " " << l << " " << r << " " << " " << trl[x] << " " << trr[x] << " " << tr[x] << " " << tr1[x] << " " << rt[x] << '\n';
    return;
  }
  int mid = (l + r) >> 1;
  pushdown(x);
  if (ql <= mid) {
    change(x << 1, l, mid, ql, qr);
  }
  if (qr > mid) {
    change(x << 1 | 1, mid + 1, r, ql, qr);
  }
  pushup(x, mid);
 // cout << x << " " << l << " " << r << " " << " " << trl[x]<< " " << trr[x] << " " << tr[x] << " " << tr1[x] << " " << rt[x] << '\n';
}
signed main() {
   ios::sync_with_stdio(0);
   cin.tie(0), cout.tie(0);
  int t;
  cin >> t >> t;
  while (t--) {
    cin >> n >> q;
    cin >> a;
    a = " " + a;
    build(1, 1, n);
    int ans = 0;
    if (tr[1] <= n) {
      ans ^= n - tr[1] + 1;
     // cout << (n - tr[1] + 1) << '\n';
    } else {
      ans ^= tr1[1];
     // cout << tr1[1] << '\n';
    }
    for (int i = 1; i <= q; i++) {
      int l, r;
      cin >> l >> r;
      change(1, 1, n, l, r);
      if (tr[1] <= n) {
        ans ^= (i + 1) * (n - tr[1] + 1);
      //  cout << (n - tr[1] + 1) << '\n';
      } else {
        ans ^= (i + 1) * tr1[1];
      //  cout << tr1[1] << '\n';
      }
    }
    cout << ans << '\n';
  }
  return 0;
}
```
