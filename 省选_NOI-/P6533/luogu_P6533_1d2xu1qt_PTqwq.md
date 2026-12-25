转送门：https://www.luogu.com.cn/problem/P6533

一个暴力的做法是，每次修改之后 DP，设 $f_i$ 为当前有 $i$ 个人买了彩色画，$i > c$ 的方案也累加在 $f_c$ 上，这样答案就是 $f_c$ 了。转移就是一个很简单的背包了。~~或者也可以理解成多项式乘法~~

做题的时候有想到线段树维护矩阵，然后矩阵加速，但是复杂度寄了。

我们考虑用线段树维护 $f$ 数组，合并 $f$ 和 $g$ 两个数组的方程就是：

$$h_{\min(i + j,c)} \leftarrow f_{i}g_j (0 \leq i, j \leq c)$$

如果 $i + j > c$ 还可以利用后缀和加速一下，先把代码放出来：

```cpp
info operator + (info l, info r) {
  info mid;
  for (int i = 0;i <= c; ++ i) mid.f[i] = 0;
  suf[c + 1] = 0;
  for (int i = c;i >= 0; -- i) suf[i] = (suf[i + 1] + r.f[i]) % mod;
  for (int i = 0;i <= c; ++ i) {
    for (int j = 0;i + j <= c; ++ j) {
      int kd = ((int) (l.f[i])) * ((int) (r.f[j])) % mod;
      mid.f[i + j] = (mid.f[i + j] + kd) % mod;
    }
    int L = c - i + 1;
    int tmp = suf[L];
    tmp = tmp * ((int) (l.f[i])) % mod;
    if (L <= c) mid.f[c] = (mid.f[c] + tmp) % mod;
  }
  return mid;
}
```

然后就是线段树单点修改，查询的时候可以直接查询 `val[1]`，可以省点时间。

写完交上去 MLE 了，怎么会是呢。

我们注意到模数只有 $10^4 + 7$，而 `short` 可以存下，我们考虑存 dp 数组的时候用 `short`，中间转移的时候用 `int` 暂时存储。

然后就可以轻松过掉了。/cf

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
inline int read () {
  int x = 0, f = 0;
  char c = getchar ();
  for ( ; c < '0' || c > '9' ; c = getchar ()) f |= (c == '-');
  for ( ; c >= '0' && c <= '9' ; c = getchar ()) x = (x << 1) + (x << 3) + (c & 15);
  return f == 0 ? x : -x;
}
inline ll readll () {
  ll x = 0, f = 0;
  char c = getchar ();
  for ( ; c < '0' || c > '9' ; c = getchar ()) f |= (c == '-');
  for ( ; c >= '0' && c <= '9' ; c = getchar ()) x = (x << 1) + (x << 3) + (c & 15);
  return f == 0 ? x : -x;
}
inline ll pow_mod (ll a, ll b, ll p) {
  ll res = 1;
  while (b) {
    if (b & 1) res = res * a % p;
    b >>= 1, a = a * a % p;
  }
  return res;
}
const int N = 1e5 + 5;
const int mod = 1e4 + 7;
int n, c, q;
int a[N], b[N];
short suf[23];
namespace my_solution {
  struct info {
    short f[23];
  };
  info operator + (info l, info r) {
    info mid;
    for (int i = 0;i <= c; ++ i) mid.f[i] = 0;
    suf[c + 1] = 0;
    for (int i = c;i >= 0; -- i) suf[i] = (suf[i + 1] + r.f[i]) % mod;
    for (int i = 0;i <= c; ++ i) {
      for (int j = 0;i + j <= c; ++ j) {
        int kd = ((int) (l.f[i])) * ((int) (r.f[j])) % mod;
        mid.f[i + j] = (mid.f[i + j] + kd) % mod;
      }
      int L = c - i + 1;
      int tmp = suf[L];
      tmp = tmp * ((int) (l.f[i])) % mod;
      if (L <= c) mid.f[c] = (mid.f[c] + tmp) % mod;
    }
    return mid;
  }
  info val[N << 2];
  inline void push_up (int u) {val[u] = (val[u << 1] + val[u << 1 | 1]);}
  inline void update (int u, int l, int r, int id, int va, int vb) {
    if (l == r) {
      for (int i = 2;i <= c; ++ i) val[u].f[i] = 0;
      val[u].f[0] = vb, val[u].f[1] = va;
      return ;
    }
    int mid = l + r >> 1;
    if (id <= mid) update (u << 1, l, mid, id, va, vb);
    else update (u << 1 | 1, mid + 1, r, id, va, vb);
    push_up (u);
  }
  inline void solve () {
    for (int i = 1;i <= n; ++ i) a[i] %= mod, b[i] %= mod;
    for (int i = 1;i <= n; ++ i) update (1, 1, n, i, a[i], b[i]);
    while (q --) {
      int u = read ();
      a[u] = read (), b[u] = read ();
      a[u] %= mod, b[u] %= mod;
      update (1, 1, n, u, a[u], b[u]);
      int zzz = val[1].f[c];
      printf ("%d\n", zzz);
    }
  }
}
signed main () {
  n = read (), c = read ();
  for (int i = 1;i <= n; ++ i) a[i] = read ();
  for (int i = 1;i <= n; ++ i) b[i] = read ();
  q = read ();
  my_solution :: solve ();
  return 0;
}
```
