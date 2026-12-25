模拟赛时碰到的，赛时唐了，把操作次数设到了状态里，把操作数拎出来就过了。

被删去的数一定构成若干个连续段，考虑对每个区间计算其能不能被完整删去和要操作几次才能删去。设 $dp_{l,r}$ 为区间 $[l,r]$ 中最多能进行几次操作，$cnt_{l,r}$ 为 $[l,r]$ 若能被完整删去，最少要几次操作。$dp_{l,r}$ 和 $cnt_{l,r}$ 可以枚举中间点转移，如果存在 $k \leq dp_{l,r}$ 使得 $sum_{l,r} - k \times r \equiv r  \pmod{m}$，就可以把除了在 $k$ 次操作中被删去的以外的所有数放一起删掉，用 $k+1$ 更新一下 $dp_{l,r}$ 和 $cnt_{l,r}$ 即可。

但若 $r = 0$ 可能会出现数已经在 $k$ 次中全被删完不能增加操作数的情况，但 $r = 0$ 的情况最大操作次数本来就不重要，不用考虑。

最后序列 DP 一下求出最大分数即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int kMaxN = 501;
#define int long long
int dp[kMaxN][kMaxN];
long long a[kMaxN], sum[kMaxN];
int cnt[kMaxN][kMaxN];
int f[kMaxN];
signed main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int n;
  long long d, s;
  cin >> n >> d >> s;
  for (int i = 1; i <= n; i++) {
    f[i] = 1e18;
    cin >> a[i];
    sum[i] = sum[i - 1] + a[i];
  }
  f[n + 1] = 1e18;
  int l, r;
  for (int k = 1; k <= n; k++) {
    for (int i = 1; i + k - 1 <= n; i++) {
      l = i, r = i + k - 1;
      cnt[l][r] = 1e9;
      dp[l][r] = 0;
    }
  }
  for (int k = 1; k <= n; k++) {
    for (int i = 1; i + k - 1 <= n; i++) {
      l = i, r = i + k - 1;
      for (int v = l; v < r; v++) {
        dp[l][r] = max(dp[l][r], dp[l][v] + dp[v + 1][r]);
        cnt[l][r] = min(cnt[l][r], cnt[l][v] + cnt[v + 1][r]);
      }
      for (int v = 0; v <= dp[l][r]; v++) {
        if ((sum[r] - sum[l - 1] + v * (d - s)) % d == s) {
          cnt[l][r] = min(cnt[l][r], v + 1);
        }
      }
      if ((sum[r] - sum[l - 1] + dp[l][r] * (d - s)) % d == s) {
        dp[l][r]++;
      }
    }
  }
  f[1] = 0;
  for (int i = 1; i <= n + 1; i++) {
    f[i] = min(f[i], f[i - 1] + a[i - 1]);
    for (int j = i; j <= n; j++) {
      if (cnt[i][j] != 1e9) {
        f[j + 1] = min(f[j + 1], f[i] + cnt[i][j] * s);
      }
    }
  }
  cout << (sum[n] - f[n + 1]) / d << '\n';
  return 0;
}
```
