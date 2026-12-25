水题解。

弱智 ddp 题，写一下，先考虑序列，套路的，设 $f_{i,0/1/2/3}$ 为前 $i$ 个数，已经连续选了 $0/1/2/3$ 个数的贡献最大值，然后这东西直接 $(\max,+)$ 矩阵优化，讨论一下环，做完了。

翻了翻题解，比较有意思的是有个不用断环为链的做法，这里就不复述了。

时间 $O(nk^3 \log n)$，其中 $k=3$。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define pii pair<ll, ll>
#define mp make_pair
#define pb push_back
#define ld lower_bound
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define drep(i, a, b) for (int i = (a); i >= (b); i--)
#define ud upper_bound
#define mem(s, k) memset(s, k, sizeof(s))
#define fi first
#define se second
#define ull unsigned long long
#define vec vector <int>
#define fv inline void
#define fn inline static
#define cmin(x,y) (x=min(x,y))
#define cmax(x,y) (x=max(x,y))
using u16 = unsigned short; using u32 = unsigned; using u64 = unsigned ll; using u128 = __uint128_t;
using i16 = short; using i32 = ll; using i64 = ll; using i128 = __int128_t;
using db = double;
using namespace std;
const i32 N = 1e5 + 5;
struct matrix {
  i32 d[4][4];
  matrix() { mem(d, 0xcf); }
  i32* operator [](i32 x) { return d[x]; }
  inline friend matrix operator *(matrix a, matrix b) {
    matrix c;
    rep (i, 0, 3) rep (j, 0, 3) rep (k, 0, 3) c[i][j] = max(c[i][j], a[i][k] + b[k][j]);
    return c;
  }
} t[N << 2];
i32 n, a[N];
fv build(i32 p, i32 l, i32 r) {
  if (l == r) {
    t[p][0][0] = t[p][1][0] = t[p][2][0] = t[p][3][0] = 0;
    t[p][0][1] = t[p][1][2] = t[p][2][3] = a[l];
    return;
  }
  i32 mid = (l + r) >> 1;
  build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r);
  t[p] = t[p << 1] * t[p << 1 | 1];
}
fv upd(i32 p, i32 x, i32 k, i32 l = 1, i32 r = n) {
  if (l > x || r < x) return ;
  if (l == r) {
    t[p][0][0] = t[p][1][0] = t[p][2][0] = t[p][3][0] = 0;
    t[p][0][1] = t[p][1][2] = t[p][2][3] = k;
    return ;
  }
  i32 mid = (l + r) >> 1;
  upd(p << 1, x, k, l, mid), upd(p << 1 | 1, x, k, mid + 1, r);
  t[p] = t[p << 1] * t[p << 1 | 1];
}
fn i32 qry() {
  matrix c = t[1]; i32 ans = 0;
  rep (i, 0, 3) ans = max(ans, c[i][i]);
  return ans; 
}
fv sol() {
  cin >> n;
  rep (i, 1, n) cin >> a[i];
  build(1, 1, n);
  i32 q; cin >> q;
  cout << qry() << "\n";
  rep (i, 1, q) {
    i32 x, k;
    cin >> x >> k;
    upd(1, x, k);
    cout << qry() << "\n";
  }
}
int main() {
  i32 T = 1;
  while (T--) sol();
}
```
