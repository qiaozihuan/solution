我发现关于 $\min- \max$ 容斥的做法，很多题解其实没有讲清楚啊。

一个排列 $p$ 唯一对应一种填数方案 $S$。题目中提到需要最大值的最小值，也就是考虑 $\min- \max$ 冗斥。一种划分方法的贡献是：

$$
\min(S) = \sum_{T\subseteq S} (-1)^{|T|+1} \max(T)
$$

其中 $T$ 代表 $S$ 的若干行或者列共同组成的集合，也就是从 $S$ 里挑几行几列来。


最后答案也就是：

$$
\sum_{S} \min(S) = \sum_{S}\sum_{T\subseteq S} (-1)^{|T|+1} \max(T)
$$

容易发现：一种 $T$ 的贡献仅取决于它的 $\max$。若只在贡献角度考虑 $T$，两种 $T$ 不同当且仅当行列划分不同或者 $\max$ 不同。而一种 $T$ 究竟出现在多少 $S$ 里，也就是究竟提供多少次贡献，也只取决于它的格子数量和 $\max$。

所以我们可以直接枚举 $T$ 的种类，也就是枚举行列划分和最大值来统计答案：

$$
\sum_{i = 0}^{n}\sum_{j = 0}^{m}(-1)^{i + j + 1}\sum_{k = 1}^{n \times m}{a_k {k - 1\choose{c - 1}}c!(nm-c)!}
$$

其中 $c = i\times m + j\times n - ij$，$a$ 要先排好序，组合数会出现超过定义域的情况，直接算 $0$ 就好。

不放将右边那一大坨丢出来写成 $f(c)$：

$$
\sum_{i = 0}^{n}\sum_{j = 0}^{m}(-1)^{i + j + 1}f(i\times m + j\times n - ij) \\

f(c) = \sum_{i = 1}^{n \times m}{a_i {i - 1\choose{c - 1}}c!(nm-c)!} \\

$$
化简：
$$
f(c) = c\times (nm - c)! \sum_{i = 1}^{n \times m}{\frac{a_i (i - 1)!}{(i - c)!}}
$$

可以发现求和那里可以直接做卷积。定义函数：

$$
g(x) = a_x(x - 1)! \\
h(x) = \frac{1}{(-x)!}
$$

这样就可以得到用来做卷积的式子：

$$
f(c) = c \times (nm - c)! \sum_{i=1}^{n\times m}g(i)h(c-i)
$$

套一个 `NTT` 板子就写完了。

代码：

``` cpp
// 好像是比较难的 min-max 冗斥
#include <iostream>
#include <algorithm>
#include <random>
#include <vector>
#define int long long

using std::cerr;
using std::cin;
using std::cout;

const char endl = '\n';
const int kMaxN = 1e6 + 100;
const int MOD = 998244353;
const int g = 3;
int invg = 0;

int rand(int l, int r) {
  static std::random_device seed;
  static std::mt19937_64 e(seed());
  std::uniform_int_distribution<int> rd(l, r);
  return rd(e);
}

template <class type>
void upmin(type& a, const type& b) {
  a = std::min(a, b);
}

template <class type>
void upmax(type& a, const type& b) {
  a = std::max(a, b);
}

int inc(int x, int y) {
  return (x + y >= MOD ? x + y - MOD : x + y);
}

int dec(int x, int y) {
  return (x - y < 0 ? x - y + MOD : x - y);
}

int mul(int x, int y) {
  return 1ll * x * y % MOD;
}

int pow(int x, int p) {
  int ans = 1;
  while (p) {
    if (p & 1) ans = mul(ans, x);
    x = mul(x, x);
    p >>= 1;
  }
  return ans;
}

using poly = std::vector<int>;

std::vector<int> rev;

void NTT(std::vector<int>& v, int g) {
  int n = v.size();
  for (int i = 0; i < n; i++) {
    if (i < rev[i]) {
      std::swap(v[i], v[rev[i]]);
    }
  }
  for (int len = 2, k = 1; len <= n; len <<= 1, k <<= 1) {
    int w = pow(g, (MOD - 1) / len);
    for (int i = 0; i < n; i += len) {
      int now = 1;
      for (int j = i; j < i + k; j++) {
        int tmp = mul(now, v[j + k]);
        v[j + k] = dec(v[j], tmp);
        v[j] = inc(v[j], tmp);
        now = mul(now, w);
      }
    }
  }
  if (g != 3) {
    int inv = pow(n, MOD - 2);
    for (int i = 0; i < n; i++) {
      v[i] = mul(v[i], inv);
    }
  }
}

// 要进行差卷积，所以至少要翻四倍

int t;
int n, m;
int a[kMaxN];
int fact[kMaxN];
int inv[kMaxN];
int invf[kMaxN];

int C(int n, int r) {
  return mul(fact[n], mul(invf[r], invf[n - r]));
}

int F(int c) {
  if (c == 0) return 0;
  int ans = 0;
  for (int i = c; i <= n * m; i++) {
    ans = inc(ans, mul(mul(a[i], C(i - 1, c - 1)), mul(fact[c], fact[n * m - c])));
  }
  return ans;
}

void solve() {
  cin >> n >> m;
  int need = n * m;
  int len = 1;
  while (len < need) len <<= 1;
  for (int i = 1; i <= n * m; i++) {
    cin >> a[i];
  }
  std::sort(a + 1, a + 1 + n * m);
  // 前 len 位用来留给负数
  poly v1(len << 2, 0), v2(len << 2, 0), f(len << 2, 0);

  int t = len << 2;
  rev.resize(t);
  for (int i = 0; i < t; i++) {
    rev[i] = rev[i >> 1] >> 1;
    if (i & 1) rev[i] |= t >> 1;
  }

  v1[len] = 0;
  for (int i = 1; i <= n * m; i++) {
    v1[i + len] = mul(a[i], fact[i - 1]);
    // 被自己气笑了
    // v1[i + len - 1] = mul(a[i], fact[i - 1]);
  }
  for (int i = 0; i <= len; i++) {
    v2[i] = invf[len - i];
  }
  NTT(v1, g), NTT(v2, g);
  for (int i = 0; i < t; i++) {
    f[i] = mul(v1[i], v2[i]);
  }
  NTT(f, invg);
  for (int i = 0; i <= n * m; i++) {
    f[i] = mul(f[i + (len << 1)], mul(i, fact[n * m - i]));
  }
  int ans = 0;
  for (int i = 0; i <= n; i++) {
    for (int j = 0; j <= m; j++) {
      if (i == 0 && j == 0) continue;
      int opt = ((i + j) & 1) ? 1 : (MOD - 1);
      int tmp = mul(opt, mul(C(n, i), C(m, j)));
      tmp = mul(tmp, f[i * m + j * n - i * j]);
      // tmp = mul(tmp, F(i * m + j * n - i * j));
      ans = inc(ans, tmp);
    }
  }
  cout << ans << endl;
}

signed main() {
  std::ios::sync_with_stdio(false);
  cin.tie(nullptr), cout.tie(nullptr), cerr.tie(nullptr);
  fact[0] = invf[0] = 1;
  invg = pow(g, MOD - 2);
  for (int i = 1; i < kMaxN; i++) {
    fact[i] = mul(fact[i - 1], i);
  }
  invf[kMaxN - 1] = pow(fact[kMaxN - 1], MOD - 2);
  for (int i = kMaxN - 2; i >= 0; i--) {
    invf[i] = mul(invf[i + 1], i + 1);
    inv[i + 1] = mul(fact[i], invf[i + 1]);
  }
  cin >> t;
  while (t--) solve();
  return 0;
}
```
