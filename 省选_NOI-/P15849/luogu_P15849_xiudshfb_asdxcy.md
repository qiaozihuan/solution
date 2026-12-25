### 简要题意

给定一个只有三个颜色的颜色序列，你需要选择一个长度最大的区间使得最大颜色出现次数减去最小颜色出现次数不超过 $k$。

### 思路

记 $pre_{i, c}$ 表示颜色 $c$ 的出现次数的前缀和数组。

考察一个合法区间 $[j + 1, i]$，不妨假设颜色按出现次数升序排列为 $x, y, z$，有：

$$
pre_{i, x} - pre_{j, x} \le pre_{i, y} - pre_{j, y} \le pre_{i, z} - pre_{j, z}
$$

将它们写开并移项：

$$
\left\{
\begin{array}{}
pre_{i, x} - pre_{i, y} \le pre_{j, x} - pre_{j, y} \\
pre_{i, y} - pre_{i, z} \le pre_{j, y} - pre_{j, z} \\
pre_{i, x} - pre_{i, z} = pre_{j, x} - pre_{j, z} - k
\end{array}
\right.
$$

第三个式子是因为先判完 $[1, n]$ 的合法性之后，恰好等于 $k$ 时一定不劣。

记 $a_i = pre_{i, x} - pre_{i, y}, b_i = pre_{i, y} - pre_{i, z}, c_i = pre_{i, x} - pre_{i, z}$，则 $a_i + b_i = c_i$，将其代回原先的不等式，得：

$$
\left\{
\begin{array}{}
a_i \le a_j \le a_i + k \\
c_i = c_j + k
\end{array}
\right.
$$

这个可以简单扫描线，线段树可以维护。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define pb push_back
using namespace std;

const int N = 2e5 + 5;
int n, k, x, ans, a[N], b[N], c[N], id[N], pre[N][4];
vector<int> v;

namespace SGT {
  #define mid ((L + R) >> 1)
  #define son p, L, R
  #define lson ls(p), L, mid
  #define rson rs(p), mid + 1, R

  int mn[N << 3];

  inline int ls(int p) {
    return p << 1;
  }

  inline int rs(int p) {
    return p << 1 | 1;
  }

  inline void psup(int p) {
    mn[p] = min(mn[ls(p)], mn[rs(p)]);
    return ;
  }

  inline void build(int p = 1, int L = -N, int R = N) {
    mn[p] = 1e18;
    if(L == R) return ;
    build(lson), build(rson), psup(p);

    return ;
  }

  inline void add(int x, int k, int p = 1, int L = -N, int R = N) {
    if(L == R) {
      if(k == 1e18) mn[p] = k;
      else mn[p] = min(mn[p], k);
      return ;
    }

    if(x <= mid) add(x, k, lson);
    else add(x, k, rson);

    psup(p);

    return ;
  }

  inline int query(int l, int r, int p = 1, int L = -N, int R = N) {
    if(l <= L && R <= r) return mn[p];

    int res = 1e18;

    if(l <= mid) res = min(res, query(l, r, lson));
    if(r > mid) res = min(res, query(l, r, rson));

    return res;
  }

  #undef mid
  #undef son
  #undef lson
  #undef rson
}

using namespace SGT;

signed main() {
  ios_base :: sync_with_stdio(NULL);
  cin.tie(nullptr);
  cout.tie(nullptr);

  cin >> n >> k;
  for(int i = 1 ; i <= n ; ++ i) {
    cin >> x;
    for(int j = 1 ; j <= 3 ; ++ j) {
      pre[i][j] = pre[i - 1][j];
      if(x == j) ++ pre[i][j];
    }
  }

  if(max({abs(pre[n][1] - pre[n][2]), abs(pre[n][2] - pre[n][3]), abs(pre[n][3] - pre[n][1])}) <= k) return cout << n, 0;

  for(int x = 1 ; x <= 3 ; ++ x) {
    for(int y = 1 ; y <= 3 ; ++ y) {
      if(x == y) continue ;

      int z = 0, lst = 0, pos = 0;

      if(min(x, y) == 1 && max(x, y) == 2) z = 3;
      else if(min(x, y) == 1 && max(x, y) == 3) z = 2;
      else z = 1;

      for(int i = 1 ; i <= n ; ++ i)
        a[i] = pre[i][x] - pre[i][y], c[i] = pre[i][z] - pre[i][x];

      build();
      iota(id, id + 1 + n, 0);
      sort(id, id + 1 + n, [&](const int &x, const int &y) {
        return c[x] < c[y];
      });

      for(int i = 0 ; i <= n ; ++ i) {
        if(c[id[i]] - k != lst) {
          for(auto j : v)
            add(j, 1e18);
          v.clear();
        }

        while(pos <= n && c[id[pos]] <= c[id[i]] - k) {
          if(c[id[pos]] == c[id[i]] - k) {
            lst = c[id[pos]];
            v.pb(a[id[pos]]);
            add(a[id[pos]], id[pos]);
          }
          ++ pos;
        }

        ans = max(ans, id[i] - query(a[id[i]], a[id[i]] + k));
      }
    }
  }

  cout << ans;

  return 0;
}
```
