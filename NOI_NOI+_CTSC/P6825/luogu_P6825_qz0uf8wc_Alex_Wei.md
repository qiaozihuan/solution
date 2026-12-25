### [P6825 「EZEC-4」求和](https://www.luogu.com.cn/problem/P6825)

提供一个简单的小常数 2log 做法。

因为幂次很大，不同底数很难合并，所以考虑枚举底数即最大公约数 $d$。注意到指数是 $d$ 的倍数，所以底数-指数对只有 $\mathcal{O}(n\log n)$ 个。

这启发我们对于 $d$，枚举所有可能的倍数 $kd$，并求出有多少组对应的 $(id, jd)$ 满足 $1\leq id, jd\leq n$，$id + jd = kd$ 且 $i\perp j$。根据辗转相除法，$i\perp j$ 当且仅当 $i\perp (i + j)$，即 $i\perp k$。因此 $d ^ {kd}$ 的数量等于
$$
\sum_{i = l} ^ r [i\perp k] = \sum_{i = l} ^ r \sum_{d\mid i, k} \mu(d) = \sum_{d\mid k} \mu(d) \sum_{i = l} ^ r [d\mid i],
$$
其中 $l, r$ 是 $i$ 的上下界。枚举约数计算，则单个 $d$ 的时间复杂度为 $1\sim \frac n d$ 的约数个数和，即 $\mathcal{O}(\frac n d\log \frac n d)$。

总时间 $\sum_{d = 1} ^ n \frac {n} d\log \frac n d$，即 $\mathcal{O}(n\log ^ 2 n)$，但常数很小，而且很好写。

```cpp
#include <bits/stdc++.h>
using namespace std;
int ksm(int a, int b, int p) {
  int s = 1;
  while(b) {
    if(b & 1) s = 1ll * s * a % p;
    a = 1ll * a * a % p, b >>= 1;
  }
  return s;
}
constexpr int N = 1.5e6 + 5;
int n, p, phi[N], mu[N];
int pre, f[N << 1];
void gen(int x) {
  if(x == pre) return;
  for(int i = 1; i <= x + x; i++) f[i] = 0;
  pre = x;
  for(int i = 2; i <= x; i++) f[i] = phi[i]; // k 较小的时候就是 phi(k).
  for(int i = 1; i <= x; i++) {
    for(int j = (x / i + 1) * i; j <= x + x; j += i) {
      f[j] += (x / i - (j - x - 1) / i) * mu[i];
    }
  }
}
void solve() {
  cin >> n >> p;
  int ans = 0;
  for(int i = 1; i <= n; i++) {
    int x = n / i, y = ksm(i, i, p), s = y;
    gen(x);
    for(int j = 2; j <= x + x; j++) {
      s = 1ll * s * y % p;
      ans = (ans + 1ll * f[j] * s) % p;
    }
  }
  cout << ans << "\n";
}
int main() {
  mu[1] = 1;
  for(int i = 1; i < N; i++) {
    phi[i] += i;
    for(int j = i + i; j < N; j += i) {
      phi[j] -= phi[i];
      mu[j] -= mu[i];
    }
  }
  int T;
  cin >> T;
  while(T--) solve();
  return 0;
}
```
