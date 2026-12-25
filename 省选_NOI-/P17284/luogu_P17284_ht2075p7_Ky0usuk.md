考虑生成的序列 $p_i'$ 有何特点，我们把操作刻画成，选择若干个区间，把区间全部置零并可以在除开左右端点的位置填上区间和。限制更具体一点：

+ 所有非 $1$ 的数不能和其他数相邻。
+ 所有用 $1$ 间隔开的段内部数的区间和必须等于区间长度。

首先我们考虑对外层 dp，我们设 $f_{i,0/1}$ 代表当前到了 $i$，连续段结尾为 $0/1$ 的方案数。然后考虑段内部的 dp，设 $g_{i,j}$ 代表当前总和为 $i$，还剩下 $j$ 个位置的权值和，直接转移就是 $O(n^3)$ 的。

考虑优化，把贡献拆掉，把每个被 $1$ 间隔开的段分开考虑，我们视作是连续填了 $p'_i$ 个 $x_i$，把序列的权值改为所有数的乘积。更准确说，我们用一个单增的序列 $q_i$ 对 $p'_i$ 建立单射，那么序列的权值就是 $\prod x_{q_i}$，对 $q_i$ 的限制应该是相邻两个数满足差值等于 $0$ 或者 $\ge 2$，并且要求单增。特殊地，长度为 $1$ 并且 $q_i=i$ 的段可以相邻，那么设 $f_{i,j,0/1}$ 代表 $q_i=j$，最后一个段长度是否为 $1$ 的答案，前缀和优化后就是 $O(n^2)$ 的。哦，还需要去掉一下 233 之类的东西，需要再加一维代表是否钦定下一位不相同。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define Debug(fmt, args...) fprintf(stderr, "(func %s, line #%d): " fmt, __func__, __LINE__, ##args), fflush(stderr)
#define debug(fmt, args...) fprintf(stderr, fmt, ##args), fflush(stderr)
#define ll long long
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define pii pair<ll, ll>
#define mp make_pair
#define pb push_back
#define eb emplace_back
#define ld lower_bound
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define drep(i, a, b) for (int i = (a); i >= (b); i--)
#define U(i, a, b) for (int i = (a); i < (b); i++)
#define ud upper_bound
#define mem(s, k) memset(s, k, sizeof(s))
#define fi first
#define se second
#define ull unsigned long long
#define vi vector<ll>
#define fv inline void
#define fn inline static
#define sz(x) (int)(x.size())
#define bp(x) __builtin_popcount(x)
using u8 = unsigned char; using u16 = unsigned short; using u32 = unsigned; using u64 = unsigned ll; using i128 = __int128;
using i16 = short; using i32 = ll; using i64 = ll; using db = long double;
using namespace std;
const i32 mod = 1e9 + 7;
template <typename T> fv chkmax(T &x, T y) { x = x < y ? y : x; }
template <typename T> fv chkmin(T &x, T y) { x = x > y ? y : x; }
fv inc(i32 &x, i32 y) { x = (x + y >= mod ? x + y - mod : x + y); }
fv dec(i32 &x, i32 y) { x = (x - y < 0 ? x - y + mod : x - y); }
fv tim(i32 &x, i32 y) { x = (ull)x * y % mod; }
fn i32 madd(i32 x, i32 y) { return (x + y >= mod ? x + y - mod : x + y); }
fn i32 msub(i32 x, i32 y) { return madd(x, mod - y); }
fn i64 qpow(i64 a, i32 b = mod - 2) {
  i64 ans = 1;
  for (; b; b >>= 1) {
    if (b & 1) ans = ans * a % mod;
    a = a * a % mod;
  }
  return ans;
}
const i32 N = 8e3 + 5;
i32 n, a[N], f[2][N][2][2], sum[N];
int main() {
  IOS;
  cin >> n;
  rep (i, 1, n) cin >> a[i];
  f[0][0][1][0] = 1;
  i32 o = 1;
  rep (i, 1, n) {
    mem(f[o], 0), mem(sum, 0);
    rep (k, 0, n) sum[k] = madd(madd(f[!o][k][0][0], f[!o][k][1][0]), madd(f[!o][k][0][1], f[!o][k][1][1]));
    rep (k, 1, n) inc(sum[k], sum[k - 1]);
    rep (j, 1, n) {
      inc(f[o][j][1][0], sum[j - 2] * a[j] % mod);
      // rep (k, 0, j - 2) inc(f[o][j][1][0], madd(madd(f[!o][k][0][0], f[!o][k][1][0]), madd(f[!o][k][0][1], f[!o][k][1][1])) * a[j] % mod);
      inc(f[o][j][0][0], madd(f[!o][j][0][0], f[!o][j][1][0]) * a[j] % mod);
      if (i == j) inc(f[o][j][1][i != 1], madd(f[!o][j - 1][1][0], f[!o][j - 1][1][1]) * a[j] % mod);
      // cerr << f[i][j][0][0] << " - " << f[i][j][1][0] << " - " << i << " - " << j << "\n";
    }
    
    o ^= 1;
  }
  i32 ans = 0;
  rep (j, 1, n) inc(ans, madd(f[!o][j][0][0], f[!o][j][1][0])), inc(ans, madd(f[!o][j][0][1], f[!o][j][1][1]));
  cout << ans << "\n";
}
```

::::
