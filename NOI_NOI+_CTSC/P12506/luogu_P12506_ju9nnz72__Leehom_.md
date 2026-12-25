## 题意

给出一个平面和 $n$ 个点，对于每个点对 $(i, j)$ 如果满足 $dis (i, j) \leq r$ 就连一条双向边。

对每个点求出是否在一个奇环上。

## 解法

将平面按照块长 $\frac{r}{2}$ 分块并对每块处理，随后并查集处理每个块之间和块内的连边。

## 代码

```cpp
// 39 X 03

#include <bits/stdc++.h>

#define ExSiz 39
#define BIT 21

using namespace std;
using ll = long long;
using db = double;
using pii = pair<int, int>;

const int N = 1e5 + ExSiz, Mod = 998244353;

int n, r, WXH, Sum, f[N << 1];
pii a[N];

vector<int> mp[N];

int gtid (int x, int y) {
  return x * 200000000 + y;
}

unordered_map<int, int> rk;
set<pii> s;

int seek (int x) {
  return f[x] == x ? x : f[x] = seek (f[x]);
}

void inco (int x, int y) {
  f[seek (x)] = seek (y);
}

ll sq (ll x) {
  return x * x;
} 

ll dis (int i, int j) {
  return 1ll * sq (a[i].first - a[j].first) + sq (a[i].second - a[j].second);
}

int main () {
  // freopen ("eightfour11.in", "r", stdin);
  // freopen ("eightfour.out", "w", stdout);
  ios :: sync_with_stdio (0), cin.tie (0);
  cin >> n >> r, WXH = r >> 1, iota (f + 1, f + (n << 1) + 1, 1);
  for (int i = 1; i <= n; ++i) {
    cin >> a[i].first >> a[i].second;
    rk[gtid(a[i].first / WXH, a[i].second / WXH)] = (rk[gtid(a[i].first / WXH, a[i].second / WXH)] ? rk[gtid(a[i].first / WXH, a[i].second / WXH)] : ++Sum);
    mp[rk[gtid(a[i].first / WXH, a[i].second / WXH)]].push_back (i);
    s.insert ({a[i].first / WXH, a[i].second / WXH});
    // cout << a[i].first / WXH << " " << a[i].second / WXH << '\n';
  }
  for (auto i : s) {
    if (mp[rk[gtid(i.first,i.second)]].size () >= 3) {
      for (auto j : mp[rk[gtid(i.first,i.second)]]) {
        inco (j, j + n);
        // cout << "1: " << j << '\n';
      }
    } else {
      for (auto j : mp[rk[gtid(i.first,i.second)]]) {
        for (auto k : mp[rk[gtid(i.first,i.second)]]) {
          if (j ^ k) {
            inco (j, k + n), inco (j + n, k);
            // cout << "2: " << j << " " << k << '\n';
          }
        }
      }
      for (int dx = -2; dx <= 2; ++dx) {
        for (int dy = -2; dy <= 2; ++dy) {
          // cout << rk[{i.first + dx, i.second + dy}] << '\n'; 
          if (!dx && !dy || !rk[gtid(i.first + dx, i.second + dy)]) continue;
          if (!rk.count(gtid(i.first + dx, i.second + dy))) continue;
          for (auto k : mp[rk[gtid(i.first + dx, i.second + dy)]]) {
            for (auto l : mp[rk[gtid(i.first,i.second)]]) {
              if (dis (k, l) <= 1ll * r * r) {
                inco (k, l + n), inco (k + n, l);
                // cout << "3: " << k << " " << l << '\n';
              }
            }
          }
        }
      }
    }
  }
  for (int i = 1; i <= n; ++i) {
    cout << (seek (i) == seek (i + n));
  }
  return 0 ^ 0;
}
```
