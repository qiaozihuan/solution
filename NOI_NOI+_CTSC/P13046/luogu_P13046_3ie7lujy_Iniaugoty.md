看不出来这跟 CRT 有什么关系。

非常显然地，我们可以做一个 DP，设 $f _ i / g _ i$ 表示将前 $i$ 位数码分段，最后一段是（否）是 $D$ 的倍数，满足条件的方案数。

暴力转移显然，若 $(l, r]$ 段组成的数字是 $D$ 的倍数，则从 $f _ l + g _ l$ 转移到 $f _ r$，否则从 $f _ l$ 转移到 $g _ r$，时间复杂度为 $O(n ^ 2)$。

考虑如何转化这个条件。设 $s _ i$ 表示前 $i$ 位数码组成的数字，那么 $(l, r]$ 段组成的数字就是 $s _ r - 10 ^ {r - l} s _ l$。

我们要求 $10 ^ {r - l} s _ l \equiv s _ r \pmod D$。不妨假定 $D \perp 10$，则 $10$ 存在逆元，于是 $10 ^ {-l} s _ l \equiv 10 ^ {-r} s _ r$。左边只与 $l$ 相关，右边只与 $r$ 相关，而观察到 $D$ 并不大，因此用一个桶随便维护即可做到 $O(n)$。

但是有可能 $\gcd(D, 10) > 1$ 导致不存在逆元，那咋办。

不妨把 $D$ 中含 $2$ 和 $5$ 的因子去掉，即设 $D = 2 ^ {k _ 2} \cdot 5 ^ {k _ 5} \cdot D _ 0$，其中 $2 \nmid D _ 0$ 且 $5 \nmid D _ 0$。设 $k = \max(k _ 2, k _ 5)$。

要求 $10 ^ {r - l} s _ l \equiv s _ r \pmod D$，即要求其 $\bmod {2 ^ {k _ 2} \cdot 5 ^ {k _ 5}}$ 和 $\bmod {D _ 0}$ 下也同余。

- 对于 $r - l > k$，有 $10 ^ {r - l} \equiv 0 \pmod {2 ^ {k _ 2} \cdot 5 ^ {k _ 5}}$，则只有在 $s _ r \equiv 0$ 时才可能成立。剩下的 $\equiv 0 \pmod {D _ 0}$ 限制，按照上面的做法维护一个桶即可。

- 对于 $r - l \le k$，注意到 $k$ 不超过 $\log$ 级别，每个 $l$ 只需要暴力枚举后面 $k$ 个 $r$ 进行转移。

$10 ^ {r - l}s _ l \not \equiv s _ r$ 的限制显然以类似方法可以同时维护。

时间复杂度 $O(n \log n)$，常数较小。

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for(int i = (a); i <= (b); ++i)
#define dF(i, a, b) for(int i = (a); i >= (b); --i)

using namespace std;
typedef long long LL;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef pair<int, LL> pii;
const int N = 1e5 + 5, K = 1e6 + 5;
const int P = 1e9 + 7;

int Add(int x, int y) { return x + y >= P ? x + y - P : x + y; }
void Cal(int &x, int y) { x = Add(x, y); }
int qPow(int x, int y, int P) {
  int res = 1;
  for (; y; x = 1ll * x * x % P, y >>= 1)
    if (y & 1) res = 1ll * res * x % P;
  return res;
}
void Exgcd(int a, int &x, int b, int &y) {
  if (!b) return x = 1, y = 0, void();
  Exgcd(b, y, a % b, x), y -= a / b * x;
}

int n, m, s[N], f[N], g[N], pq[N], qp[N], h[K], r[K]; char a[N];

void mian() {
  cin >> (a + 1) >> m, n = strlen(a + 1);
  F(i, 1, n) s[i] = (s[i - 1] * 10ll + a[i] - '0') % m;
  int m2 = 1, m5 = 1, k2 = 0, k5 = 0, m0 = m;
  while (m0 % 2 == 0) m2 <<= 1, m0 >>= 1, ++k2;
  while (m0 % 5 == 0) m5 *= 5, m0 /= 5, ++k5;
  int k = max(k2, k5), sum = 0, x, y;
  Exgcd(10, x, m0, y), x = (x % m0 + m0) % m0;
  qp[0] = pq[0] = f[0] = 1, g[0] = 0;
  F(i, 1, n) pq[i] = 1ll * pq[i - 1] * x % m;
  F(i, 1, n) qp[i] = qp[i - 1] * 10ll % m;
  F(i, 1, n) f[i] = g[i] = 0;
  F(i, 0, n - 1) {
    F(j, i + 1, min(i + k, n))
      if (1ll * s[i] * qp[j - i] % m == s[j])
        Cal(f[j], Add(f[i], g[i]));
      else Cal(g[j], f[i]);
    Cal(sum, f[i]), Cal(r[1ll * s[i] * pq[i] % m0], f[i]);
    Cal(h[1ll * s[i] * pq[i] % m0], Add(f[i], g[i]));
    int u = i + k + 1;
    if (u <= n)
      if (s[u] % m2 == 0 && s[u] % m5 == 0)
        Cal(f[u], h[1ll * s[u] * pq[u] % m0]),
        Cal(g[u], Add(sum, P - r[1ll * s[u] * pq[u] % m0]));
      else Cal(g[u], sum);
  }
  F(i, 0, m0 - 1) h[i] = r[i] = 0;
  cout << Add(f[n], g[n]);
}

int main() {
  // freopen("zyq.in", "r", stdin);
  // freopen("zyq.out", "w", stdout);
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int _; cin >> _;
  F(i, 1, _)
    cout << "Case #" << i << ": ",
    mian(), cout << "\n";
  return 0;
}
```
