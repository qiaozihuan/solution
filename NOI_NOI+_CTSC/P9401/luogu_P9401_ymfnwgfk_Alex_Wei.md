### [P9401 [POI2020-2021R3] Kolekcjoner Bajtemonów 2](https://www.luogu.com.cn/problem/P9401)

一个 $\mathcal{O}((n + d(V)) \log V)$ 的做法，甚至可以做 $1\leq a_i, b_i < 2 ^ {63}$。

答案要么是 $a_1$ 的因数，要么是 $b_1$ 的因数，所以考虑 $\mathrm{solve}(x)$ 表示在 $x$ 的因数内寻找答案。

首先特判全选 $b_i$ 的情况，答案不大于 $5\times 10 ^ 5$。对 $x$ 分解质因数且只保留不大于 $5\times 10 ^ 5$ 的质因子。设得到分解 $X = \prod_{i = 1} ^ k p_i ^ {c_i}$，其中 $p_i$ 是不大于 $5\times 10 ^ 5$ 的质数。

对每个 $a_i$ 和 $b_i$（$2\leq i\leq n$），将 $\gcd(a_i, X)$ 的所有因子出现次数加 $1$，将 $\gcd(b_i, X)$ 的所有因子出现次数加 $1$，但是这样将导致 $\gcd(\gcd(a_i, b_i), X)$ 的所有因子出现次数多算了 $1$，要减掉。最后找到最大的出现次数为 $n - 1$ 的因子作为答案。

对于形如 “将 $i\mid d$ 的 $f_i$ 加上 $v$” 的操作，将 $f_i$ 加上 $v$，处理完所有操作后狄利克雷后缀和。相当于对第 $i$ 维大小是 $c_i + 1$ 的 $k$ 维数组做高维后缀和。因为 $\prod (c_i + 1) = d(X) \leq d(x)$，所以这部分复杂度是 $d(V)\log V$。

求 $\gcd(a_i, X)$ 和 $\gcd(b_i, X)$ 太慢了，直接对每个 $p_j$ 求出 $a_i$ 和 $b_i$ 分别有多少个质因子 $p_j$，此时 $\gcd(a_i, b_i)$ 含有多少个质因子 $p_j$ 也是容易算的。但是取模依然有点慢。注意到只对所有 $p_i$ 取模，所以对每个质因子预处理 FastMod（Barrett Reduction）就跑得飞快。

上述做法可以处理 $1\leq a_i, b_i < 2 ^ {63}$ 的情况，但需要 Pollard-rho 分解质因数（实际上可以不需要，但做法较复杂）。

时间复杂度是 $\mathcal{O}((n + d(V))\log V)$。可以选最小的 $b_i$ 以及对应的 $a_i$，跑得更快。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using lll = __int128_t;
using ui = unsigned int;
using pii = pair<int, int>;
using pll = pair<ll, ll>;
using pdi = pair<double, int>;
using ull = unsigned long long;
using vint = vector<int>;
using vll = vector<ll>;

#define ppc(x) __builtin_popcount(x)
#define clz(x) __builtin_clz(x)

bool Mbe;
// mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
mt19937 rnd(20060130);
int rd(int l, int r) {return rnd() % (r - l + 1) + l;}

constexpr int mod = 1e9 + 7;
void addt(int &x, int y) {x += y, x >= mod && (x -= mod);}
int add(int x, int y) {return x += y, x >= mod && (x -= mod), x;}
int ksm(int a, int b) {
  int s = 1;
  while(b) {
    if(b & 1) s = 1ll * s * a % mod;
    a = 1ll * a * a % mod, b >>= 1;
  }
  return s;
}

char buf[1 << 25], *p1 = buf, *p2 = buf;
#define getc() (p1 == p2 && (p2 = (p1 = buf) + \
  fread(buf, 1, 1 << 25, stdin), p1 == p2) ? EOF : *p1++)
inline ll read() {
  ll x = 0;
  char s = getc();
  while(!isdigit(s)) s = getc();
  while(isdigit(s)) x = x * 10 + s - '0', s = getc();
  return x;
}

#define putc(x) putchar(x)
inline void print(ui x) {
  if(x >= 10) print(x / 10);
  putc(x % 10 + '0');
}

// ---------- templates above ----------

constexpr int N = 1e6 + 5;
constexpr int D = 3e5 + 5;

pii pf[20];
int mnb = 1, f[D], a[N];
ll n, ans, b[N];
struct FastMod {
  ull b, m;
  void init(ull b) {this->b = b, m = ull((lll(1) << 64) / b);}
  bool reduce(ll &a) {
    ull q = ull((lll(m) * a) >> 64);
    ull r = a - q * b;
    r >= b && (r -= b, q++);
    return r ? 0 : (a = q, 1);
  }
} F[20];

void solve(ll x) {
  memset(f, 0, D << 2);
  ll tmp = x;
  int tot = 1, sz = 0;
  for(int i = 2; i <= 5e5 && tmp > 1; i++) {
    if(tmp % i) continue;
    int cnt = 1;
    while(tmp % i == 0) tmp /= i, cnt++;
    F[sz].init(i);
    pf[sz++] = {i, cnt};
    tot *= cnt;
  }
  assert(tot <= D);
  for(int i = 1; i <= n; i++) {
    if(i == mnb) continue;
    ll a = ::a[i], b = ::b[i];
    ll ida = 0, idb = 0, idc = 0, c = 1;
    for(int i = 0; i < sz; i++) {
      int ca = 0, cb = 0;
      while(F[i].reduce(a) && ++ca < pf[i].second - 1);
      while(F[i].reduce(b) && ++cb < pf[i].second - 1);
      int cc = min(ca, cb);
      ida += ca * c, idb += cb * c, idc += cc * c;
      c *= pf[i].second;
    }
    f[ida]++, f[idb]++, f[idc]--;
  }
  for(int i = 0, c = 1; i < sz; i++) {
    for(int j = tot - 1; ~j; j--) {
      int v = j / c % pf[i].second;
      if(v) f[j - c] += f[j];
    }
    c *= pf[i].second;
  }
  for(int j = 0; j < tot; j++) {
    if(f[j] < n - 1) continue;
    ll rep = 1;
    for(int i = 0, c = 1; i < sz; i++) {
      int v = j / c % pf[i].second;
      while(v--) rep *= pf[i].first;
      c *= pf[i].second;
    }
    ans = max(ans, rep);
  }
}
void mian() {
  n = read();
  for(int i = 1; i <= n; i++) {
    a[i] = read(), b[i] = read();
    if(b[i] < b[mnb]) mnb = i;
    ans = __gcd(ans, b[i]);
  }
  solve(a[mnb]), solve(b[mnb]);
  cout << ans << "\n";
}


bool Med;
int main() {
  fprintf(stderr, "%.3lf MB\n", (&Mbe - &Med) / 1048576.0);
  // ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  #ifdef ALEX_WEI
    FILE* IN = freopen("1.in", "r", stdin); 
    FILE* OUT = freopen("1.out", "w", stdout);
  #endif
  int T = 1;
  // cin >> T;
  while(T--) mian();
  fprintf(stderr, "%d ms\n", int(1e3 * clock() / CLOCKS_PER_SEC));
  return 0;
}

/*
g++ a.cpp -o a -std=c++14 -O2 -DALEX_WEI
*/
```
