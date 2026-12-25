## Pre-story

NOIP 会考概率 DP 吗？我问我自己。

## Solution

首先换一个角度思考一下问题。

众所周知，期望是有线性性质的。

不妨定义 $x_t$ 表示摸出 $t$ 个球之后，出现次数最少的颜色的出现次数。

由于这种颜色还剩下 $n - x_t$ 个球，整个盒子还剩下 $nk - t$ 个球，因此第 $t + 1$ 次猜对的概率是 $\cfrac{n - x_t}{nk - t}$。

根据数学期望的线性性质，得到答案是：

$$\sum_{t = 0}^{nk - 1} \frac{n - \mathbb E[x_t]}{nk - t}$$

其中 $\mathbb E[x_t]$ 表示出现次数的期望。

怎么求这个东西？

我们先回忆一个数学知识。

对于一个非负整数随机变量 $X$，有：

$$\mathbb E[X] = \sum_{r = 1}^{+\infty} \text{Pr}(x \ge r)$$

由于本题中最少出现次数不可能超过 $n$，所以：

$$\mathbb E[X_r] = \sum_{r = 1}^{n} \Pr(x_t \ge r)$$

其中 $\Pr(x_t \ge r)$ 表示摸出 $t$ 个球之后，每一种颜色至少都出现了 $r$ 次的概率。

考虑用 DP 来计算。

令 $f_{r, i, t}$ 表示从固定的 $i$ 种颜色中，一共选出 $t$ 个球，并且每种颜色至少选出 $r$ 个球的方案数。

容易得到：

$$\text{Pr}(x_t \ge r) = \frac{f_{r, k, t}}{\binom{nk}{t}}$$

枚举有 $i - p$ 种颜色恰好选择了 $r$ 个球，剩下的 $p$ 种颜色一定都选择了至少 $r + 1$ 个球。

因为：

+ 要从 $i$ 个颜色里面选择 $p$ 个选至少 $r + 1$ 个球。
+ 在 $i - p$ 种颜色的 $n$ 个球里面选 $r$ 个。
+ 还要在剩下的 $p$ 种颜色里至少需要选择 $r + 1$ 个球，一共还剩下 $t - r(i - p)$ 的球可以在这里选择。

根据乘法原理，可以得到：

$$f_{r, i, t} = \sum_{p = 0}^{i - 1} \binom ip \binom nr^{i - p} f_{r + 1, p, t - r(i - p)}$$

初始状态显然是 $f_{n + 1, 0, 0} = 1$。

直接这样做是不行的，要优化。

开这样的三维数组达到 $n^2k^2 \le 6.4 \times 10^7$ 个数据量。观察到 $r$ 的转移只和 $r + 1$ 有关，所以直接滚掉第一维即可。

如果直接枚举全部状态时间复杂度几乎是满的 $\mathcal{O}(n^2k^3)$，很大可能会 TLE。

注意到在枚举 $t$ 时我们要从 $p$ 种颜色中选出 $t - r (i - p)$ 个球，并且每种颜色至少选出 $r + 1$ 个球。

所以有：

$$(r + 1)p \le t - r(i - p) \le np$$

也就是说我们只需要枚举 $t \in [(r + 1)p + r(i - p), np + r(i - p)]$ 即可。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 8080, kMaxK = 11;
const ll kMod = 998244353;

ll n, k, fac[kMaxN], inv[kMaxN], invnum[kMaxN], f[kMaxK][kMaxN], E[kMaxN], pw[kMaxN], ans;

ll Qpow(ll a, ll b) {
  ll ans = 1;
  for (; b; b >>= 1) {
    if (b & 1) {
      ans = ans * a % kMod;
    }
    a = a * a % kMod;
  }
  return ans;
}

ll C(ll n, ll m) {
  if (n < m) {
    return 0;
  }
  return fac[n] * inv[m] % kMod * inv[n - m] % kMod;
}

void Init() {
  fac[0] = 1;
  for (ll i = 1; i < kMaxN; ++ i) {
    fac[i] = fac[i - 1] * i % kMod;
  }
  inv[kMaxN - 1] = Qpow(fac[kMaxN - 1], kMod - 2);
  for (int i = kMaxN - 2; i >= 0; -- i) {
    inv[i] = inv[i + 1] * (i + 1) % kMod;
  }
  invnum[1] = 1;
  for (int i = 2; i < kMaxN; ++ i) {
    invnum[i] = invnum[kMod % i] * (kMod - kMod / i) % kMod;
  }
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> k, Init();
  f[0][0] = 1;
  for (int r = n; r; -- r) {
    pw[0] = 1;
    for (int i = 1; i <= k; ++ i) {
      pw[i] = pw[i - 1] * C(n, r) % kMod;
    }
    for (int i = k; i; -- i) {
      for (int p = 0; p < i; ++ p) {
        for (int t = r * (i - p) + (r + 1) * p; t <= r * (i - p) + n * p; ++ t) {
          f[i][t] = (f[i][t] + C(i, p) * pw[i - p] % kMod * f[p][t - r * (i - p)] % kMod) % kMod;
        }
      }
    }
    for (int t = 0; t < n * k; ++ t) {
      E[t] = (E[t] + f[k][t] * Qpow(C(n * k, t), kMod - 2) % kMod) % kMod;
    }
  }
  for (int t = 0; t < n * k; ++ t) {
    ans = (ans + (n - E[t] + kMod) * invnum[n * k - t] % kMod) % kMod;
  }
  cout << ans << '\n';
  return 0;
}
```
