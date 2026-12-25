首先有一种 $\mathcal{O}(n\log^2 n)$ 的做法，就是直接将下降幂转为普通多项式，普通多项式乘法之后再转回下降幂，但是这里就用到两个模板都是黑的科技，感觉杀鸡用牛刀，考虑别的方式。

考虑两个乘数中的一个，记给出的形式是 $A_0(x)=\sum\limits_{i=0}^n a_ix^{\underline{i}}$，然后试着表示出另一个形式 $B_0(x)=\sum\limits_{i=0}^n b_ix^i$。

有 $A_0(x)=B_0(x)$。两边取 EGF，$x^n$ 的 $0\sim \infty$ 点值下 EGF 为 $\sum\limits_{i=0}^{\infty} \frac{i^{\underline{n}}}{i!}x^i=\sum\limits_{i=0}^{\infty} \frac{i!}{i!(i-n)!}x^i=x^n\sum\limits_{i=0}^{\infty} \frac{x^{i-n}}{(i-n)!}$，由于负数的阶乘定义为无穷大，所以这个东西就是 $x^n\sum\limits_{i=0}^\infty \frac{x^i}{i!}$。由于泰勒展开 $e^x=\sum\limits_{i=0}^\infty\frac{x^i}{i!}$，所以 $x^{\underline{n}}$ 的点值 EGF 就是 $e^xx^n$。

由于 EGF 的性质：

* $cF(x)$ 的 EGF 为 $c\hat{F}(x)$，其中 $c$ 为常数项。
* $F(x)+G(x)$ 的 EGF 为 $\hat{F}(x)+\hat{G}(x)$。

所以左式 $A_0(x)$ 的 EGF 为 $\sum\limits_{i=0}^n a_ix^ie^x=e^x\sum\limits_{i=0}^n a_ix^i$。记 $C_0(x)=\sum\limits_{i=0}^n a_ix^i$，那么把 $C_0(x)$ 和 $e^x$ 卷起来就是 $A_0(x)$ 的 EGF。

再看右式点值的 EGF，系数就是 $\frac{\sum\limits_{i=0}^n b_i0^i}{0!},\frac{\sum\limits_{i=0}^n b_i1^i}{1!},\frac{\sum\limits_{i=0}^n b_i2^i}{2!},\dots$。

左式等于右式，即 $\hat{B_0}(x)=e^xC_0(x)$。

回到原问题，已知 $A_0(x),C_0(x),A_1(x),C_1(x)$，试图求 $G(x)=B_0(x)B_1(x)=\sum\limits_{i=0}^m g_ix^i$。

首先可以求出 $\hat{B_0(x)},\hat{B_1}(x)$，具体就是把 $C_0(x),C_1(x),e^x$ 点值求出来，点值相乘然后 IDFT 还原系数。

接着，我们将 $\hat{B_0(x)},\hat{B_1}(x)$ 的对应系数相乘并乘上 $i!$，那么 $x^i$ 系数就是 $\frac{\sum\limits_{j=0}^n {b_0}_ji^j \sum\limits_{j=0}^n {b_1}_ji^j}{i!}$，你会发现这其实就是 $\hat{G}(x)$ 的系数了。然后因为 $\hat{G}(x)=e^xF(x)$，所以 $F(x)=e^{-x}\hat{G}(x)$，多项式乘法一下，取前 $n+m+1$ 项系数即可。

有很多实现细节。

* 发现实际上需要乘 $2$ 次，而乘一次长度翻倍，所以实际上应该把多项式的长度设为 $len=4\max(n,m)+1$，做点值的时候取 $len$ 次单位根。
* $e^x,e^{-x}$ 都可以直接用泰勒展开转化为 $len-1$ 次多项式。由于我们只取了 EGF 的前 $len$ 项，所以 $e^x,e^{-x}$ 的项数也要这样取，具体发现只需要取到 $2\max(n,m)$。

