先离散化，然后用树状数组优化 dp 求出长度为 $[1,n]$ 的非降子序列的个数 $c_i$，那么如果只考虑删完后非降的条件的话答案就是 $\sum_{i=1}^nc_i(n-i)!$，因为其他的数可以以任意顺序删除。

但实际上可能删到一半就已经非降了，所以我们可以倒着计算剩余序列长度为 $i$ 的方案数 $ans_i$，$ans_i$ 一开始要先设成 $c_i(n-i)!$，之后 $ans_i$ 就得减去 $\sum_{j=i+1}^nans_jC_j^i(j-i)!$，因为每个长度大于 $i$ 的方案都可以先选出 $i$ 个元素再以任意顺序删除其余元素来构成一个剩余序列长度为 $i$ 的不合法方案，这样就做完了。

实现细节可以见代码。

## 代码
```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int kMaxN = 2010, mod = int(1e9) + 7;

int n, a[kMaxN], tr[kMaxN][kMaxN], z;
map<int, int> h;
ll c[kMaxN], J[kMaxN], ans, C[kMaxN][kMaxN], sum[kMaxN];

int Q(int o, int x, int ans = 0) {
  for (; x; ans += tr[o][x], ans >= mod && (ans -= mod), x ^= (x & (-x))) {
  }
  return ans;
}

void A(int o, int x, int y) {
  for (; x <= z; tr[o][x] += y, tr[o][x] >= mod && (tr[o][x] -= mod), x += (x & (-x))) {
  }
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n, c[0] = J[0] = C[0][0] = 1;
  for (int i = 1; i <= n; i++) {
    cin >> a[i], h[a[i]] = 0;
  }
  for (auto i : h) {
    h[i.first] = ++z;
  }
  for (int i = 1; i <= n; i++) {
    a[i] = h[a[i]], c[i] = c[i - 1] * 2, c[i] >= mod && (c[i] -= mod), J[i] = J[i - 1] * i % mod, C[i][0] = 1;
    for (int j = i; j >= 2; j--) {
      A(j, a[i], Q(j - 1, a[i]));
    }
    A(1, a[i], 1);
    for (int j = 1; j <= i; j++) {
      C[i][j] = C[i - 1][j] + C[i - 1][j - 1], C[i][j] >= mod && (C[i][j] -= mod);
    }
  }
  for (int i = 1; i <= n; i++) {
    sum[i] = J[n - i] * Q(i, z) % mod;
  }
  for (int i = n; i >= 1; i--) {
    ans += sum[i], ans >= mod && (ans -= mod);
    for (int k = 1; k < i; k++) {
      sum[k] = (sum[k] + mod - sum[i] * C[i][k] % mod * J[i - k] % mod) % mod;
    }
  }
  cout << ans;
  return 0;
}
```
