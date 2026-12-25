正着做会导致前面定了符号的 $x_i$ 被取反这很不好维护，反着做就没有这样的问题所以把序列取反后缀改前缀，假设符号序列为 $\{k_n\}$，那么这个序列合法当且仅当 $\forall i\in [1,n],0\leq\sum_{j=1}^ik_i\leq n$，于是枚举这个值，设 $f_{i,j}$ 表示考虑到 $x_i$，$k_i$ 的前缀和为 $j$ 的答案，有转移 
$$dp_{i,j}=\max\{dp_{i-1,j-1}+x_i,dp_{i-1,j+1}-x_i\}$$
发现这相当于关于 $j$ 的函数 $dp_{i,j}$ 和 ${-x_i,x_i}$ 做 $(\max,+)$ 卷积（钦定 $-x_i$ 的下标为 -1，$x_i$ 下标是 1），考虑归纳证明 $f_i(j)=dp_{i,j}$ 的凸性。

对于 $f_0$ 凸性显然，对于 $i-1\rightarrow i$ 的转移由 Minkowski 和经典结论可知如果 $f_{i-1}$ 是凸的那么 $f_i$ 也是凸的，由归纳原理凸性得证。

用闵和的方式维护差分的形式是不可行的，考虑 slope-trick 地维护拐点，考虑一次转移 $i-1\rightarrow i$ 的影响，发现这种两边向中间的平移不好维护，考虑先把答案减去 $\sum x_i$，这样先把 $f_{i-1}$ 平移，然后 $dp_{i,j}=\max\{dp_{i,j},dp_{i-1,j-2}+2x_i\}$，又发现 $dp_{i,j}$ 有值当且仅当 $i,j$ 奇偶性相同，于是 $j-2\rightarrow j$ 可以改成 $j-1\rightarrow j$，改一下范围即可，弄明白这些就可以 multiset 维护拐点做了。

代码：

```cpp
#include <bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define inf 0x3f3f3f3f
#define eps 1e-8
#define fi first
#define se second
#define pn putchar(10)
#define pp putchar(' ')
#define pii pair<int, int>
#define pdi pair<ll, ll>
#define mem(aa, bb) memset(aa, bb, sizeof(aa))
#define fo(i, a, b) for (int i = (a); i <= (b); ++i)
#define Fo(i, a, b) for (int i = (a); i >= (b); --i)
#define pb push_back
#define reg register
#define eb emplace_back
#define bct __builtin_popcount
#define mk make_pair
#define IT iterator
#define all(x) x.begin(), x.end()
#define lbd lower_bound
#define ubd upper_bound
#define lowbit(x) ((x) & (-(x)))
#define gb(x, i) ((x >> i) & 1)
#define IOS cin.tie(0)->sync_with_stdio(false), cout.tie(0)
#define FILE(s) freopen(s ".in", "r", stdin), freopen(s ".out", "w", stdout)
using namespace std;

typedef int64_t i64;
typedef uint32_t u32;
typedef uint64_t u64;
typedef __int128 i128;
typedef __uint128_t u128;
typedef double db;
typedef long long ll;

// #define getchar getchar_unlocked
// #define putchar putchar_unlocked

// clang-format off
template <class T> inline void read(T &s)
{
 s = 0; reg int f = 1; reg char c = getchar(); while (!isdigit(c)) f ^= (c == '-'), c = getchar();
 while (isdigit(c)) s = (s << 1) + (s << 3) + (c ^ 48), c = getchar(); s = f ? s : -s;
}
template <class T> inline void wr(T x)
{
 if (x < 0) putchar('-'), x = -x; int buf[21], top = 0; while (x) buf[++top] = x % 10, x /= 10;
 if (!top) buf[++top] = 0; while (top) putchar(buf[top--] ^ '0');
}
template <class T> inline bool ckmn(T &a, T b) { return a > b ? a = b, 1 : 0; }
template <class T> inline bool ckmx(T &a, T b) { return a < b ? a = b, 1 : 0; }
template <class T, class... A> inline void read(T &x, A &...a) { read(x), read(a...); }
template <class T, class... A> inline void ckmn(T &x, T y, A &...a) { return ckmn(x, y) | ckmn(x, a...); }
template <class T, class... A> inline void ckmx(T &x, T y, A &...a) { return ckmx(x, y) | ckmx(x, a...); }

const ll NN = 1e6 + 5, mod = 1e9 + 9;
ll Pre[NN], Inv[NN];
inline ll qpow(ll a, ll b) { return !b ? 1ll : qpow(a * a % mod, b >> 1) * ((b & 1) ? a : 1ll) % mod; }
inline ll C(ll n, ll m) { return (n < m || m < 0) ? 0 : Pre[n] * Inv[m] % mod * Inv[n - m] % mod; }
inline void InitC(int n) { Pre[0] = Inv[0] = 1; fo(i, 1, n) Pre[i] = Pre[i - 1] * i % mod; Inv[n] = qpow(Pre[n], mod - 2); Fo(i, n - 1, 1) Inv[i] = Inv[i + 1] * (i + 1) % mod; }// clang-format on

const int N = 300005;
int n, m, x[N];
signed main()
{
 int T;
 read(T);
 while (T--)
 {
  read(n, m);
  fo(i, 1, m) read(x[m - i + 1]);
  multiset<int, greater<int>> se;
  ll v0 = 0, ans;
  fo(i, 1, m)
  {
   se.insert(2 * x[i]), v0 -= x[i];
   if (i & 1) v0 += *se.begin(), se.erase(se.begin());
   while (se.size() >= (i & 1 ? (n + 1) >> 1 : (n + 2) >> 1)) se.erase(prev(se.end()));
  }
  ans = v0;
  for (int x : se) v0 += x, ckmx(ans, v0);
  wr(ans), pn;
 }
 return 0;
}
```
