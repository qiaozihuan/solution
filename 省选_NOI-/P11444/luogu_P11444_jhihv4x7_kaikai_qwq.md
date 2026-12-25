### 思路

考虑区间 DP。

令 $dp_{i, j}$ 表示删除 $[i, j]$ 的最多分数。

最后做一遍简单的 DP 即可求出答案，令 $f_i$ 表示删完 $[1, i]$ 的最多分数：

$$
f_i = \max(f_{i - 1}, \max_{j = 1}^i f_{j - 1} + dp_{j, i})
$$

考虑 $dp$ 怎么转移。

若 $X_{\min}\ge 1$，则初始值 $dp_{i, i} = 1$。

考虑转移，有三种情况：

- 全部删除：若 $[i, j]$ 都相等且 $X_{\min}\le j - i + 1\le X_{\max}$，则 $dp_{i, j} = (j - i +1)^2$。

- 分成两段删除：
  $$
  dp_{i, j} = \max_{i\le k < j} dp_{i, k} + dp_{k + 1, j}
  $$
- 删完中间一个区间后，剩余相同的一起删：
  $$
  dp_{i, j} = \max_{i + 1\le s\le t\le j - 1} dp_{s, t} + [(s - i) + (j - t)]^2
  $$
- 其中 $[i, s - 1]$ 与 $[t + 1, j]$ 均相同，且 $X_{\min}\le (s - i) + (j - t)\le X_{\max}$。

### 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 110;
int n, a[MAXN];
int dp[MAXN][MAXN], f[MAXN];
int xl, xr;
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    cin >> xl >> xr;
    memset(dp, -0x3f, sizeof(dp));
    for (int i = 1; i <= n; i++)
        if (xl <= 1 && 1 <= xr) dp[i][i] = 1;
    for (int len = 2; len <= n; len++) {
        for (int i = 1; i + len - 1 <= n; i++) {
            int j = i + len - 1;
            for (int k = i; k < j; k++) dp[i][j] = max(dp[i][j], dp[i][k] + dp[k + 1][j]);
            bool flg = 1;
            for (int k = i; k <= j; k++) 
                if (a[k] != a[i]) flg = 0;
            if (flg && xl <= len && len <= xr) dp[i][j] = max(dp[i][j], len * len);
            if (a[i] == a[j]) {
                for (int s = i + 1; s < j; s++) {
                    if (a[s - 1] != a[i]) break;
                    for (int t = j - 1; t >= s; t--) {
                        if (a[t + 1] != a[j]) break;
                        int Len = s - i + j - t;
                        if (Len >= xl && Len <= xr) dp[i][j] = max(dp[i][j], dp[s][t] + Len * Len);
                    }
                }
            }
        }
    }
    for (int i = 1; i <= n; i++) {
        f[i] = f[i - 1];
        for (int j = 1; j <= i; j++) f[i] = max(f[i], f[j - 1] + dp[j][i]);
    }
    cout << f[n];
    return 0;
}
```
