咋全是根号。

首先答案具有决策单调性，考虑 $l_2=r_2$ 怎么做。我们对序列 $1$ 建立下标线段树，对于每个节点 $[l,r]$，那么序列 $2$ 在 $[l,r]$ 跑决策单调性时，决策点最多只会有 $r-l+1$ 个。

因此我们对每个节点维护一个分段函数，每次查询 $l_2=r_2=x$ 时，在线段树上 $O(\log n)$ 个节点上，每个节点二分出来 $x$ 所在的段，最后所有答案取 $\max$，就可以做到 $O(q \log^2 n)$，更进一步，可以离线下来扫一遍做到 $O(q \log n)$。这个分段函数可以从左右儿子合并，建树代价是 $O(n \log n)$。

接着考虑 $l_2 \ne r_2$，继续延续我们的思路，我们记一个节点的分段函数形如 $[a_1,a_2),[a_2,a_3),...,[a_k,a_{k+1})$，考虑二分 $l_2,r_2$ 出现的位置，那么形如 $[l_2,a_i),[a_i,a_{i+1}),...,[a_j,r_2]$，我们需要求出每一段的答案。

首先两边两个散块相当于 $O(q \log n)$ 次 sub4 的查询，中间的所有整块可以预处理，总量是 $O(n \log n)$ 次 sub4 的查询，因此总复杂度是 $O((n+q) \log^3 n)$，离线下来扫一遍可以做到 $O((n+q) \log^2 n)$。跑的非常快，跑到了次优解。

下面给了一份 sub4 的参考代码。

::::info[一份 sub4 的 3log 代码]
```cpp
#include <bits/stdc++.h>
#define Debug(fmt, args...) fprintf(stderr, "(func %s, line #%d): " fmt, __usr_func__, __LINE__, ##args), fflush(stderr)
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
using u8 = unsigned char; using u16 = unsigned short; using u32 = unsigned; using u64 = unsigned ll;
using i16 = short; using i32 = ll; using i64 = ll; using db = long double;
using namespace std;
const i32 N = 5e5 + 5, mod = 998244353;
template <typename T> fv chkmax(T &x, T y) { x = x < y ? y : x; }
template <typename T> fv chkmin(T &x, T y) { x = x > y ? y : x; }
fv inc(i64 &x, i64 y) { x = (x + y >= mod ? x + y - mod : x + y); }
fv dec(i64 &x, i64 y) { x = (x - y < 0 ? x - y + mod : x - y); }
fn i64 madd(i64 x, i64 y) { return (x + y >= mod ? x + y - mod : x + y); }
fn i64 msub(i64 x, i64 y) { return madd(x, mod - y); }
i32 n, m, a[N], b[N], c[N], d[N];
fn i32 get(i32 j, i32 i) {
  return (a[i] + c[j]) * (b[i] + d[j]);
}
struct SGT1 {
  vector <pii> A[N << 2];
  fn bool right_wins(i32 lp, i32 rp, i32 g) {
    return get(g, rp) > get(g, lp);
  }
  fv insert(i32 p, pii x) {
    if (sz(A[p]) && x.se == A[p].back().se) return ;
    A[p].pb(x);
  }
  fv up(i32 p) {
    A[p].clear();
    i32 i = 0, j = 0;
    while (i < sz(A[p << 1]) && j < sz(A[p << 1 | 1])) {
      i32 lp = A[p << 1][i].se, rp = A[p << 1 | 1][j].se;
      i32 L1 = A[p << 1][i].fi, R1 = (i + 1 < sz(A[p << 1]) ? A[p << 1][i + 1].fi : m + 1);
      i32 L2 = A[p << 1 | 1][j].fi, R2 = (j + 1 < sz(A[p << 1 | 1]) ? A[p << 1 | 1][j + 1].fi : m + 1);
      i32 l = max(L1, L2), r = min(R1, R2) - 1;
      if (!right_wins(lp, rp, l)) {
        insert(p, {l, lp});
      } else if (right_wins(lp, rp, r)) {
        insert(p, {l, rp});
      } else {
        i32 L = l, R = r, ans = l - 1;
        while (L <= R) {
          i32 mid = (L + R) >> 1;
          if (right_wins(lp, rp, mid)) {
            ans = mid;
            L = mid + 1;
          } else {
            R = mid - 1;
          }
        }
        insert(p, {l, rp});
        insert(p, {ans + 1, lp});
      }
      if (R1 == r + 1) i++;
      if (R2 == r + 1) j++;
    }
  }
  fv build(i32 p, i32 l, i32 r) {
    A[p].clear();
    if (l == r) return insert(p, {1, l});
    i32 mid = (l + r) >> 1;
    build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r), up(p);
  }
  i32 qry(i32 p, i32 ql, i32 qr, i32 x, i32 l = 1, i32 r = n) {
    if (l > qr || r < ql) return 0;
    if (ql <= l && r <= qr) {
      auto it = --ud(A[p].begin(), A[p].end(), mp(x, 1000000ll));
      return get(x, it -> se);
    }
    i32 mid = (l + r) >> 1;
    return max(qry(p << 1, ql, qr, x, l, mid), qry(p << 1 | 1, ql, qr, x, mid + 1, r));
  }
} T;
vector<long long> build_teams(vector<int> A1, vector<int> B1, vector<int> A2, vector<int> B2, vector<int> L1, vector<int> R1, vector<int> L2, vector<int> R2) {
  n = A1.size(), m = A2.size();
  rep (i, 1, n) a[i] = A1[i - 1], b[i] = B1[i - 1];
  rep (i, 1, m) c[i] = A2[i - 1], d[i] = B2[i - 1];
  T.build(1, 1, n); vi S;
  U (i, 0, L1.size()) S.pb(T.qry(1, L1[i] + 1, R1[i] + 1, L2[i] + 1));
  return S;
}
```
