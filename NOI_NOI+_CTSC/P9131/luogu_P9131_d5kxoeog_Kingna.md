把 $E$ 看成 $0$，把 $H$ 看成 $1$。记 $val_x=\sum \limits _{i=1}^{cnt_x} (cnt_x)^{\underline i}$。

先考虑 $M=1$ 的情况，方案数为 $val_0\times val_1$。

再考虑 $M$ 更大的情况，因为 $M\leq 20$，则将所有测试者对第 $i$ 个问题难度评价压成一个状态 $s_i$。假设我们选择的题目依次为 $a_1,a_2,\dots,a_n$，则要求对于任意 $1\leq i\leq n-1$ 满足 $s_{a_i}⊆s_{a_{i+1}}$。

我们按照值域进行 dp，设 $f_i$ 表示当前最后一个问题的状态为 $i$。那么我们枚举上一个问题，则有方案数 $1+\sum \limits _{j⊆i} f_j$。还要乘上当前最后一个问题选择的方案数为 $val_i$。故有 $f_i=val_i\times (1+\sum \limits _{j⊆i} f_j)$。

直接转移复杂度为 $O(3^m)$。考虑分治优化。设当前分治区间为 $[l,r]$，则先递归 $[l,mid]$，再处理 $[l,mid]$ 对 $[mid+1,r]$ 产生的贡献，最后递归 $[mid+1,r]$。具体的，对 $[l,mid]$ 的 $f$ 处理出 FWT 即可。复杂度 $T(n)=2T(\dfrac{n}{2})+n\log n$。则复杂度为 $O(2^mm^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--) 

const int N = 21, M = 1e5 + 5, mod = 1e9 + 7;

int n, m, sta[M], cnt[1 << N], f[1 << N], val[1 << N], fac[M], invfac[M], g[N];
char a[N][M];

int qpow(int a, int k, int p) {
  int res = 1;
  while (k) {
    if (k & 1) res = res * a % p;
    a = a * a % p;
    k >>= 1;
  }
  return res;
}

void init() {
  fac[0] = invfac[0] = 1;
  _for(i, 1, M - 5) {
    fac[i] = fac[i - 1] * i % mod;
    invfac[i] = invfac[i - 1] * qpow(i, mod - 2, mod) % mod;
  }
}

void OR(auto &f, int len, int x) {
  for (int o = 2, k = 1; o <= len; o <<= 1, k <<= 1) {
    for (int i = 0; i < len; i += o) {
      _for(j, 0, k - 1) {
        f[i + j + k] = (f[i + j + k] + x * f[i + j] + mod) % mod;
      }
    }
  }
}

void solve(int l, int r) {
  if (l == r) {
    f[l] = (f[l] + val[l]) % mod;
    return;
  }
  int mid = (l + r) >> 1;
  solve(l, mid); 
  _for(i, 0, mid - l) g[i] = f[i + l];
  OR(g, mid - l + 1, 1);
  _for(i, mid + 1, r) f[i] = (f[i] + g[i - mid - 1] * val[i] % mod) % mod;
  solve(mid + 1, r);
}

signed main() {
  cin >> n >> m; init();
  _for(i, 1, m) _for(j, 1, n) cin >> a[i][j];
  _for(j, 1, n) {
    _for(i, 1, m) sta[j] |= (1ll << (i - 1)) * (a[i][j] == 'H');
    cnt[sta[j]]++;
  }
  _for(i, 0, (1 << m) - 1) {
    if (cnt[i] == 0) continue;
    _for(j, 1, cnt[i]) val[i] = (val[i] + fac[cnt[i]] * invfac[cnt[i] - j] % mod) % mod;
  }
  solve(0, (1 << m) - 1);
  int res = 0;
  _for(i, 0, (1 << m) - 1) {
    res = (res + f[i]) % mod;
  }
  cout << res << endl;
}
```
