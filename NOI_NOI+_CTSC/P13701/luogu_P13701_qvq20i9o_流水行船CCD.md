特判掉存在 $b_i=m$ 的情况，一定有解，剩余的 $b$ 去重后从小到大排序。

特判 $n=2$ 的情况，就是判断方程 $ax+by=m$ 是否存在正整数解或者 $2$ 个非负整数解 $(x,0),(0,y)$。

那么对于 $n>2$ 的情况就扩展一下该算法，考虑如果 $n$ 能被 $>1$ 种长度的砖表示出来，那么选取字典序最小的解再将其倒序得到另一个解，这两个解一定合法。

对于官方做法到这里直接使用了 bitset 优化完全背包，但是这太慢了。

我们充分发扬人类智慧。如果 $b_i|m$ 的 $b_i$ 有 $\ge 2$ 个，直接任取两个这样 $b_i$ 跑 $n=2$ 的算法一定有解。否则：

只取排序完后前 $B$ 小的 $b$ 以及对 $\gcd(b_1,\cdots,b_n)$ 有贡献，即使得 $\gcd(b_1,\cdots,b_{i-1})>\gcd(b_1,\cdots,b_{i})$ 的所有 $b_i$，用这些元素去跑完全背包，复杂度 $\mathcal{O}(Bm)$。

但只是这样会被卡掉，是因为较大的 $b_i$ 加入后可能会更优，考虑猜测数据中这样的 $b_i$ 只会有 $1$ 个，于是花调和级数的时间对于每个 $b_i$ 枚举放入 $k \le \frac{m}{b_i}$ 个 $b_i$，看这样剩余部分能否利用之前的 $B$ 个数凑出来即可。

这样的复杂度是 $\mathcal{O}(m (B + \log m))$ 的，取 $B=100$ 跑的飞快，可以在 100ms 内通过这道题。

