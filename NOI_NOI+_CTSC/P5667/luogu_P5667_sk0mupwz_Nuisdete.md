直接将要求的东西带到拉格朗日插值公式里面可得：

$$f(m + k) = \sum_{i = 0}^n f(i) \prod_{j \neq i} \frac{m + k - j}{i - j}$$

考虑把连乘化简一下，分母就是：

$$\frac{1}{g(i)} = (-1)^{n - i}\frac{1}{i!~ (n - i)!}$$

分子是：

$$\frac{p(k)}{m + k - i} = \frac{\prod_{j = 0}^n m + k - j}{m + k - i}$$

$g(i)$ 可以直接线性预处理，$p(k)$ 可以线性预处理出 $p(0)$ 后再线性递推出 $p(k)$。

设 $F(i) = f(i)g(i)$，因此现在只需要算这个东西：

$$p(k)\sum_{i = 0}^n F(i)\frac{1}{m + k - i}$$

这个东西和卷积的形式很像，但是直接卷肯定是不对的，需要再转化一下（$p(k)$ 最后乘到系数上就行了，后文都省略）：

$$\sum_{i = 0}^k F(i)\frac{1}{m + k - i} + \sum_{i = k}^n F(i) \frac{1}{m + k - i} - \frac{F(k)}{m}$$

第一项设 $G(i) = \frac{1}{m + i}$ 后直接卷就行了。

第二项考虑将式子翻转一下，设 $F'(i) = F(n - i)$，$G'(i) = \frac{1}{-m + i}$，然后就可以卷再乘个 $-1$ 就行了，具体可以自己简单推推。

代码里数组名瞎起的，和上面不对应：

```cpp
# include <cstdio>
# include <algorithm>

# define int long long

constexpr int MAXN = 3.8e5 + 5, MOD = 998244353;

int n, m;

int fpow(int x, int k) {
  int res = 1;
  for (; k; k >>= 1) {
    if (k & 1) res = res * x % MOD;
    x = x * x % MOD;
  }
  return res;
}

int rev[MAXN << 1], len, bit;

void init(int n) {
  len = 1, bit = 0;
  for (; len < n; len <<= 1, ++bit);
  for (int i = 1; i < len; ++i) rev[i] = rev[i >> 1] >> 1 | (i & 1) << bit - 1;
}

void NTT(int* a, int len, bool sgn) {
  for (int i = 0; i < len; ++i) if (i < rev[i]) std::swap(a[i], a[ rev[i] ]);
  int inv3 = fpow(3, MOD - 2);
  for (int n = 1; n < len; n <<= 1) {
    int g = fpow(sgn ? 3 : inv3, (MOD - 1) / (n << 1));
    for (int i = 0; i < len; i += n << 1) {
      int val = 1;
      for (int k = 0; k < n; ++k, val = val * g % MOD) {
        int x = a[i + k], y = val * a[i + k + n] % MOD;
        a[i + k] = x + y, a[i + k + n] = x - y;
        a[i + k] -= a[i + k] >= MOD ? MOD : 0, a[i + k + n] += a[i + k + n] < 0 ? MOD : 0;
      }
    }
  }
  int inv = fpow(len, MOD - 2);
  if (!sgn) for (int i = 0; i < len; ++i) a[i] = a[i] * inv % MOD;
}

void mul(int* a, int* b, int n, int m) {
  init(n + m - 1);
  NTT(a, len, 1), NTT(b, len, 1);
  for (int i = 0; i < len; ++i) a[i] = a[i] * b[i] % MOD;
  NTT(a, len, false); for (int i = n + m - 1; i < len; ++i) a[i] = 0;
}

int fac[MAXN << 1], ifac[MAXN << 1];

int p[MAXN << 1], q[MAXN << 1], f[MAXN << 1], g[MAXN << 1], qq[MAXN << 1], tmp[MAXN << 1];

signed main() {

  scanf("%lld %lld", &n, &m);
  for (int i = 0; i <= n; ++i) scanf("%lld", &f[i]);

  fac[0] = 1;
  for (int i = 1; i <= n; ++i) fac[i] = fac[i - 1] * i % MOD;
  ifac[n] = fpow(fac[n], MOD - 2);
  for (int i = n - 1; i >= 0; --i) ifac[i] = ifac[i + 1] * (i + 1) % MOD;

  for (int i = 0; i <= n; ++i) 
    f[i] = ((n - i & 1 ? -1 : 1) * f[i] * ifac[i] % MOD * ifac[n - i] % MOD + MOD) % MOD;
  
  for (int i = 0; i <= n; ++i) g[i] = f[n - i];
  for (int i = 0; i <= n; ++i) qq[i] = fpow(MOD + i - m, MOD - 2);

  p[0] = 1;
  for (int i = m - n; i <= m; ++i) p[0] = p[0] * i % MOD;
  for (int i = 1; i <= n; ++i) 
    p[i] = p[i - 1] * fpow(m + i - n - 1, MOD - 2) % MOD * (m + i) % MOD;

  for (int i = 0; i <= n; ++i) q[i] = fpow(m + i, MOD - 2);

  for (int i = 0; i <= n; ++i) tmp[i] = f[i] * fpow(m, MOD - 2) % MOD;
  mul(f, q, n + 1, n + 1), mul(g, qq, n + 1, n + 1);
  for (int i = 0; i <= n; ++i) printf("%lld%c", (f[i] - g[n - i] - tmp[i] + MOD + MOD) % MOD * p[i] % MOD, " \n" [i == n]);

  return 0;
}
```
