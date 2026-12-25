你好，我不是很会原根，阶那一套结论，但是我感性证明了一下原根判定定理。思路简单，代码好写。证明是口糊的我数论不好如果有错的话请在评论区告诉我，谢谢！



首先明确阶的定义和一个简单小性质：一个数模 $m$ 的阶 $\delta_m(a)$ 定义为最小的正整数 $x$ 使得 $a^x \equiv 1 \pmod m$。

那么 $a^1, a^2, \dots, a^{\delta_m(a)}$ 模 $m$ 两两不同余。这个很好证，如果有 $0 < x < y<\delta_m(a)$ 使得 $a^x\equiv a^y \pmod m$，那么 $a^{y-x}\equiv 1 \pmod m$，$y-x$ 肯定比 $\delta_m(a)$ 小，矛盾了，证完了。

那么原根是什么？对于 $m$，若 $\gcd(g,m)=1, 0\le g < m, < \delta_m(g) = \varphi(m)$，那么 $g$ 为模 $m$ 的原根。

原根怎么判定？如果 $g$ 满足 $g ^ {\varphi(m)} \equiv 1 \pmod m$，且对于任意素数 $p\mid \varphi(m)$，都有 $g^{\frac{\varphi(m)}{p}} \not\equiv 1 \pmod m$，那么 $g$ 为模 $m$ 的原根。

为什么？首先肯定必要，因为最朴素的验证方式就是枚举每个 $<\varphi(m)$ 的数，然后看它是不是 $g$ 的阶。我们考虑证明为什么只用枚举 $\frac{\varphi(m)}{p}$：如果 $\frac{\varphi(m)}{p}$ 都不是 $g$ 的阶，那么 $\frac{\varphi(m)}{pq}$ 也不可能为阶，其中 $p, q$ 都是 $\varphi(m)$ 的质因数。

考虑反证法，如果 $\frac{\varphi(m)}{p}$ 不是 $g$ 的阶，且 $\frac{\varphi(m)}{pq}$ 是阶。发现 $g^{\frac{\varphi(m)}{p}} = g^{\left({\frac{\varphi(m)}{pq}}q\right) } \equiv g^q \pmod m$，那么由于阶的那个小性质，$\frac{\varphi(m)}{p} = q$，即 $\varphi(m) = pq$。所以 $g^{\frac{\varphi(m)}{pq}} \equiv g \equiv 1 \pmod m$，那么 $g^{\frac{\varphi(m)}{p}} \not\equiv 1 \pmod m$ 就矛盾了。证毕。

于是我们求出最小原根 $g$ 之后，如果 $\gcd(k, \varphi(m))=1$，那么 $g^k \mod m$ 也是模 $m$ 的原根。当然原根一共至多 $\varphi(\varphi(m))$ 个，求完之后排下序输出就行了。

代码不难写，你说对不对！！！

```cpp
#include <bits/stdc++.h>
#define ALL(v) begin(v), end(v)
using i64 = int64_t;
using std::cin;
using std::cout;
constexpr int N = 1e6 + 5;

int n, m, c, d, phi;
std::array<int, N> g, a;

auto qpow(int x, int y) {
   auto ret{1};
   for (; y; x = 1ll * x * x % n, y >>= 1) 
      if (y & 1) ret = 1ll * ret * x % n;
   return ret;
}

auto getphi(int x) {
   int lim = sqrt(x), ret = x;
   for (auto i = 2; i <= lim; ++i) {
      if (x <= 1) break;
      if (x % i) continue;
      ret = ret / i * (i - 1);
      while (!(x % i)) x /= i;
   }
   if (x > 1) ret = ret / x * (x - 1);
   return ret;
}

auto check(int x) {
   if (qpow(x, phi) != 1) return 0;
   for (auto i = 1; i <= m; ++i)
      if (qpow(x, a[i]) == 1) return 0;
   return 1;
}

auto solve() {
   cin >> n >> d;
   c = m = 0, phi = getphi(n);
   auto x{phi};
   for (auto i = 2; i * i <= phi; ++i) {
      if (x <= 1) break;
      if (x % i) continue;
      a[++m] = phi / i;
      while (!(x % i)) x /= i;
   }
   if (x > 1) a[++m] = phi / x;

   for (auto i = 1; i <= n; ++i)
      if (check(i)) { g[++c] = i; break;}
   if (c && g[1] != 1) {
      auto mi{g[1]}, lim{getphi(phi)};
      for (auto k = 2; k <= n && c < lim; ++k) {
         mi = 1ll * mi * g[1] % n;
         if (std::__gcd(k, phi) == 1) g[++c] = mi;
      }
   }
   std::sort(&g[1], &g[c + 1]);
   cout << c << "\n";
   for (auto i = 1; i <= c / d; ++i) cout << g[i * d] << ' ';
   cout << "\n";
   return ;
}

auto main() -> int {
   std::ios::sync_with_stdio(false);
   cin.tie(nullptr), cout.tie(nullptr);

   auto t{0}; cin >> t;
   while (t--) solve();
   return 0;
}
