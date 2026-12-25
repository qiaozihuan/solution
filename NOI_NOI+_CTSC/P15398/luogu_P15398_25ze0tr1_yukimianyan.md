> ：<https://www.luogu.com.cn/problem/P15398> vuqa，这是怎么想到差分的[表情]
>
> ：题目名

参考资料：[数论柿子题的发现](https://masterhuang.blog.uoj.ac/blog/9279)

设 $h(x)$ 为一个数论函数满足 $\sum_{d|n}h(d)=n^2$，那么答案为：

$$
f(n, m)=\sum_{\{a_i\}}\sum_{d|a_1, d|a_2, \cdots, d|a_n}h(d)=\sum_{d=1}^mh(d)\left\lfloor{m/d}\right\rfloor^n
$$

设 $g(x)=x^n-(x-1)^n$，则

$$
\begin{aligned}
f(n, m)&=\sum_{d=1}h(d)\sum_{i=1}^{\left\lfloor{m/d}\right\rfloor}g(i)\\
&=\sum_{d=1}h(d)\sum_{id\leq m}g(i)\\
&=\sum_{id\leq m}h(d)g(i)\\
&=\sum_{t=1}^m\sum_{d|t}h(d)g(t/d)
\end{aligned}
$$

也就是说 $f(n, m)$ 为 $h*g$ 这个函数的前 $m$ 项和。只需要求出 $h*g$ 的前 $m$ 项点值就能解决原问题了。

可以发现，$h=\text{Id}_2/\text{I}=\text{Id}_2*\mu$ 为积性函数，可以线性筛；$g$ 可以先线性筛出 $\text{Id}_n$ 再做差分，将它们直接做狄利克雷卷积，复杂度为 $O(m\log m)$。还有其它很多做法能到这个复杂度，所以分数没有给太多。

正解是尝试优化这个狄利克雷卷积，虽然结果不是积性函数，但是因为其中一方是积性函数，我们可以尝试模仿狄利克雷前缀和。

设 $p_1, p_2, \cdots, p_{cnt}$ 是不超过 $m$ 的所有素数，将 $h$ 分解为 $\prod_{i=1}^{cnt}H_i$，其中乘法是狄利克雷卷积，$H_i(p_i^\alpha)=h(p_i^\alpha)$，其它位置全为 $0$。那么 $h*g=g*h=g*\prod_{i=1}^{cnt}H_i$。算一个 $g*H_i$ 可以枚举所有不是 $p_i$ 的倍数的 $j$，将 $j, p_ij, p_i^2j, \cdots, p_i^kj$ 这些位置去卷上 $H_i$ 对应的点值，类似一个背包，其它部分就不用管，这样就对了。

最惊人的是以上做法的复杂度分析，对每个 $p_i$ 的复杂度为

$$
\sum\limits_{j\ge 1,p_i^j\le m} \lfloor m/p_i^j \rfloor\le m\sum\limits_{j\ge 1} 1/p_i^j=\frac{m}{p_i-1}
$$

求和后

$$
\sum_{i=1}^{cnt}\frac{1}{p_i-1}=1+\sum_{i=2}^{cnt}\frac{1}{p_i-1}\leq 1+\sum_{i=1}^{cnt-1}\frac{1}{p_i}\leq O(1+\log\log m)
$$

所以总复杂度为 $O(m\log\log m)$。

总结：定义 $\Delta f(n)=f(n)-f(n-1)$（差分），那么

$$
f(n)=\sum_{i=1}^ng(i)h(\left\lfloor n/i\right\rfloor)\iff \Delta f=g*\Delta h
$$

```cpp
#include <bits/stdc++.h>
using namespace std;
#ifdef LOCAL
#define debug(...) fprintf(stderr, ##__VA_ARGS__)
#else
#define endl "\n"
#define debug(...) void(0)
#endif
using LL = long long;
template <unsigned umod>
struct modint {/*{{{*/
  static constexpr int mod = umod;
  unsigned v;
  modint() = default;
  template <class T, enable_if_t<is_integral<T>::value, int> = 0>
    modint(const T& y) : v((unsigned)(y % mod + (is_signed<T>() && y < 0 ? mod : 0))) {}
  modint& operator+=(const modint& rhs) { v += rhs.v; if (v >= umod) v -= umod; return *this; }
  modint& operator-=(const modint& rhs) { v -= rhs.v; if (v >= umod) v += umod; return *this; }
  modint& operator*=(const modint& rhs) { v = (unsigned)(1ull * v * rhs.v % umod); return *this; }
  modint& operator/=(const modint& rhs) { assert(rhs.v); return *this *= qpow(rhs, mod - 2); }
  friend modint operator+(modint lhs, const modint& rhs) { return lhs += rhs; }
  friend modint operator-(modint lhs, const modint& rhs) { return lhs -= rhs; }
  friend modint operator*(modint lhs, const modint& rhs) { return lhs *= rhs; }
  friend modint operator/(modint lhs, const modint& rhs) { return lhs /= rhs; }
  template <class T> friend modint qpow(modint a, T b) {
    modint r = 1;
    for (assert(b >= 0); b; b >>= 1, a *= a) if (b & 1) r *= a;
    return r;
  }
  friend int raw(const modint& self) { return self.v; }
  friend ostream& operator<<(ostream& os, const modint& self) { return os << raw(self); }
  explicit operator bool() const { return v != 0; }
  modint operator-() const { return modint(0) - *this; }
  bool operator==(const modint& rhs) const { return v == rhs.v; }
  bool operator!=(const modint& rhs) const { return v != rhs.v; }
};/*}}}*/
using mint = modint<998244353>;
constexpr int N = 2e7 + 10;
int pri[N], cnt, m, n, mu[N];
mint g[N];
void sieve() {
  fill(pri, pri + n + 1, true);
  pri[0] = pri[1] = false, g[0] = 0, g[1] = 1;
  for (int i = 1; i <= n; i++) {
    if (pri[i]) pri[++cnt] = i, g[i] = qpow(mint(i), m), mu[i] = -1;
    for (int j = 1; j <= cnt && i * pri[j] <= n; j++) {
      pri[i * pri[j]] = false;
      g[i * pri[j]] = g[i] * g[pri[j]];
      mu[i * pri[j]] = -mu[i];
      if (i % pri[j] == 0) break;
      mu[i * pri[j]] = 0;
    }
  }
}
void dirichlet() {
  for (int pt = 1; pt <= cnt; pt++) {
    int p = pri[pt];
    mint p2 = mint(p) * p;
    for (int i = n / p; i >= 1; i--) {
      mint t = 1;
      for (int j = i; j <= n / p; j *= p, t *= p2) g[j * p] += g[i] * ((p2 - 1) * t);
    }
  }
}
int main() {
#ifndef LOCAL
  cin.tie(nullptr)->sync_with_stdio(false);
#endif
  cin >> m >> n;
  sieve();
  for (int i = n; i >= 1; i--) g[i] -= g[i - 1];
  dirichlet();
  for (int i = 1; i <= n; i++) g[i] += g[i - 1];
  modint<(int)1e9 + 7> ans = 0;
  for (int i = 1; i <= n; i++) ans = ans * mint::mod + raw(g[i]),debug("%d%c", raw(g[i]), " \n"[i == n]);
  cout << ans << endl;
  return 0;
}
```