```cpp
// 我是坚固板 我是版固件 我是兼办股 我是固件办 我是古板监 我是半间鼓
#include<bits/stdc++.h>
using ll = long long; using ull = unsigned long long; using uint = unsigned int;
#define cmd std::cerr
#define cprt(...) fprintf(stderr, __VA_ARGS__)
#define REQ(i, l, r) for (int i = l; i <  r; ++i)
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
namespace JoKing { const int _L = 1 << 20; char _bf[_L], *_p1 = _bf, *_p2 = _bf;
#define gc() (_p1 == _p2 && (_p2 = (_p1 = _bf) + fread(_bf, 1, _L, stdin), _p1 == _p2) ? EOF : *_p1++)
inline ll ldr() { char ch = gc(); bool f = 0; ll x = 0; while (ch < '0' || '9' < ch) f = (ch == '-'), ch = gc(); while ('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + (ch & 15), ch = gc(); return f ? -x : +x; }
inline char ldc() { char ch = gc(); while (isspace(ch)) ch = gc(); return ch; }
#define eb emplace_back
#define mset(a, v, n) memset((a), (v), sizeof((a)[0]) * (n))
#define mcpy(a, b, n) memcpy((a), (b), sizeof((a)[0]) * (n))
const int N = 3e5 + 3, inf = 1e9 + 7; const uint P = 1e9 + 7; // 
ull qpow(ull X, ull Y) { ull R = 1; for (; Y; (X *= X) %= P, Y >>= 1u) if (Y & 1u) (R *= X) %= P; return R; }
int n, m, b[N];
ll exgcd(ll a, ll b, ll &x, ll &y) {
  if (!b) return x = 1, y = 0, a;
  ll g = exgcd(b, a % b, y, x);
  return y -= (a / b) * x, g;
}
bool solve2(int op = 0) { // b[1], b[2]
  ll x = 0, y = 0, g = exgcd(b[1], b[2], x, y);
  if (m % g) {
    if (op) return 0;
    std::cout << "impossible\n";
  } else {
    x *= m / g, x %= b[2] / g; if (x <= 0) x += b[2] / g; if (x <= 0) x += b[2] / g;
    if (x - b[2] / g == 0 && m - b[1] * x == 0) {
      std::cout << "possible\n";
      std::cout << m / b[1] << '\n';
      REP(i, 1, m / b[1]) std::cout << b[1] << ' ';
      std::cout << '\n';
      std::cout << m / b[2] << '\n';
      REP(i, 1, m / b[2]) std::cout << b[2] << ' ';
      std::cout << '\n';
    } else {
      y = (m - b[1] * x) / b[2];
      if (m - b[1] * x > 0) {
        std::cout << "possible\n";
        if (x == b[2] / g) {
          std::cout << x + y << '\n';
          REQ(i, 1, x) std::cout << b[1] << ' ';
          REP(i, 1, y) std::cout << b[2] << ' ';
          std::cout << b[1] << '\n';
          std::cout << m / b[2] << '\n';
          REP(i, 1, m / b[2]) std::cout << b[2] << ' ';
          std::cout << '\n';
        } else {
          std::cout << x + y << '\n';
          REP(i, 1, x) std::cout << b[1] << ' ';
          REP(i, 1, y) std::cout << b[2] << ' ';
          std::cout << x + y << '\n';
          REP(i, 1, y) std::cout << b[2] << ' ';
          REP(i, 1, x) std::cout << b[1] << ' ';
          std::cout << '\n';
        }
      } else {
        if (op) return 0;
        std::cout << "impossible\n";
      }
    }
  }
  return 1;
}
bool f[N]; int g[N];
signed Create(int TID) {
  n = ldr(), m = ldr();
  REP(i, 1, n) b[i] = ldr();
  std::sort(b + 1, b + n + 1), n = std::unique(b + 1, b + n + 1) - b - 1;
  if (b[n] == m) return std::cout << "possible\n1\n" << m << '\n' << "1\n" << m << '\n', 0;
  if (n == 1) return std::cout << "impossible\n", 0;
  if (n == 2) return solve2(), 0;
  std::vector<int> p; REP(i, 1, n) if (m % b[i] == 0) p.eb(b[i]);
  if ((int)p.size() > 1) return b[1] = p[0], b[2] = p[1], solve2(), 0;
  if (b[1] == 1) return solve2(), 0;
  {
    static int tb[N]; REP(i, 1, n) tb[i] = b[i];
    if ((int)p.size() == 1) {
      int val = p[0];
      REP(i, 1, n) if (val != tb[i]) 
        if (b[1] = val, b[2] = tb[i], solve2(1)) return 0;
    }
//    REP(i, 1, n) REQ(j, std::max(i - 3, 1), i) 
//      if (b[1] = tb[j], b[2] = tb[i], solve2(1)) return 0;
    REP(i, 1, n) b[i] = tb[i];
  }
  int G = 0; p.clear(); 
  REP(i, 1, n) { int tG = std::__gcd(G, b[i]); if (m % b[i] && (!G || tG < G || p.size() < 100)) p.eb(b[i]), G = tG;  }
  if (!G || m % G) return std::cout << "impossible\n", 0;
  REP(i, 1, m) f[i] = 0, g[i] = 0;
  f[0] = 1, std::reverse(p.begin(), p.end());
  for (int v : p) REP(i, v, m) if (f[i - v]) f[i] = 1, g[i] = v;
  if (f[m]) {
    std::cout << "possible\n";
    int i = m; std::vector<int> o;
    while (i) o.eb(g[i]), i -= g[i];
    std::cout << o.size() << '\n';
    for (int x : o) std::cout << x << ' ';
    std::cout << '\n';
    std::reverse(o.begin(), o.end());
    std::cout << o.size() << '\n';
    for (int x : o) std::cout << x << ' ';
    std::cout << '\n';
  } else {
    PER(C, n, 1) {
      for (int tm = m, V = 0; tm > 0; tm -= b[C], ++V) if (f[tm]) {
        p.eb(b[C]), std::sort(p.begin(), p.end(), std::greater<int>());
        REP(i, 1, m) f[i] = 0, g[i] = 0;
        f[0] = 1, std::reverse(p.begin(), p.end());
        for (int v : p) REP(i, v, m) if (f[i - v]) f[i] = 1, g[i] = v;
        std::cout << "possible\n";
        int i = m; std::vector<int> o;
        while (i) o.eb(g[i]), i -= g[i];
        std::cout << o.size() << '\n';
        for (int x : o) std::cout << x << ' ';
        std::cout << '\n';
        std::reverse(o.begin(), o.end());
        std::cout << o.size() << '\n';
        for (int x : o) std::cout << x << ' ';
        std::cout << '\n';
        return 0;
      }
    }
    std::cout << "impossible\n";
  }
  return 0;
}
void FlyWheel() { } }
signed main() {
  std::ios::sync_with_stdio(false), std::cin.tie(0), std::cout.tie(0);
  int TEST = JoKing::ldr(), TID = 0;
  while (TEST--) JoKing::Create(++TID), JoKing::FlyWheel();
  cmd << clock() * 1000.0 / CLOCKS_PER_SEC << "ms\n";
  return 0;
}
```
