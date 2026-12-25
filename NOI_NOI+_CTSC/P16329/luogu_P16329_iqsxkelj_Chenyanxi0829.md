感觉并不需要用括号匹配理解。

$2^n$ 轮游戏相当于是每个人任选类型 $0$ 或 $1$，考虑 dp 的时候从前往后扫（题面其实并没有说编号为 $1$ 的人是在最左还是最右，于是假设从前往后是 $1\sim n$，类型为 $1$ 是往前走的），如果血量不确定就先枚举血量，考虑转移需要记些什么，血量总和显然是要记的，再记一下当前剩的血量就能知道类型为 $1$ 的人是否会消失，剩余血量的变化也是显然的。但是对于类型为 $0$ 的人，由于后面的还没考虑，并不好直接确定是否消失，于是就用恰好转钦定的经典套路，转化为如果钦定这个位置不会消失那么权值乘上 $p_i-1$，否则权值不变。考虑这样的话剩余血量该怎么变化，如果钦定不会消失，那后面能与这个人碰到的人的血量总和就不能超过 $a_i-1$，于是就额外记一个权值 0/1 的变量表示是否有这种限制，将剩余血量设置为 $a_i-1$，如果没有钦定，那么直接将剩余血量加上 $a_i$ 即可。这样直接做复杂度 $O(nm^3)$，空间直接开可能有点卡，不过显然可以滚动数组。

