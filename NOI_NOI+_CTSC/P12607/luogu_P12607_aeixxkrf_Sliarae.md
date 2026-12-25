考虑一条长度为 $d$ 的链，它的权值如何计算，对于一个距离链底端为 $i(0 \le i < d)$ 的点，它对苹果数会产生 $(3^0 + 3^1 + \ldots + 3^d) a_i$ 的贡献，其中 $a_i = 0/1/2$，表示这个结点在兄弟中的 rank。

$3^0 + 3^1 + \ldots + 3^d$ 不好直接计算，考虑把一个三进制数的所有数位从低到高拍成一个序列，那么 $i$ 的贡献就是前缀 $[1, i + 1]$ 加 $a_i$。任意长度为 $d$ 的链的苹果数可以表示为，对所有长度为 $1 \sim d$ 的前缀 $+0/1/2$，最终得到的三进制数。

于是开始 dp，设 $f_{i, j, k}$ 表示考虑完前 $i$ 位，钦定 $i + 1 \sim d$ 这些还需要加 $j$，且第 $i$ 位会对第 $i + 1$ 位产生 $k$ 的进位，的方案数。转移是 $O(1)$ 的，这样可以得到一个 $O(n^3)$ 的做法。

去感受，去猜测，去相信。我们相信对于一个 $j$，合法的 $k$ 的数量是 $O(1)$ 的，于是维护 $l_{i, j}$ 和 $r_{i, j}$ 表示仅当 $k \in [l_{i, j}, r_{i, j}]$ 时，$f_{i, j, k}$ 的值不为 $0$，只需对这一部分转移。时间复杂度 $O(n^2)$。

```cpp
#include <iostream>
#include <vector>

using namespace std;

const int kN = 2e3 + 5;
const int kM = 4e3 + 5;
const int Mod = 1e9 + 7;

int n;
int a[kN], l[kN][kM], r[kN][kM];

inline bool Match (const int &x, const int &y) {
  return x == y || x == 3 || y == 3;
} 

int main () {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n;
  for (int i = n; i; --i) {
    char c;
    cin >> c;
    a[i] = (c == '?' ? 3 : c - '0');
  }
  static int f[kM][kM];
  for (int j = 0; j <= n * 2; ++j) {
    f[j][0] = 1, l[0][j] = r[0][j] = 0; 
  }
  int ans = 0;  
  for (int i = 1; i <= n; ++i) {
    static int g[kM][kM];
    for (int j = 0; j <= (n - i + 1) * 2; ++j) {
      for (int k = 0; k <= r[i - 1][j] - l[i - 1][j]; ++k) {
        g[j][k] = f[j][k];
      }
    }
    for (int j = 0; j <= (n - i) * 2; ++j) {
      l[i][j] = n * 2 + 1, r[i][j] = -1;
    }
    for (int j = 0; j <= (n - i + 1) * 2; ++j) {
      for (int k = l[i - 1][j]; k <= r[i - 1][j]; ++k) {
        for (int v = 0; v <= min(j, 2); ++v) {
          int _j = j - v, _k = (j + k) / 3;
          l[i][_j] = min(l[i][_j], _k);
          r[i][_j] = max(r[i][_j], _k);
        }
      }
    }
    for (int j = 0; j <= (n - i) * 2; ++j) {
      for (int k = 0; k <= r[i][j] - l[i][j]; ++k) {
        f[j][k] = 0;
      }
    }
    for (int j = 0; j <= (n - i + 1) * 2; ++j) {
      for (int k = l[i - 1][j]; k <= r[i - 1][j]; ++k) {
        int val = g[j][k - l[i - 1][j]];
        for (int v = 0; v <= min(j, 2); ++v) {
          if (!val || !Match((j + k) % 3, a[i])) continue;
          int _j = j - v, _k = (j + k) / 3;
          f[_j][_k - l[i][_j]] = (f[_j][_k - l[i][_j]] + val) % Mod;
        }
      }
    }
  }
  if (l[n][0] != 0) return cout << 0 << '\n', 0; 
  cout << f[0][0] << '\n';
  return 0; 
}
```
