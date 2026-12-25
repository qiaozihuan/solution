[link](https://www.luogu.com.cn/problem/P17516)

### 思路

$n$ 较小的时候是显然好做的。考虑基础的正三边形，把他按照正六边形的样子拼接起来，边长均为 $1$。这样每个点和 $6$ 个点有连边，在 $n\le100$ 时可以通过。

$n>100$ 时可以建出一个边长为 $0.2$ 的正方形网格。首先 $x\pm 5,y\pm 5$ 时可以满足；然后因为 $0.6^2+0.8^2=1^2$，在 $(x\pm3,y\pm4),(x\pm4,y\pm3)$ 的八个方向上也都能满足，这样每个点能连到 $12$ 条边。但是这种情况在 $n$ 比较小的时候叠不满边，所以需要拼上前面的做法。

### 代码

赛事原味代码，保留了 checker。

```cpp
// BLuemoon_
#include <bits/stdc++.h>

using namespace std;
using LL = long long;
using LD = long double;

const int kMaxN = 1e4 + 5;
const LL kP = 1e9 + 7;

LL T = 1, n, k, lim, ans;
pair<LL, LL> f[kMaxN];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  for (cin >> T; T; T--, ans = 0) {
    cin >> n, k = ceil(sqrt(n)), lim = 0.5 * n * log2(n) - n;
    // cout << lim << ' ';
    if (n <= 100) {
      for (LL i = 1; i <= k; i++) {
        for (LL j = 1; j <= k; j++) {
          f[(i - 1) * k + j] = {i * 8660254037844, j * 1e13 + (i & 1) * 5e12};
          // cout << f[(i - 1) * k + j].first << ' ' << f[(i - 1) * k + j].second << '\n';
        }
      }
    } else {
      for (LL i = 1; i <= k; i++) {
        for (LL j = 1; j <= k; j++) {
          f[(i - 1) * k + j] = {i * 2e12, j * 2e12};
        }
      }
    }
    for (int i = 1; i <= n; i++) {
      cout << f[i].first << ' ' << f[i].second << '\n';
    }
    for (int i = 1; i <= n; i++) {
      for (int j = i + 1; j <= n; j++) {
        LD p = (f[i].first - f[j].first) / 1e13, q = (f[i].second - f[j].second) / 1e13;
        p = fabsl(p), q = fabsl(q);
        LD dis = sqrtl(p * p + q * q) * 1e13;
        ans += labs(dis - 1e13) <= 1000;
      }
    }
    // cout << ans << '\n';
  }
  return 0;
}
```
