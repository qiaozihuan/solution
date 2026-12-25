模板题。建议评绿。

注意到前缀 $\gcd$ 最多有 $\log$ 种，后缀也同理。那么前缀和后缀的 $\gcd$ 拼一起最多有 $\log^2$ 个，暴力枚举即可。

现在只需要解决问题：$\sum \limits _{x=0}^V g^k⊕x$，其中 $g$ 和 $k$ 均为定值。当满足子任务 $6$ 的 $K\leq 2$ 的限制时，$g^k$ 比较小，可以数位 dp 暴力计算。

当 $g^k$ 比较大时，考虑把 $g^k$ 拆成若干个二进制位，分别计算 $\sum \limits _{x=0}^V g^k(i)⊕x$ 即可（注意此时只有 $x$ 的第 $i$ 位有贡献）。

但是 $i$ 可能非常大，注意到 $i>30$ 时，因为 $x$ 的第 $i>30$ 位一定为 $0$ 了，所以单独计算此部分的贡献即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

//#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (long long i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (long long i = (a); i >= (b); i--)


const int N = 5e5 + 5, mod = 998244353;

long long n, K, V, a[N], lst, sum[N], res, b[N], tot;
struct edge {
  long long l, r, x;
}A[N], B[N];
long long cnt1, cnt2;

long long qpow(long long a, long long k, long long p) {
  long long res = 1;
  while (k) {
    if (k & 1) res = res * a % p;
    a = a * a % p;
    k >>= 1;
  }
  return res;
}

struct node {
  long long a, b;
}f[40][2];

node dfs(long long u, long long lim, long long flg, long long ff, long long xx) {
//  cout << u << ' ' << lim << endl;
  if (f[u][lim].a != -1) return f[u][lim];
  if (u == 0) return {0, 1};
  node res = {0, 0}; 
  if (lim == 1) {
    _for(i, 0, b[u]) {
      node tmp = dfs(u - 1, lim & (i == b[u]), flg | (i != 0), ff, xx);
      if (i == 0 && flg == 0) {
        long long t = (ff >> (u - 1) & 1), t2 = 0;
        if (t == 1) t2 = (1 << (u - 1));
        res.a = (res.a + tmp.a + ((u == xx) ? (tmp.b * (t2) % mod) : 0)) % mod;
        res.b = (res.b + tmp.b) % mod;
      }
      else {
        long long t = (ff >> (u - 1) & 1), t2 = 0, t3 = (1 << (u - 1));
        if (t == 1) t2 = (1 << (u - 1));
        if (i == 0) t3 = 0;
        res.a = (res.a + tmp.a + ((u == xx) ? (tmp.b * ((t2 ^ t3)) % mod) : 0)) % mod;
        res.b = (res.b + tmp.b) % mod;
      }
    }
  }
  else {
    _for(i, 0, 1) {
      node tmp = dfs(u - 1, 0, flg | (i != 0), ff, xx);
      if (i == 0 && flg == 0) {
        long long t = (ff >> (u - 1) & 1), t2 = 0;
        if (t == 1) t2 = (1 << (u - 1));
        res.a = (res.a + tmp.a + ((u == xx) ? (tmp.b * (t2) % mod) : 0)) % mod;
        res.b = (res.b + tmp.b) % mod;
      }
      else {
        long long t = (ff >> (u - 1) & 1), t2 = 0, t3 = (1 << (u - 1));
        if (t == 1) t2 = (1 << (u - 1));
        if (i == 0) t3 = 0;
        res.a = (res.a + tmp.a + ((u == xx) ? (tmp.b * ((t2 ^ t3)) % mod) : 0)) % mod;
        res.b = (res.b + tmp.b) % mod;
      }
    }
  }
  return f[u][lim] = res;
}

long long pw2[35];

int  calculate_sum(int _n, int _K, int _V, vector<int> F) {
  n = _n; K = _K; V = _V;
  a[0] = a[n + 1] = 0;
  _for(i, 0, n - 1) a[i + 1] = F[i];
  sum[0] = 0;
  _for(i, 1, n) sum[i] = sum[i - 1] + a[i];
  cnt1 = cnt2 = tot = 0;
  long long g = a[1]; long long lst = 1;
  _for(i, 2, n) {
    long long tg = g;
    g = __gcd(g, a[i]);
    if (tg != g) {
      A[++cnt1] = {lst, i - 1, tg};
      lst = i;
    }
  } 
  A[++cnt1] = {lst, n, g};
  g = a[n]; lst = n;
  _pfor(i, n - 1, 1) {
    long long tg = g;
    g = __gcd(g, a[i]);
    if (tg != g) {
      B[++cnt2] = {i + 1, lst, tg};
      lst = i;
    }
  }
  B[++cnt2] = {1, lst, g};
  _for(i, 0, 30) {
    b[++tot] = (V >> i & 1ll);
  }
  pw2[0] = 1;
  _for(i, 1, 33) pw2[i] = pw2[i - 1] * 2; 
  res = 0;
  _for(i, 1, cnt1) _for(j, 1, cnt2) {
    long long tmp = 0;
    _for(k, A[i].l, A[i].r) {
      long long tl = max(k + 1, B[j].l), tr = B[j].r;
      if (tl <= tr) tmp += (sum[tr] - sum[tl - 1] + (tr - tl + 1) * a[k] % mod + mod) % mod;
      tmp %= mod;
    }
    long long tt = qpow(__gcd(A[i].x, B[j].x), K, mod);
    _for(W, 0, 30) {
      long long t = qpow(__gcd(A[i].x, B[j].x), K, pw2[W + 1]); 
      memset(f, -1, sizeof f); 
      node ans = dfs(tot, 1, 0, t, W + 1);
      res = (res + (ans.a) * tmp % mod  % mod) % mod;
    }
    res = (res + (tt - qpow(__gcd(A[i].x, B[j].x), K, pw2[31]) % mod + mod) * (V + 1) % mod * tmp % mod) % mod;
  } 
  return (int)res;
}
```
