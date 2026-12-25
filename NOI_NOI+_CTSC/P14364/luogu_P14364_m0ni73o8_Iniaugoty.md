睡了一场。出来会了。火大。

我 ARC207A 的做法直接搬过来就是对的，怎么没意识到。没救了。

显然能设出 $f_{i,j,k}$ 表示考虑前 $i$ 个人，有 $j$ 个人寄了或者摆了，$k$ 不知道是什么。

显然 $j$ 不下降。你发现，若 $s_i = 1$，如果在 $p_i$ 的位置填上 $x$ 会使 $x$ 摆掉，则在任何一个之后的位置填上 $x$，$x$ 都会摆掉；如果在 $p_i$ 的位置填上 $x$ 不会使 $x$ 摆掉，则在任何一个之前的 $s$ 为 $1$ 的位置填上 $x$，$x$ 都不会摆掉。

那么直接套用 ARC207A 的做法。

钦定前面有 $k$ 个空位 $x$ 需要满足 $c_{p_x} > j$，贡献延后计算；同时剩下填过的位置 $y$ 都满足 $c_{p_y} \le j$。

记 $a_i = \sum_{j=1}^n [c_j = i]$，$t_i = \sum_{j=1}^n [c_j \le i]$。

考虑从 $f_{i,j,k}$ 到 $f_{i+1,?,?}$ 的转移，讨论 $s_{i+1}$ 的取值，

- 对于 $s_{i+1} = 1$，我们可以放 $\le j$ 的数，$j$ 会增加；也可以钦定这里是一个 $> j$ 的数，留到后面再填。

  - 对于前者，同时还需要枚举 $l \in [0, a_{j+1}]$，即在前面预留下来的 $k$ 个空位中选择 $l$ 个，填上 $c$ 值恰为 $j+1$ 的数。

    - $f_{i+1,j+1,k-l} \gets f_{i, j, k} \times (t_j - i + k) \times \binom{k} l \times \binom{a_{j+1}}{l} \times l!$

  - 对于后者，我们把贡献预留到后面了，不会有什么系数。
 
    - $f_{i+1,j,k+1} \gets f_{i,j,k}$

- 对于 $s_{i+1} = 0$，无论如何 $j$ 都会增加。

  - 先用 $j+1$ 填上前面的空位，再填上一个 $\le j+1$ 的数。

    - $f_{i+1,j+1,k-l} \gets f_{i, j, k} \times (t_{j+1} - i + k - l) \times \binom{k} l \times \binom{a_{j+1}}{l} \times l!$

  - 先用 $j+1$ 填上前面的空位，再钦定这是一个新的空位。

    - $f_{i+1,j+1,k-l+1} \gets f_{i, j, k} \times \binom{k} l \times \binom{a_{j+1}}{l} \times l!$

最后 $\sum_{j=0}^{n-m} f_{n, j, n - t_j} \times (n - t_j)!$ 是答案。

由于 $\sum a_i = n$，所以复杂度是正确的 $O(n^3)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
using i64 = long long;
using i128 = __int128;
using u32 = unsigned int;
using u64 = unsigned long long;
using arr = array<int, 2>;
using vec = vector<int>;
const int N = 505;
const int P = 998244353;

void chk(int &x, int y) { x += y; if (x >= P) x -= P; }

int n, m, c[N]; char s[N];
int a[N], t[N], fc[N], cb[N][N], f[N][N][N], ans;

int main() {
  freopen("employ.in", "r", stdin);
  freopen("employ.out", "w", stdout);
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n >> m;
  F(i, 1, n) cin >> s[i];
  F(i, 1, n) cin >> c[i];
  fc[0] = 1; F(i, 0, n) cb[i][0] = 1;
  F(i, 1, n) fc[i] = 1ll * fc[i - 1] * i % P;
  F(i, 1, n) F(j, 1, i)
    chk(cb[i][j] = cb[i - 1][j - 1], cb[i - 1][j]);
  F(i, 1, n) ++a[c[i]];
  t[0] = a[0]; F(i, 1, n) t[i] = t[i - 1] + a[i];
  f[0][0][0] = 1;
  F(i, 0, n - 1) F(j, 0, i) F(k, 0, i)
    if (s[i + 1] == '1') {
      F(l, 0, a[j + 1])
        if (l <= k && i - k < t[j])
          chk(f[i + 1][j + 1][k - l], 1ll * f[i][j][k] * (t[j] - i + k) % P * cb[k][l] % P * cb[a[j + 1]][l] % P * fc[l] % P);
      chk(f[i + 1][j][k + 1], f[i][j][k]);
    }
    else {
      F(l, 0, a[j + 1]) {
        if (l <= k && i - k + l < t[j + 1])
          chk(f[i + 1][j + 1][k - l], 1ll * f[i][j][k] * (t[j + 1] - i + k - l) % P * cb[k][l] % P * cb[a[j + 1]][l] % P * fc[l] % P);
        if (l <= k)
          chk(f[i + 1][j + 1][k - l + 1], 1ll * f[i][j][k] * cb[k][l] % P * cb[a[j + 1]][l] % P * fc[l] % P);
      }
    }
  F(j, 0, n - m) chk(ans, 1ll * f[n][j][n - t[j]] * fc[n - t[j]] % P);
  cout << ans << "\n";
  return 0;
}
```
:::
