考虑使用 $p = 2^{62}+2^{21}+1$（约等于 $4 \times 10^{18}$，原根为 $5$）作为 NTT 模数。

直接取模会很慢，但可以用位运算优化。

$x \bmod p = x - \lfloor x/p\rfloor \times p$

用 $x >> 62$ 作为 $\lfloor x/p\rfloor$ 的近似值，只需要迭代两次就可以得到结果（具体实现看代码）。

将一个多项式拆成两个值域就够了。

$\sqrt{10^9} \times 10^9 \times 10^5 \lt 4 \times 10^{18}$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = decltype(0LL);
using ull = decltype(0ULL);
using lll = __int128_t;
const ll mod = (1LL << 62) + (1LL << 21) + 1; // a prime, ~4e18
const ll g = 5;                               // primitive root

ll remainder(lll x) {
  // x / mod ~ x >> 62
  // x -= (x >> 62) * mod
  // x = (x & ((1<<62)-1)) - (x >> 62) - (x >> 62 << 21)
  x = (x >> 62) + (x >> 62 << 21) - (x & (1LL << 62) - 1) + mod;
  x = (x >> 62) + (x >> 62 << 21) - (x & (1LL << 62) - 1);
  if (x < 0) [[likely]] {
    x += mod;
  }
  return x;
}

ll mod_mul(ll a, ll b) { return remainder((lll)a * b); }

ll mod_add(ll a, ll b) {
  ull au = a;
  au += b;
  if (au >= mod)
    au -= mod;
  return au;
}

ll mod_sub(ll a, ll b) {
  a -= b;
  if (a < 0)
    a += mod;
  return a;
}

ll powl(ll x, ll n) {
  ll res = 1;
  while (n) {
    if (n & 1)
      res = mod_mul(res, x);
    x = mod_mul(x, x);
    n >>= 1;
  }
  return res;
}

void ntt(span<ll> a, span<int> rev) {
  auto n = a.size();
  assert(countr_zero(n) <= 21);
  for (int i = 0; i < n; i++) {
    if (i < rev[i]) {
      swap(a[i], a[rev[i]]);
    }
  }
  for (int h = 2; h <= n; h <<= 1) {
    ll wn = powl(g, (mod - 1) / h);
    for (int j = 0; j < n; j += h) {
      ll w = 1;
      for (int k = j; k < j + h / 2; k++) {
        ll u = a[k], v = mod_mul(a[k + h / 2], w);
        a[k] = mod_add(u, v);
        a[k + h / 2] = mod_sub(u, v);
        w = mod_mul(w, wn);
      }
    }
  }
}

void intt(span<ll> a, span<int> rev) {
  ntt(a, rev);
  auto n = a.size();
  reverse(a.begin() + 1, a.end());
  auto inv_n = powl(n, mod - 2);
  for (int i = 0; i < n; i++) {
    a[i] = mod_mul(a[i], inv_n);
  }
}

auto bit_rev(size_t n) {
  int len = countr_zero(n);
  vector<int> rev(n);
  for (int i = 0; i < n; i++) {
    rev[i] = rev[i >> 1] >> 1 | (i & 1) << (len - 1);
  }
  return rev;
}

vector<ll> ntt_mul(vector<ll> a, vector<ll> b) {
  auto n = bit_ceil(max(a.size(), b.size())) * 2;
  a.resize(n), b.resize(n);
  auto rev = bit_rev(n);
  ntt(a, rev);
  ntt(b, rev);
  for (int i = 0; i < n; i++) {
    a[i] = mod_mul(a[i], b[i]);
  }
  intt(a, rev);
  return a;
}

int main() {
  ios::sync_with_stdio(false), cin.tie(nullptr);
  int n, m, p;
  cin >> n >> m >> p;
  n++, m++;
  const ll k = 30'000;
  vector<ll> ah(n), al(n), b(m);
  for (int i = 0; i < n; i++) {
    cin >> al[i];
    ah[i] = al[i] / k;
    al[i] %= k;
  }
  for (int i = 0; i < m; i++) {
    cin >> b[i];
  }
  ah = ntt_mul(ah, b);
  al = ntt_mul(al, b);
  for (int i = 0; i < n + m - 1; i++) {
    cout << (ah[i] % p * k + al[i]) % p << " ";
  }
  cout << '\n';
}
```
