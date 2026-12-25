首先不难将题意转化为：有一个 $n\times m$ 的矩阵 $c_{i,j}=[x_i<y_j]$，从 $(1,1)$ 开始，你每次可以往右、下或右下走一步，且只能经过 $c_{i,j}=1$ 的格子，问是否能走到 $(n,m)$。

**注意到** $(1,1)$ 不能够走到 $(n,m)$ 当且仅当出现以下四种情况之一：

- 存在 $i$，使得对所有 $j$，有 $c_{i,j}=0$（即 $\max(x_i)\ge\max(y_j)$）；
- 存在 $j$，使得对所有 $i$，有 $c_{i,j}=0$（即 $\min(x_i)\ge\min(y_j)$）；
- 存在 $i,j$，使得对所有 $k\le j$，有 $c_{i,k}=0$，且对所有 $u\le i$，有 $c_{u,j}=0$（即存在 $i,j$，使得 $x_i\ge\max\limits_{k\le j}(y_k)$，且 $\min\limits_{u\le i}(x_u)\ge y_j$）；
- 存在 $i,j$，使得对所有 $k\ge j$，有 $c_{i,k}=0$，且对所有 $u\ge i$，有 $c_{u,j}=0$（即存在 $i,j$，使得 $x_i\ge\max\limits_{k\ge j}(y_k)$，且 $\min\limits_{u\ge i}(x_u)\ge y_j$）；

证明：若前两种情况都未出现，那么必然存在一行全为 $1$（否则条件 $1$ 会被满足）且存在一列全为 $1$（否则条件 $2$ 会被满足），设这一行和这一列的交点为 $(r,c)$，那么我们只需要证明 $(1,1)$ 能走到 $(r,c)$ 且 $(r,c)$ 能走到 $(n,m)$，不失一般性，以下只考虑如何从 $(1,1)$ 走到 $(r,c)$。

若 $(r,c)=(1,1)$，那么显然得证。否则必然存在一行 $r'$ 与一列 $c'$，使得对所有 $k\le c'$ 都有 $c_{r',k}=1$ 且对所有 $k\le r'$ 都有 $c_{k,c'}=1$（否则条件 $3$ 会被满足），则我们只需证明 $(1,1)$ 能够走到 $(r',c')$ 且 $(r',c')$ 能够走到 $(r,c)$，这可以通过归纳证明，于是该结论得证。

前两种情况不难维护，对于第三种情况，注意到如果存在 $i$，那么必然存在在 $x_i$ 的前缀最大值上的 $i$，于是 $x_i$ 变得单调递增，因此 $j$ 也变得单调不降，维护合法的 $j$ 的前缀最小值即可。第四种情况可以类似地处理。

时间复杂度 $\mathcal{O}(q(n+m))$。

```cpp
#include <algorithm>
#include <iostream>

using namespace std;

const int kN = 5e5 + 1;

int cid, n, m, q, a[kN], b[kN], _a[kN], _b[kN];

bool S() {
  if (a[1] == b[1]) {
    return 0;
  }
  int *x, *y, n, m;
  if (a[1] < b[1]) {
    x = a, y = b;
    n = ::n, m = ::m;
  } else {
    x = b, y = a;
    n = ::m, m = ::n;
  }
  if (*max_element(x + 1, x + n + 1) >= *max_element(y + 1, y + m + 1) || *min_element(x + 1, x + n + 1) >= *min_element(y + 1, y + m + 1)) {
    return 0;
  }
  for (int i = 1, mx = -1, mn = 1e9, j = 1, p = 1; i <= n; ++i) {
    mn = min(mn, x[i]);
    if (x[i] <= mx) {
      continue;
    }
    mx = x[i];
    for (; j <= m && y[j] <= x[i]; ++j) {
    }
    for (; p < j && mn < y[p]; ++p) {
    }
    if (p < j) {
      return 0;
    }
  }
  for (int i = n, mx = -1, mn = 1e9, j = m, p = m; i >= 1; --i) {
    mn = min(mn, x[i]);
    if (x[i] <= mx) {
      continue;
    }
    mx = x[i];
    for (; j >= 1 && y[j] <= x[i]; --j) {
    }
    for (; p > j && mn < y[p]; --p) {
    }
    if (p > j) {
      return 0;
    }
  }
  return 1;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> cid >> n >> m >> q;
  for (int i = 1; i <= n; ++i) {
    cin >> _a[i];
  }
  for (int i = 1; i <= m; ++i) {
    cin >> _b[i];
  }
  copy_n(_a + 1, n, a + 1);
  copy_n(_b + 1, m, b + 1);
  cout << S();
  for (int kx, ky; q--;) {
    copy_n(_a + 1, n, a + 1);
    copy_n(_b + 1, m, b + 1);
    cin >> kx >> ky;
    for (int p; kx--;) {
      cin >> p >> a[p];
    }
    for (int p; ky--;) {
      cin >> p >> b[p];
    }
    cout << S();
  }
  return 0;
}
```
