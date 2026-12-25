设 $c_i$ 为 $i$ 的儿子个数。

根据 DFS 序的性质，DFS 到每个点 $x$ 的时候都有 $c_x!$ 种遍历儿子子树的顺序，且 $x$ 的儿子的答案可以从 $x$ 的答案转移过来，只需要把 $x$ 在每个位置的答案先除掉 $c_x!$ 再乘上这个儿子排在想要位置的方案数。

考虑 $x$ 对其儿子做一次 dp，设 $dp_{i,j,k}$ 表示前 $i$ 个儿子选了 $j$ 个且子树大小之和为 $k$ 的方案数，转移时直接看第 $i$ 个儿子选不选即可。计算答案时如果这个儿子排在 $x$ 后 $a$ 个位置，那么就需要排在其之前的儿子子树大小之和为 $a-1$，所以需要先做一次退背包，这样就知道了其它儿子中选了 $j$ 个且子树大小之和为 $k$ 的方案数，对于每种方案都有 $j!(c_x-1-j)!$ 种方案排列其它儿子。先统计出这个儿子 $y$ 排在 $x$ 后 $a$ 个位置的方案数 $s_a$，然后对于每个 $b$，$ans_{y,b}$ 加上 $\large{\frac{ans_{x,b-a}}{c_x!}}s_a$。由于所有点的儿子个数之和为 $n$，所以总复杂度为 $O(n^3)$。

## 代码
其他实现细节见代码。
```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int kMaxN = 550, mod = 998244353;

int n, g[kMaxN][kMaxN], G[kMaxN][kMaxN], a[kMaxN], z[kMaxN];
ll c[kMaxN], dp[kMaxN], ans[kMaxN][kMaxN], Y[kMaxN];
vector<int> e[kMaxN];

ll P(ll a, int b, ll ans = 1) {
  for (int i = 1; i <= b; i <<= 1, a = a * a % mod) {
    (i & b) && (ans = ans * a % mod);
  }
  return ans;
}

void dfs(int x, int f) {
  dp[x] = a[x] = 1;
  int s = 0;
  for (int i : e[x]) {
    if (i != f) {
      dfs(i, x), dp[x] = dp[x] * dp[i] % mod, a[x] += a[i];
    }
  }
  dp[x] = dp[x] * c[int(e[x].size()) - (f > 0)] % mod;
}

void DFS(int x, int f) {
  g[0][0] = 1;
  int t = 0, sum = 0;
  for (int i : e[x]) {
    if (i != f) {
      for (int j = t + 1; j; j--) {
        for (int k = sum + a[i]; k >= a[i]; k--) {
          g[j][k] = (g[j][k] + g[j - 1][k - a[i]]) % mod;
        }
      }
      t++, sum += a[i];
    }
  }
  for (int i : e[x]) {
    if (i != f) {
      for (int j = 0; j <= t; j++) {
        for (int k = 0; k <= sum; k++) {
          G[j][k] = g[j][k], z[k] = 0;
        }
      }
      for (int j = 1; j <= t; j++) {
        for (int k = a[i]; k <= sum; k++) {
          G[j][k] = (G[j][k] + mod - G[j - 1][k - a[i]]) % mod;
        }
      }
      for (int j = 0; j < t; j++) {
        for (int k = 0; k <= sum - a[i]; k++) {
          z[k] = (z[k] + c[j] * c[t - 1 - j] % mod * G[j][k]) % mod;
        }
      }
      for (int k = 0; k <= sum - a[i]; k++) {
        for (int j = 1 + k + 1; j <= n; j++) {
          ans[i][j] = (ans[i][j] + ans[x][j - 1 - k] * Y[int(e[x].size()) - (f > 0)] % mod * z[k]) % mod;
        }
      }
    }
  }
  for (int j = 0; j <= t; j++) {
    for (int k = 0; k <= sum; k++) {
      g[j][k] = 0;
    }
  }
  for (int i : e[x]) {
    if (i != f) {
      DFS(i, x);
    }
  }
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n;
  for (int i = 1, x, y; i < n; i++) {
    cin >> x >> y, e[x].push_back(y), e[y].push_back(x);
  }
  c[0] = 1, Y[0] = 1;
  for (int i = 1; i <= n; i++) {
    c[i] = c[i - 1] * i % mod, Y[i] = P(c[i], mod - 2);
  }
  dfs(1, 0), ans[1][1] = dp[1], DFS(1, 0);
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= n; j++) {
      cout << ans[i][j] << ' ';
    }
    cout << '\n';
  }
  return 0;
}
```