本题主要考察对 EGF 的灵活运用。共用到 $8$ 次 DFT/IDFT，使用 NTT 实现，预处理阶乘，单位根以及它们的逆元会快一些，用时 $1.99s$，精细实现可能会更快。

```cpp
#include <bits/stdc++.h>

#define ALL(v) begin(v), end(v)
#define All(v, l, r) &v[l], &v[(r) + 1]
using i64 = int64_t;
using u64 = uint64_t;
using db = double;

using std::cin;
using std::cout;

constexpr int N = 1e6 + 5;
constexpr i64 P = 998244353, g = 3;

void Add(i64 &x, i64 y) { x = x + y >= P ? x + y - P : x + y; }
i64 Pow(i64 x, int y) {
   i64 ret = 1;
   for (; y; x = x * x % P, y >>= 1)
      if (y & 1) ret = ret * x % P;
   return ret;
}

int n, m, len = 1, ilen;
std::array<int, N> rev;
std::array<i64, N> wn, iwn, fac, ifac, a, b, e;

void init(int n) {
   wn[0] = iwn[0] = fac[0] = ifac[0] = 1;
   ilen = Pow(len, P - 2);
   i64 w = Pow(g, (P - 1) / len), iw = Pow(w, P - 2);
   for (int i = 0; i < len; ++i)
      rev[i] = rev[i >> 1] / 2 + (i & 1 ? len / 2 : 0);
   for (int i = 1; i < len; ++i)
      wn[i] = wn[i - 1] * w % P, iwn[i] = iwn[i - 1] * iw % P;
   for (int i = 1; i < n; ++i) fac[i] = fac[i - 1] * i % P;

   ifac[n - 1] = Pow(fac[n - 1], P - 2);
   for (int i = n - 2; i; --i)
      ifac[i] = ifac[i + 1] * (i + 1) % P;
   std::copy_n(&ifac[0], len + 1, &e[0]);
   return ;
}

void ntt(int n, std::array<i64, N> &a, int typ) {
   for (int i = 0; i < n; ++i)
      if (i < rev[i]) std::swap(a[i], a[rev[i]]);
   
   for (int t = 2; t <= n; t <<= 1) {
      int _t = t >> 1;
      i64 w = typ == 1 ? wn[n / t] : iwn[n / t];
      for (int i = 0; i < n; i += t) {
         i64 wk = 1;
         for (int j = i; j < i + _t; ++j) {
            i64 x = a[j], y = a[j + _t] * wk % P;
            a[j] = (x + y) % P, a[j + _t] = (x - y + P) % P;
            wk = wk * w % P;
         }
      }
   }

   if (typ == -1)
      for (int i = 0; i < n; ++i) a[i] = a[i] * ilen % P;
   return ;
}

int main() {
   std::ios::sync_with_stdio(false);
   cin.tie(nullptr), cout.tie(nullptr);

   cin >> n >> m, n++, m++;
   while (len <= std::max(n, m) << 2) len <<= 1;
   for (int i = 0; i < n; ++i) cin >> a[i];
   for (int i = 0; i < m; ++i) cin >> b[i];
   init(std::max(n, m) * 2), ntt(len, e, 1);
   ntt(len, a, 1), ntt(len, b, 1);
   for (int i = 0; i < len; ++i) a[i] = a[i] * e[i] % P, b[i] = b[i] * e[i] % P;
   ntt(len, a, -1), ntt(len, b, -1);
   
   for (int i = 0; i < (n + m) << 1; ++i)
      a[i] = a[i] * b[i] % P * fac[i] % P;
   ntt(len, a, 1);
   for (int i = 0; i < len; ++i)
      e[i] = i & 1 ? (P - ifac[i]) % P : ifac[i];
   ntt(len, e, 1);
   for (int i = 0; i < len; ++i) a[i] = a[i] * e[i] % P;
   ntt(len, a, -1);
   for (int i = 0; i < n + m - 1; ++i) cout << a[i] << ' ';
   return 0;
}
```
