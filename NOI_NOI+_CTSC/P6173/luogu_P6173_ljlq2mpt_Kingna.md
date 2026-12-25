先考虑非环状的。满足四边形不等式，可以做到 $O(nk\log n)$，具体操作使用决策单调性分治优化。

再考虑环状的。其实就是将序列循环位移 $n$ 遍，分别进行非环状的 dp 即可。总复杂度 $O(n^2k\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long

const int N = 1005;

int n, k, a[N], b[N], tot, suma[N], sumb[N], f[10][N], res = 2e18;

int calc(int l, int r) {
  return (sumb[r] - sumb[l]) - (suma[r] - suma[l]) * l;
}

void solve(int k, int l, int r, int L, int R) {
  if (l > r) return;
  int mid = (l + r) >> 1, pos = 0;
  f[k][mid] = 2e18;
  _for(i, L, min(mid, R)) {
    if (f[k - 1][i - 1] + calc(i, mid) < f[k][mid]) {
      f[k][mid] = f[k - 1][i - 1] + calc(i, mid);
      pos = i;
    }
  }
  solve(k, l, mid - 1, L, pos);
  solve(k, mid + 1, r, pos, R);
}

signed main() {
  cin >> n >> k;
  _for(i, 1, n) cin >> a[i];
  _for(i, 1, n) {
    tot = 0;
    _for(j, i, n) b[++tot] = a[j];
    _for(j, 1, i - 1) b[++tot] = a[j];
    _for(j, 1, n) {
      suma[j] = suma[j - 1] + b[j];
      sumb[j] = sumb[j - 1] + b[j] * j;
    }
    memset(f, 0x3f, sizeof f);
    f[0][0] = 0;
    _for(j, 1, k) f[0][j] = 2e18;
    _for(j, 1, k) solve(j, 1, n, 1, n);
    res = min(res, f[k][n]);
  }
  cout << res << endl;
}
```
