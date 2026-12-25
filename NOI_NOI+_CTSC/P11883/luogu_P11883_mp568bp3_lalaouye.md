破防狂交一下午乱搞不如冷静思考一小时。

首先考虑已经确定了 $a$ 怎么做。不妨写出异或方程组，玩一下不难发现有解当且仅当存在一个序列 $a$ 满足 $\bigoplus_{i=1}^{n-1}a_i=a_n$。不妨设 $b_1=0$，考虑构造 $a$。

显然我们在判无解不需要在意数具体长什么样，只需要关心有几个 $1$。那么若我们考虑到 $i$，且当前 $1$ 个数为 $sum$，那么有 $sum_{i-1}+a_i-2x\rightarrow sum_i$。不难发现 $x$ 的取值范围是一段区间，具体的，$x\in[sum-k+a_i,\min(sum,a_i)]$。这一也是容易玩出来的。那么我们直接考虑 dp，设 $f(i,j)$ 表示考虑完 $i$ 且 $sum=j$ 时是否可行，可惜这样转移是 $\mathcal{O}(nk^2)$ 的。我们可以考虑使用并查集优化，因为对于一个 $f(i,j)$ 转移 $i+1$ 时转移只涉及到一个区间，那么我们希望一个状态只被转移一次，于是可以在被转移之后将 $father_j=j+1$。这样复杂度就 $\mathcal{O}(nk)$ 的。

有一些细节。我们需要对于每个状态记录前驱与 $x$，我们可以利用 $x$ 还原 $b$ 序列。

具体可见代码：


```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define rep(i, l, r) for (int i (l); i <= r; ++ i)
#define rrp(i, l, r) for (int i (r); i >= l; -- i)
#define eb emplace_back
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
#define pii pair <int, int>
#define inf 1000000000
#define ls (p << 1)
#define rs (ls | 1)
constexpr int N = 5e6 + 5, M = 5e5 + 5, P = 998244353;
typedef long long ll;
typedef unsigned long long ull;
inline __int128_t rd () {
  __int128_t x = 0, f = 1;
  char ch = getchar ();
  while (! isdigit (ch)) {
    if (ch == '-') f = -1;
    ch = getchar ();
  }
  while (isdigit (ch)) {
    x = (x << 1) + (x << 3) + (ch ^ 48);
    ch = getchar ();
  }
  return x * f;
}
int qpow (int x, int y) {
  ll ret (1);
  for (; y; y >>= 1, x = 1ll * x * x % P) if (y & 1) ret = ret * x % P;
  return ret;
}
void add (auto &x, auto y) {
  x += y;
  if (x >= P) x -= P;
}
int n, k, opt[N];
int a[N];
int ans[N];
int las[N];
vector <int> ra[N];
queue <int> s0, s1;
int fa[N];
int find (int x) { return x == fa[x] ? x : fa[x] = find (fa[x]); }
vector <int> f[N];
int32_t main () {
  // freopen ("1.in", "r", stdin);
  // freopen ("1.out", "w", stdout);
  for (int T (rd ()); T; -- T) {
    n = rd (), k = rd ();
    rep (i, 1, k) las[i] = 0;
    rep (i, 1, n) a[i] = rd ();
    int sum (0), s (0);
    rep (i, 1, n - 1) sum += a[i];
    if ((sum - a[n]) & 1) puts ("NO");
    else if (sum != a[n] && n == 2) puts ("NO");
    else {
      rep (i, 1, n - 1) ra[i].clear (), ra[i].resize (k + 1);
      int t = (sum - a[n]) / 2;
      if (t < 0) {
        puts ("NO"); continue;
      }
      bool fl (0);
      rep (i, 0, n) {
        f[i].resize (k + 1);
        rep (j, 0, k) f[i][j] = -1;
      }
      f[0][0] = 0;
      rep (i, 1, n - 1) {
        rep (j, 0, k) fa[j] = j;
        rep (j, 0, k) {
          if (f[i - 1][j] == -1) continue;
          int lx = j - k + a[i];
          int rx = min (j, a[i]);
          lx = max (0, lx);
          int l = j + a[i] - 2 * rx;
          int r = j + a[i] - 2 * lx;
          l = max (l, 0);
          r = min (r, k);
          if (l > r) continue;
          fa[k + 1] = k + 1, fa[k + 2] = k + 2;
          for (int K (find (l)); K <= r; K = find (K)) {
            fa[K] = K + 2;
            f[i][K] = (j + a[i] - K) / 2;
          }
        }
      }
      if (f[n - 1][a[n]] == -1) {
        puts ("NO"); continue;
      }
      int p = a[n];
      rrp (i, 1, n - 1) {
        opt[i] = f[i][p];
        p = p - a[i] + 2 * opt[i];
      }
      sum = 0; s = 0;
      while (! s0.empty ()) s0.pop ();
      while (! s1.empty ()) s1.pop ();
      rep (i, 1, k) s0.push (i);
      rep (i, 1, n - 1) {
        sum += a[i];
        int tmp = opt[i];
        s += tmp;
        sum -= 2 * tmp;
        rep (j, 1, tmp) {
          ra[i][s1.front ()] = 1;
          s0.push (s1.front ());
          s1.pop ();
        }
        rep (j, 1, a[i] - tmp) {
          ra[i][s0.front ()] = 1;
          s1.push (s0.front ());
          s0.pop ();
        }
      }
      puts ("YES");
      rep (i, 1, k) putchar ('0'); puts ("");
      rep (i, 1, n - 1) {
        rep (j, 1, k) las[j] ^= ra[i][j], putchar ('0' + las[j]); puts ("");
      }
    }
  }
}
```
