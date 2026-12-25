考虑经典的将贡献拆成 $\sum_{i=1}^{nk} p_i$，其中 $p_i$ 表示第 $i$ 轮猜中的概率。

概率与最小摸出次数相关，容易定义 $f(i,t)$ 表示 $i-1$ 轮最小摸出次数为 $t$ 的概率，答案就是 $\sum_{i=1}^{nk} \sum_{t=0}^n f(i,t)\dfrac{n-t}{nk-i+1}$。答案可以 $O(n^2k)$ 统计，考虑如何快速计算所有 $f(i,t)$。

定义生成函数 $G_t(x)=\sum_{i=t}^n \binom{n}{i}x^i$，则 $f(i,t)$ 等价于：
$$
\dfrac{[x^{i-1}]G_t^k(x)-[x^{i-1}] G_{t+1}^k(x)}{\dbinom{nk}{i-1}}
$$
考虑计算分子，多项式之间关联很紧密，考虑从 $G_t(x),G_t(x)^2,\ldots,G_t(x)^k$ 推导到 $G_{t-1}(x),G_{t-1}(x)^2,\ldots,G_{t-1}(x)^k$。

$$
G_{t-1}(x)^i=(G_t(x)+\dbinom{n}{t-1}x^{t-1})^i \\
=\sum_{j=0}^i \dbinom{i}{j}\dbinom{n}{t-1}^{i-j}G_t(x)^jx^{(t-1)(i-j)}
$$
计算一个的复杂度是 $O(nk^2)$ 的。计算 $k$ 个复杂度是 $O(nk^3)$ 的。进行 $n$ 轮，总复杂度 $O(n^2k^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr ll mod = 998244353;
constexpr int N = 800, K = 10;
int n, k;
ll tot = 0, d[N * K + 5], inv[N * K + 5], vv[N * K + 5];
ll G[2][K + 5][N * K + 5], f[N * K + 5][N + 5];
ll qpow(ll x, ll y) {
  ll ans = 1;
  while(y) {
    if(y & 1) ans = ans * x % mod;
    x = x * x % mod; y >>= 1;
  }
  return ans;
}
ll C(ll n, ll m) {if(n < m) return 0; return d[n] * inv[m] % mod * inv[n - m] % mod; }
int main() {
  cin >> n >> k;
  d[0] = inv[0] = 1;
  for(int i = 1; i <= n * k; ++i) 
    d[i] = d[i - 1] * i % mod, inv[i] = qpow(d[i], mod - 2);
  for(int i = 0; i <= n * k; ++i) vv[i] = qpow(C(n * k, i), mod - 2);
  bool op = 0;
  G[0][0][0] = 1;
  for(int t = n + 1; t >= 1; --t) {
    memset(G[op ^ 1], 0, sizeof(G[op ^ 1]));
    for(int i = 0; i <= k; ++i) {
      for(int j = 0; j <= i; ++j) {
        ll pp = qpow(C(n, t - 1), i - j);
        for(int z = 0; z <= n * k; ++z)
          if(z + (t - 1) * (i - j) <= n * k && G[op][j][z] != 0)
        (G[op ^ 1][i][z + (t - 1) * (i - j)] += G[op][j][z] * C(i, j) % mod * pp % mod) %= mod;
      }
    }
    for(int i = 1; i <= n * k; ++i) 
      f[i][t - 1] = (G[op ^ 1][k][i - 1] + mod - G[op][k][i - 1]) % mod * vv[i - 1] % mod;
    op ^= 1;
  }
  for(int i = 1; i <= n * k; ++i) {
    ll dd = n * k - i + 1; dd = qpow(dd, mod - 2);
    for(int j = 0; j <= n; ++j) {
      tot += f[i][j] * (n - j) % mod * dd % mod;
      tot %= mod;
    }
  }
  cout << tot;
  return 0;
}
```

可能稍稍需要卡常。
