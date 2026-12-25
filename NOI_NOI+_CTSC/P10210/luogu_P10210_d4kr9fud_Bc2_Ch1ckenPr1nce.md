## Solution

我觉得分讨做法思路非常美妙而且代码短。

考虑相邻两个石柱 $h_i, h_{i + 1}$，根据题目要求 $r_i < r_{i + 1}$，有如下几种情况（解不等式过程省略）：

+ 如果选择 $r_i = h_i$，$r_{i + 1} = h_{i + 1}$，需要满足 $h_i < h_{i + 1}$，反之则不行；
+ 如果选择 $r_i = 2L - h_i$，$r_{i + 1} = 2L - h_{i + 1}$，需要满足 $h_i > h_{i + 1}$，反之则不行；
+ 如果选择 $r_i = 2L - h_i$，$r_{i + 1} = h_{i + 1}$，需要满足 $h_i + h_{i + 1} > 2L$，反之则不行；
+ 如果选择 $r_i = h_i$，$r_{i + 1} = 2L - h_{i + 1}$，需要满足 $h_i + h_{i + 1} < 2L$，反之则不行。

那么可以推出以下几条限制：

+ 如果 $h_i \le h_{i + 1}$ 并且 $h_i + h_{i + 1} \le T$，那么必须有 $r_i = h_i$。
+ 如果 $h_i \le h_{i + 1}$ 并且 $h_i + h_{i + 1} \ge T$，那么必须有 $r_{i + 1} = h_{i + 1}$。
+ 如果 $h_i \ge h_{i + 1}$ 并且 $h_i + h_{i + 1} \le T$，那么必须有 $r_{i + 1} = 2L - h_{i + 1}$。
+ 如果 $h_i \ge h_{i + 1}$ 并且 $h_i + h_{i + 1} \ge T$，那么必须有 $r_i = 2L - h_i$。

考虑两种情况。

**第一种**是存在一个波峰，即 $h_{i - 1} 
\le h_i \ge h_{i + 1}$，如果此时 $T \le \min(h_{i - 1} + h_i, h_i + h_{i + 1})$，那么可以拆成两种限制：

+ $h_{i - 1} \le h_i$ 并且 $h_{i - 1} + h_i \ge T$：必须有 $r_i = h_i$；
+ $h_i \ge h_{i + 1}$ 并且 $h_i + h_{i + 1} \ge T$：必须有 $r_i = 2L - h_i$。

矛盾了！也就是说必须有 $T > \min(h_{i - 1} + h_i, h_i + h_{i + 1})$。

**第二种**是存在一个波谷，即 $h_{i - 1} \ge h_i \le h_{i + 1}$，同样的可以得到必须有 $T < \max(h_{i - 1} + h_i, h_i + h_{i + 1})$。

接下来就可以愉快的计数了。

考虑固定左端点 $u$，随着终点 $v$ 往右移，限制条件越来越多。一旦某个 $v$ 不合法了，再往后的 $v$ 肯定也不合法。这意味着固定起点，合法的终点是一段连续的范围。

0.01s 想到二分右端点 $v$，怎么检查答案？很显然，用 ST 表预处理一段区间内 $T$ 的限制，取 $P_{l, r} = \displaystyle \max\{i \in [l + 1, r - 1], h_{i - 1} \le h_i \ge h_{i + 1} \mid \min(h_{i - 1} + h_i, h_i + h_{i + 1})\}$，$Q_{l, r} = \displaystyle \min_{i \in [l + 1, r - 1]}\{i \in [l + 1, r - 1], h_{i - 1} \ge h_i \le h_{i + 1} \mid \max(h_{i - 1} + h_i, h_i + h_{i + 1})\}$，则显然有 $P_{l, r} < T < Q_{l, r}$。

只要 $\text{mid} - i \le 1$（即区间长度是 $2$）或者 $P < Q$ 那么 $\text{mid}$ 就是一个合法右端点。

二分答案即可。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 5e5 + 30, kLog = 20;

ll n, h[kMaxN], f[kMaxN][kLog], g[kMaxN][kLog], ans;

ll QueryMax(ll l, ll r) {
  ll k = __lg(r - l + 1);
  return max(f[l][k], f[r - (1 << k) + 1][k]);
}

ll QueryMin(ll l, ll r) {
  ll k = __lg(r - l + 1);
  return min(g[l][k], g[r - (1 << k) + 1][k]);
} 

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; ++ i) {
    cin >> h[i];
  }
  for (int i = 2; i < n; ++ i) {
    f[i][0] = -1e18, g[i][0] = 1e18;
    if (h[i - 1] <= h[i] && h[i] >= h[i + 1]) {
      f[i][0] = min(h[i - 1] + h[i], h[i] + h[i + 1]);
    }
    if (h[i - 1] >= h[i] && h[i] <= h[i + 1]) {
      g[i][0] = max(h[i - 1] + h[i], h[i] + h[i + 1]);
    }
  }
  for (int j = 1; (1 << j) <= n; ++ j) {
    for (int i = 1; i + (1 << j) - 1 <= n; ++ i) {
      f[i][j] = max(f[i][j - 1], f[i + (1 << (j - 1))][j - 1]);
      g[i][j] = min(g[i][j - 1], g[i + (1 << (j - 1))][j - 1]);
    }
  }
  for (int i = 1, l, r, pos; i < n; ++ i) {
    l = i + 1, r = n, pos = -1;
    for (int mid; l <= r; ) {
      mid = (l + r) >> 1;
      if (mid - i <= 1 || QueryMax(i + 1, mid - 1) < QueryMin(i + 1, mid - 1)) {
        l = mid + 1, pos = mid;
      } else {
        r = mid - 1;
      }
    }
    ans += pos - i;
  }
  cout << ans << '\n';
  return 0;
} 
```