直接写并将枚举范围卡紧一点能过 70，考虑怎么优化，观察代码中的转移
::::info[代码]
```cpp
#include <bits/stdc++.h>
#define add(x, y) x += y, x >= mod && (x -= mod)

using namespace std;
using ll = long long;

const int kMaxN = 501, mod = 998244353;

int n, m, a[kMaxN], p[kMaxN], s, c, dp[2][kMaxN][kMaxN][2], T, ans, C;

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for (int i = 1; i <= n; i++) {
    cin >> a[i], s += a[i], C += !a[i];
  }
  for (int i = 1; i <= n; i++) {
    cin >> p[i];
  }
  dp[0][0][0][0] = 1;
  for (int i = 1; i <= n; i++) {
    if (a[i]) {
      for (int j = c; j <= m - s - C; j++) {
        for (int k = 0; k <= m; k++) {
          for (int l = 0; l < 2; l++) {
            T = dp[~i & 1][j][k][l], dp[~i & 1][j][k][l] = 0;
            !l | a[i] <= k && (dp[i & 1][j][k - min(k, a[i])][l] = (dp[i & 1][j][k - min(k, a[i])][l] + T * (a[i] > k ? p[i] : 1ll)) % mod);
            add(dp[i & 1][j][k + a[i]][l], T);
            dp[i & 1][j][a[i] - 1][1] = (dp[i & 1][j][a[i] - 1][1] + T * (p[i] - 1ll)) % mod;
          }
        }
      }
    } else {
      for (int j = c; j <= m - s - C; j++) {
        for (int k = 0; k <= m; k++) {
          for (int l = 0; l < 2; l++) {
            if (dp[~i & 1][j][k][l]) {
              T = dp[~i & 1][j][k][l], dp[~i & 1][j][k][l] = 0;
              for (int o = 1; o <= m - s - j - C + 1; o++) {
                !l | o <= k && (dp[i & 1][j + o][k - min(k, o)][l] = (dp[i & 1][j + o][k - min(k, o)][l] + T * (o > k ? p[i] : 1ll)) % mod);
                add(dp[i & 1][j + o][k + o][l], T);
                dp[i & 1][j + o][o - 1][1] = (dp[i & 1][j + o][o - 1][1] + T * (p[i] - 1ll)) % mod;
              }
            }
          }
        }
      }
      c++, C--;
    }
  }
  for (int k = 0; k <= m; k++) {
    for (int l = 0; l < 2; l++) {
      add(ans, dp[n & 1][m - s][k][l]);
    }
  }
  cout << ans;
  return 0;
}
```
::::
如果所有 $a$ 已经给定复杂度就是三方的，考虑 $a$ 没确定时，发现所有转移都形如在二维矩阵上给 $(x+z,y+z)$ 或 $(x+z,y-z)$ 或 $(x+z,y)$ 加上某个数（$x,y$ 固定，$z$ 是需要枚举的），这些显然都能直接用差分做，于是就做完了。
::::info[代码]
稍微有点细节，代码目前是次优解。
```cpp
#include <bits/stdc++.h>
#define add(x, y) x += y, x >= mod && (x -= mod)

using namespace std;
using ll = long long;

const int kMaxN = 501, mod = 998244353;

int n, m, a[kMaxN], p[kMaxN], s, c, dp[2][kMaxN][kMaxN][2], u[kMaxN][kMaxN][2], v[kMaxN][kMaxN][2], w[kMaxN][2], T, ans, C;

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for (int i = 1; i <= n; i++) {
    cin >> a[i], s += a[i], C += !a[i];
  }
  for (int i = 1; i <= n; i++) {
    cin >> p[i];
  }
  dp[0][0][0][0] = 1;
  for (int i = 1; i <= n; i++) {
    if (a[i]) {
      for (int j = c; j <= m - s - C; j++) {
        for (int k = 0; k <= m; k++) {
          for (int l = 0; l < 2; l++) {
            T = dp[~i & 1][j][k][l], dp[~i & 1][j][k][l] = 0;
            !l | a[i] <= k && (dp[i & 1][j][k - min(k, a[i])][l] = (dp[i & 1][j][k - min(k, a[i])][l] + T * (a[i] > k ? p[i] : 1ll)) % mod);
            add(dp[i & 1][j][k + a[i]][l], T);
            dp[i & 1][j][a[i] - 1][1] = (dp[i & 1][j][a[i] - 1][1] + T * (p[i] - 1ll)) % mod;
          }
        }
      }
    } else {
      for (int j = c; j <= m - s - C; j++) {
        for (int k = 0; k <= m; k++) {
          for (int l = 0; l < 2; l++) {
            if (dp[~i & 1][j][k][l]) {
              T = dp[~i & 1][j][k][l], dp[~i & 1][j][k][l] = 0;
              k && (add(v[j + 1][k - 1][l], T));
              if (!l && j + k + 1 <= m - s - C + 1) {
                w[j + k + 1][l] = (w[j + k + 1][l] + 1ll * T * p[i]) % mod;
              }
              add(u[j + 1][k + 1][l], T);
              u[j + 1][0][1] = (u[j + 1][0][1] + T * (p[i] - 1ll)) % mod;
            }
          }
        }
      }
      c++, C--;
      for (int j = c; j <= m - s - C; j++) {
        add(w[j][0], w[j - 1][0]), add(w[j][1], w[j - 1][1]);
        add(dp[i & 1][j][0][0], w[j][0]), add(dp[i & 1][j][0][1], w[j][1]);
        for (int k = 0; k <= m; k++) {
          for (int l = 0; l < 2; l++) {
            j && k && (add(u[j][k][l], u[j - 1][k - 1][l])), j&& k < m && (add(v[j][k][l], v[j - 1][k + 1][l]));
            add(dp[i & 1][j][k][l], u[j][k][l]), add(dp[i & 1][j][k][l], v[j][k][l]);
          }
        }
      }
      fill(w[0], w[m] + 2, 0), fill(u[c][0], u[m - s - C][m] + 2, 0), fill(v[c][0], v[m - s - C][m] + 2, 0);
    }
  }
  for (int k = 0; k <= m; k++) {
    for (int l = 0; l < 2; l++) {
      add(ans, dp[n & 1][m - s][k][l]);
    }
  }
  cout << ans;
  return 0;
}
```
::::
