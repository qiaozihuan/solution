设 $g_i$ 表示长度为 $i$ 的非降子序列有多少个。我们考虑最后数列剩下了 $i$ 个数，那么方案数则为 $g_i\times (n-i)!$。

但是这样有一个问题。就是当剩下 $i+1$ 个数时，序列已经非降，那么就应该停止。具体的，对于一个长度为 $i$ 的非降子序列，我们删掉任意一个数还是非降的，那么多算的方案数即为 $g_{i}\times (n-i)!\times i$。减去这部分即可。

::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 2000 + 5, mod = 1e9 + 7;

int n, a[N], f[N][N], g[N], res, fac[N], b[N], tot;

struct edge {
  int c[N];
  void modify(int x, int v) {
    for (int i = x; i <= N - 5; i += i & -i) c[i] += v, c[i] %= mod;
  } 
  int query(int x) {
    int res = 0;
    for (int i = x; i; i -= i & -i) res += c[i], res %= mod;
    return res;
  }
}tr[N]; 

signed main() {
  cin >> n; fac[0] = 1;
  _for(i, 1, n) fac[i] = fac[i - 1] * i % mod;
  _for(i, 1, n) cin >> a[i], b[++tot] = a[i];
  sort(b + 1, b + tot + 1);
  tot = unique(b + 1, b + tot + 1) - b - 1; 
  _for(i, 1, n) a[i] = lower_bound(b + 1, b + tot + 1, a[i]) - b;
  _for(i, 1, n) {
    f[i][1] = 1; 
    _for(j, 2, i) f[i][j] = tr[j - 1].query(a[i]);
    _for(j, 1, i) tr[j].modify(a[i], f[i][j]);
  }
  _for(i, 1, n) {
    _for(j, i, n) g[i] = (g[i] + f[j][i]) % mod;
  }
  _for(i, 1, n) res = (res + g[i] * fac[n - i] % mod) % mod;
  _for(i, 2, n) res = (res - g[i] * fac[n - i] % mod * i % mod + mod) % mod;
  cout << res << endl;
}
```
::::
