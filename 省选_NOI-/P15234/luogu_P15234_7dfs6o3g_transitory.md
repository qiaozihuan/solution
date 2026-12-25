可爱喵喵矩阵快速幂优化 DP。

考虑朴素 DP。

我们可以定义 $dp_{i,0/1/2}$ 表示前 $i-1$ 列填满且第 $i$ 列第一行为空且第二行不为空/第二行为空且第一行不为空/第一行和第二行都不为空的方案数。

则对于第 $i$ 列，$i-1$ 列的空可以用 A，C 或 E 去填。

若 $i-1$ 列没有空则可以放置 A，B 或 D。

虽然 $n$ 很大，但是 $m$ 很小，若我们能快速求出 $2$ 行 $x$ 列没有障碍放置的方案数，就能节省掉 $n$ 中大段没有障碍的格子，大大提升效率。

我们定义 $dp_i$ 表示 $2$ 行 $i$ 列没有障碍的方格填满的方案数。

BE，CD 都能凑成 $2\times 3$ 的长方形砖块。

AB，AC，AD，AE 都能凑成 $2\times 2$ 的长方形砖块。

两个 A 可以凑成 $2\times 1$ 的长方形砖块。


则显然 $dp_i=dp_{i-1}+4\times dp_{i-2}+2\times dp_{i-3}$，初始值 $dp_0=1,dp_1=1,dp_2=5$。

这个可以用矩阵快速幂优化，结合朴素 DP 即可求出答案。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1e9 + 7;
map<int, int> mp;
struct ccf {
  int n, m;
  int a[5][5];
  ccf() : n(0), m(0) {
    memset(a, 0, sizeof a);
  }
  ccf(int x, int y) : n(x), m(y) {
    memset(a, 0, sizeof a);
  }
  ccf(int k) : n(k), m(k) {
    memset(a, 0, sizeof a);
    for (int i = 1; i <= k; i++) a[i][i] = 1;
  }
  ccf operator*(ccf b) {
    ccf c(n, b.m);
    for (int i = 1; i <= n; i++) {
      for (int j = 1; j <= b.m; j++) {
        for (int k = 1; k <= m; k++) {
          c.a[i][j] += (a[i][k] * b.a[k][j]) % mod;
          c.a[i][j] %= mod;
        }
      }
    }
    return c;
  }
};
ccf qpow(ccf a, int b) {
  ccf ans(a.n);
  while (b) {
    if (b & 1) ans = ans * a;
    a = a * a;
    b >>= 1;
  }
  return ans;
}
set<pair<int, int>> vis;
int work(int n) {
  if (mp.count(n)) return mp[n];
  if (n < 0) return 0;
  if (n == 0) return 1;
  if (n == 1) return 1;
  if (n == 2) return 5;
  ccf b(3, 3);
  b.a[1][1] = 1, b.a[2][1] = 4, b.a[3][1] = 2;
  b.a[1][2] = 1, b.a[2][2] = 0, b.a[3][2] = 0;
  b.a[1][3] = 0, b.a[2][3] = 1, b.a[3][3] = 0;
  ccf a(1, 3);
  a.a[1][1] = 5, a.a[1][2] = 1, a.a[1][3] = 1;
  // a = a * b;
  // cout << a.a[1][1] << "\n";
  // return 0;
  ccf ans = a * qpow(b, n - 2);
  return mp[n] = ans.a[1][1] % mod;
}
int dp[100005][3];
int n, m, tot;
int a[100005];
bool f[100005][3];
signed main() {
  ios::sync_with_stdio(false);
  cin.tie(0);
  cout.tie(0);
  // cout<<work(100000)<<"\n";
  cin >> n >> m;
  // cout << work(n) << "\n";
  for (int i = 1; i <= m; i++) {
    int x, y;
    cin >> x >> y;
    vis.insert({y, x});
    a[++tot] = y;
  }
  vis.insert({n + 1, 1});
  vis.insert({n + 1, 2});
  a[++tot] = n + 1;
  sort(a + 1, a + tot + 1);
  tot = unique(a + 1, a + tot + 1) - a - 1;
  for (int i = 1; i <= tot; i++) {
    f[i][1] = vis.count({a[i], 1});
    f[i][2] = vis.count({a[i], 2});
  }
  // if (tot == 2) {
  //   cout << work(a[1] - 1) * work(n - a[1]) % mod;
  //   return 0;
  // }

  dp[0][2] = 1;
  for (int i = 1; i <= tot; i++) {
    int x[3], y[3];
    int l = a[i - 1] + 1, r = a[i] - 1;
    for (int k = 0; k <= 2; k++) {
      x[k] = dp[i - 1][k] * work(r - l + 1) % mod, y[k] = dp[i - 1][k] * work(r - l) % mod;
    }
    for (int j = 0; j <= 2; j++) {
      if (j == 0 && f[i][1] || j == 1 && f[i][2]) continue;
      for (int k = 0; k <= 2; k++) {
        if (j == 0 || j == 1) {
          if (k == 0 || k == 1) {
            dp[i][j] += x[k];
            dp[i][j] += y[k];
          } else {
            dp[i][j] += x[k];
          }
        } else {
          if (!f[i][1] || !f[i][2]) {
            if (k == 0 || k == 1) {
              dp[i][j] += dp[i - 1][k] * work(r - l - 1) % mod;
              dp[i][j] += y[k];
            } else {
              dp[i][j] += y[k];
            }
          } else {
            if (k == 0 || k == 1) {
              dp[i][j] += y[k];
              dp[i][j] += x[k];
            } else {
              dp[i][j] += x[k];
            }
          }
        }
      }
      dp[i][j] %= mod;
    }
  }
  // cout << dp[1][2];
  // cout << dp[2][2];
  cout << dp[tot][2];
  return 0;
}
```
