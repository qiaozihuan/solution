## Solution

注意到 $n$ 最大只有 $18$，考虑状压 DP。

观察到对于一个 $L_i$，如果 $R_i$ 没有被覆盖，那么对于 $j > i$ 的 $L_i$，是根本覆盖不了 $R_i$ 的。

这启发我们在 DP 过程中处理到 $L_i$ 时保证 $R_i$ 被覆盖。

令 $f_{i, S, T}$ 表示当前考虑到左部点 $L_i$，左部点的选择状态是 $S$，右部点的选择状态是 $T$。

但如果这样直接 DP 空间都是 $n \times 4^n$ 级别了，直接爆炸。

回顾一下我们观察到的性质：考虑到左部点 $L_i$ 时，后面的 $L_{i + 1}, L_{i + 2}, \cdots, L_n$ 是不重要的，且我们已经保证 $R_1, R_2, \cdots, R_n$ 已经被覆盖。

也就是说，真正需要考虑的是 $L_1, L_2, \cdots, L_i$ 和 $R_{i + 1}, R_{i + 2}, \cdots, R_n$ 的选择状态！

两种状态的点数的和是 $n$，这表明我们完全可以把 $S, T$ 压缩到一个状态。

不妨令 $f_{i, S}$ 表示当前考虑到左部点 $L_i$，$L_1, L_2, \cdots, L_i$ 和 $R_{i + 1}, R_{i + 2}, \cdots, R_n$ 的选择状态是 $S$（其中低 $i$ 位是 $L$ 的，高 $n - i$ 位是 $R$ 的）。

那么对于一个 $L_i$，显然可以选或不选。

如果 $L_i$ 选就需要算上被覆盖的右部点的选择状态和代价。由于左部点的度数最大只有 $3$，这一些可以直接预处理。

对于一个新的右部点状态 $\text{nxtr}$，如果 $\text{nxtr}\ \&\ 1 = 1$，那么就表明 $R_i$ 保证被覆盖，就可以进行转移。

注意如果选择 $L_i$，就必须要保证不选择 $A_{i, j} = 1$ 的 $L_j$，这个也可以预处理一个 $L_j$ 的集合，如果左部点状态与此集合有重合就不能选择 $L_i$。

答案即为 $\displaystyle \min_{S \in [0, 2^n)} f_{n, i}$。

具体的代码里有注释，这里就不过多叙述了。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 19;

int n, val[kMaxN], edge[kMaxN][kMaxN], sta[kMaxN][kMaxN], cost[kMaxN][kMaxN], cnt[kMaxN], tot[kMaxN], forbid[kMaxN], f[kMaxN][(1 << kMaxN) + 10], ans;
char g[kMaxN][kMaxN], a[kMaxN][kMaxN];

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int t;
  for (cin >> t; t; -- t) {
    cin >> n;
    for (int i = 0; i < n; ++ i) {
      for (int j = 0; j < n; ++ j) {
        cin >> g[i][j];
      }
    }
    for (int i = 0; i < n; ++ i) {
      for (int j = 0; j < n; ++ j) {
        cin >> a[i][j];
      }
    }
    for (int i = 0; i < n; ++ i) {
      cin >> val[i];
    }
    for (int i = 0; i < n; ++ i) { // 预处理部分
      cnt[i] = tot[i] = forbid[i] = 0;
      for (int j = 0; j < n; ++ j) {
        if (g[i][j] - '0') {
          edge[i][cnt[i] ++] = j; // 存储左部点和右部点之间的边
        }
      }
      for (int msk = 1, st, co; msk < (1 << cnt[i]); ++ msk) { // 枚举 L[i] 选边状态
        st = 0, co = 1;
        for (int j = 0; j < cnt[i]; ++ j) { 
          if ((msk >> j) & 1) {
            st |= (1 << (edge[i][j] - i)), co *= val[i];
          }
        }
        sta[i][tot[i]] = st, cost[i][tot[i] ++] = co;
      }
      for (int j = 0; j < i; ++ j) {
        if (a[i][j] - '0') {
          forbid[i] |= (1 << j);
        }
      }
    }
    for (int i = 0; i < (1 << n); ++ i) {
      f[0][i] = 1e9;
    }
    f[0][0] = 0;
    for (int i = 0; i < n; ++ i) {
      for (int j = 0; j < (1 << n); ++ j) {
        f[i + 1][j] = 1e9;
      }
      for (int j = 0, stl, str, nxtst; j < (1 << n); ++ j) {
        if (f[i][j] == 1e9) {
          continue;
        }
        stl = j & ((1 << i) - 1), str = (j >> i); // 左部点、右部点的选择状态
        if (str & 1) { // 如果 R[i] 被覆盖
          nxtst = stl | ((str >> 1) << (i + 1)); // 左部点没有选择 L[i]，保持不变；右部点先删掉 R[i] 的状态，再左移 (i + 1) 来归位
          f[i + 1][nxtst] = min(f[i + 1][nxtst], f[i][j]);
        }
        if (!(stl & forbid[i])) {
          for (int k = 0; k < tot[i]; ++ k) { // 枚举左部点 L[i] 共 tot[i] 种非空选边集合
            if (!((str | sta[i][k]) & 1)) {
              continue;
            }
            nxtst = (stl | (1 << i)) | (((str | sta[i][k]) >> 1) << (i + 1)); // 左部点的状态算上 L[i]；右部点先算上当前 L[i] 选边情况下被覆盖的点的状态
            f[i + 1][nxtst] = min(f[i + 1][nxtst], f[i][j] + cost[i][k]);
          }
        }
      }
    }
    ans = 1e9;
    for (int i = 0; i < (1 << n); ++ i) {
      ans = min(ans, f[n][i]);
    }
    cout << (ans == 1e9? -1 : ans) << '\n';
  }
  return 0; 
}
```
