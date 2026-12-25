## P11520 [THUPC 2025 初赛] 骑行计划 题解

这里提供另外一种状态设计，这种设计其实更加自然一点但是不好转移，而且常数有点大。

首先是最基本的抽象，将每天需要骑行的时间抽象成一个柱子，然后骑行卡就相当于一个有代价的区间覆盖，现在询问最少需要多少代价可以将所有柱子覆盖。

对于一个 $a \times b$ 的矩形，如果没有骑行卡可以帮助的话最小代价就是 $a \times b \times c$，$c$ 为题目中给出的骑行代价。这样我们可以提前处理出对于任意 $a \times b$ 矩形的最小覆盖代价，不妨记其为 $w(a, b)$。

考虑状态 $dp(l, r)$，为 $l$ 到 $r$ 这些柱子被完全覆盖的最小代价。

考虑转移，最基本的区间转移就是：

$$
dp(l, r) = \min_{k}\{dp(l, k) + dp(k + 1, r)\}
$$

考虑使用骑行卡，那么我们需要指定一个区间高度 $t$，记 $g(t, l, r)$ 为区间中大于等于 $t$ 的方格数量。假如中间有若干区间 $(l_1, r_1), (l_2, r_2) \cdots$ 已经被完全覆盖了，那么转移就是：

$$
dp(l, r) = \min_{t}\{\min\{dp(l_1, r_1) - g(t + 1, l_1, r_1) \times c + dp(l_2, r_2) - g(t + 1, l_2, r_2) \times c \cdots\} + g(t + 1, l, r)\times c + w(t, r - l + 1)\}
$$

~~我承认这么很长一坨很难绷。~~

覆盖之后只有 $t$ 之上的方格需要考虑用 $c$ 的代价去填补，但是考虑到有些区间已经被完全覆盖了就会多算一部分代价，于是转移的过程中需要减掉。

将中间那坨东西抽出来，记 $f(t, l, r) = \min\{dp(l_1, r_1) - g(t, l_1, r_1)\times c + dp(l_2, r_2) - g(t, l_2, r_2) \times c \cdots\}$，会发现这个东西是可以用区间 dp 转移的，如何转移应该比较显然吧……

这样 $dp$ 的转移就变成了这样：
$$
dp(l, r) = \min\{\min_{t}\{f(t + 1, l, r) + w(t, r - l + 1) + g(t + 1, l, r)\times c\}, \min_{k}\{dp(l, k) + dp(k + 1, r)\}\}
$$

$f$ 的转移好像表达起来有一点点复杂，应该大家都能写出来吧。

$dp$ 的转移是 $O(n^3)$，但是 $f$ 的转移是 $O(n^4)$ 的，所以最后复杂度其实是 $O(n^3)$。

代码里有些变量和题解命名不一致，将就着看一下吧。

``` cpp
#include <iostream>
#include <cstring>
#include <random>
#define int long long

using std::cerr;
using std::cin;
using std::cout;

const char endl = '\n';
const int kMaxN = 205 + 100;

template <class type>
void upmin(type& a, const type& b) {
  a = std::min(a, b);
}

template <class type>
void upmax(type& a, const type& b) {
  a = std::max(a, b);
}

int n, m, c;
int s[kMaxN];

// 覆盖高度为i, 长度为 j 矩形的代价
int fill[kMaxN][kMaxN];
int dp[kMaxN][kMaxN];
int g[kMaxN][kMaxN][kMaxN];
int sum[kMaxN][kMaxN];

int geq(int t, int l, int r) {
  if (l > r) return 0;
  return sum[t][r] - sum[t][l - 1];
}

signed main() {
  cin.tie(nullptr)->sync_with_stdio(false), cout.tie(nullptr), cerr.tie(nullptr);
  cin >> n >> m >> c;
  for (int i = 0; i <= 160; i++) {
    for (int j = 0; j <= 160; j++) {
      fill[i][j] = i * j * c;
    }
  }
  for (int i = 1; i <= n; i++) {
    cin >> s[i];
    for (int j = 1; j <= s[i]; j++) sum[j][i] = s[i] - j + 1;
  }
  for (int i = 1, w, d, t; i <= m; i++) {
    cin >> w >> d >> t;
    upmin(fill[t][d], w);
  }
  for (int i = 151; i >= 0; i--) {
    for (int j = 151; j >= 0; j--) {
      upmin(fill[i][j], fill[i][j + 1]);
      upmin(fill[i][j], fill[i + 1][j]);
    }
    for (int j = 1; j <= 150; j++) {
      sum[i][j] += sum[i][j - 1];
    }
  }
  memset(dp, 0x3f, sizeof(dp));
  for (int len = 1; len <= n; len++) {
    for (int l = 1, r = len; r <= n; l++, r++) {
      if (len == 1) dp[l][r] = s[l] * c;
      for (int k = l; k < r; k++) {
        upmin(dp[l][r], dp[l][k] + dp[k + 1][r]);
      }
      for (int t = 151; t >= 0; t--) {
        g[t][l][r] = std::min(g[t][l + 1][r], g[t][l][r - 1]);
        for (int k = l; k < r; k++) {
          upmin(g[t][l][r], g[t][l][k] + g[t][k + 1][r]);
        }
        int now = geq(t + 1, l, r) * c + g[t + 1][l][r] + fill[t][len];
        upmin(dp[l][r], now);
      }
      for (int t = 0; t <= 151; t++) {
        upmin(g[t][l][r], dp[l][r] - geq(t, l, r) * c);
      }
    }
  }
  cout << dp[1][n] << endl;
  return 0;
}
```
