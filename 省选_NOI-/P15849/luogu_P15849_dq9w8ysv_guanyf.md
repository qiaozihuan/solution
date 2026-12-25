性质题。

首先可以钦定大小关系，限制形如 $a_i \le a_j, b_i \le b_j, -k \le c_i - c_j \le k$，然后 cdq 做到 $6 \times n\log^2 n$。

考虑怎么降掉一个 $\log$，发现区间往两边扩展时候，它的极值只会不变，减一或者加一，且减到 $0$ 后一定会增加。那么如果它的极值没有到 $k$，则往两边扩展一定是不劣的，直到碰到 $k$，也就是说所有极值小于 $k$ 的区间一定不优。所以说第三个限制只需要考虑 $|c_i - c_j| = k$ 的情况，成功减掉一个 $\log$。

除此之外，如果区间 $[1, n]$ 满足条件则有可能 $|c_i - c_j| < k$，需要特判。

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; i++)
#define per(i, x, y) for (int i = x; i >= y; i--)
#define chkmax(x, y) (x = max(x, y))
#define chkmin(x, y) (x = min(x, y))
#define pb push_back
// #define int long long
using namespace std;

const int MAXN = 2e5 + 5;

int n, k, c[MAXN], s[MAXN][4], ans;
struct node {
  int v1, v2, v3, id;
} a[MAXN];

#define ls (rt << 1)
#define rs (rt << 1 | 1)
#define mid (l + r >> 1)
vector<int> pos;
int mx[MAXN << 1], mn[MAXN << 1];
void update(int x, int v) {
  x += n;
  chkmax(mx[x], v), chkmin(mn[x], v), pos.pb(x);
}
pair<int, int> query(int x) {
  x += n;
  if (x < 0 || x > 2 * n) return {0, n + 1};
  return {mx[x], mn[x]};
}
void clear() {
  for (int i : pos) mx[i] = 0, mn[i] = n + 1;
  pos.clear();
}
int T[4] = {0, 1, 2, 3};

void cdq(int l, int r) {
  if (l == r) return;
  cdq(l, mid), cdq(mid + 1, r), clear();
  for (int i = mid + 1, j = l; i <= r; i++) {
    for (; j <= mid && a[j].v2 <= a[i].v2; j++) update(a[j].v3, a[j].id);
    auto [R, L] = query(a[i].v3 - k);
    auto [R2, L2] = query(a[i].v3 + k);
    chkmax(ans, max(R, R2) - a[i].id),chkmax(ans, a[i].id - min(L, L2));
  }
  inplace_merge(a + l, a + mid + 1, a + r + 1, [](node x, node y) { return x.v2 < y.v2; });
}

signed main() {
#ifndef ONLINE_JUDGE
  // freopen(".in", "r", stdin);
#endif
  auto start = std::chrono::high_resolution_clock::now();
  cin.tie(0)->ios::sync_with_stdio(0);
  cin >> n >> k;
  rep(i, 1, n) cin >> c[i], s[i][1] = s[i - 1][1], s[i][2] = s[i - 1][2], s[i][3] = s[i - 1][3], s[i][c[i]]++;
  rep(i, 0, 2 * n) mx[i] = 0, mn[i] = n + 1;
  do {
    rep(i, 0, n) a[i].v1 = s[i][T[1]] - s[i][T[2]], a[i].v2 = s[i][T[2]] - s[i][T[3]], a[i].v3 = s[i][T[1]] - s[i][T[3]], a[i].id = i;
    sort(a, a + 1 + n, [](node x, node y) { return x.v1 < y.v1; });
    cdq(0, n);
  } while (next_permutation(T + 1, T + 4)); 
  if (max({s[n][1], s[n][2], s[n][3]} ) - min({s[n][1], s[n][2], s[n][3]}) <= k) ans = n;
  cout<< ans;
  return 0;
}
```
