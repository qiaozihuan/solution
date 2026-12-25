小清新构造题。

基本思路是，利用加法原理和乘法原理，构造出 $+$ 运算和 $\times$ 运算，然后把这个 $K$ **求**出来。

- $+$：即并联，方案数为并联的几部分之和。

- $\times$：即串联，方案数为串联的几部分之积。

不难想到二进制分解，但似乎会爆到 $120$。

那就进行十进制分解。

注意到，下图

```
....
....
....
```

即 $4 \times 3$ 全部空白，方案数恰为 $10$。

注意到，下图

```
...(省略若干个 .).
...(省略若干个 .).
```

即 $2$ 行 $n$ 列的空白，方案数恰为 $n$。

那么思路很明确。先从左上角分出来两部分，一部分造一个 $10$，一部分造一个 $K \bmod 10$，（不过当 $10 | k$ 时这一部分显然不需要），再从 $10$ 的那一部分往右下递归下去造一个 $\lfloor \frac K {10} \rfloor$，这样就得到了 $10 \lfloor \frac K {10} \rfloor + (K \bmod 10) = K$。

例如，当 $K = 345$ 时，造出这样的（行列不同是因为中间省略了几行多余的）：

```
..............
....#####.....
....#########.
###...........
###....###....
###....######.
######........
###########...
```

这样构造最多只需要 $50 + eps$ 行和 $60 + eps$ 列。

代码容易实现，有一点特判。

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for(int i = (a); i <= (b); ++i)
#define dF(i, a, b) for(int i = (a); i >= (b); --i)

using namespace std;
typedef long long LL;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef pair<int, LL> pii;

int n; LL k, f[105][105]; char s[105][105];

int main() {
  // freopen("zyq.in", "r", stdin);
  // freopen("zyq.out", "w", stdout);
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> k, n = 100;
  F(i, 1, n) F(j, 1, n) s[i][j] = '#';
  F(i, 1, n) s[i][n] = '.';
  int x = 1, y = 1;
  while (k >= 10) {
    int w = k % 10; k /= 10;
    F(i, x, x + 2) F(j, y, y + 3) s[i][j] = '.';
    if (w > 0) {
      F(j, y, n) s[x][j] = '.';
      F(j, n - w + 1, n) s[x + 1][j] = '.';
    }
    s[x + 3][y + 3] = '.', x += 3, y += 3;
  }
  if (k > 0) {
    F(i, x, n - 1) s[i][y] = '.';
    F(j, y, n) s[n - 1][j] = '.';
    F(j, n - k + 1, n) s[n][j] = '.';
  }
  cout << n << "\n";
  F(i, 1, n) {
    F(j, 1, n) cout << s[i][j];
    cout << "\n";
  }
  // F(i, 1, n) F(j, 1, n) if (s[i][j] == '.')
  //   if (i == 1 && j == 1) f[i][j] = 1;
  //   else f[i][j] = f[i - 1][j] + f[i][j - 1];
  // cout << f[n][n] << "\n";
  return 0;
}
```
