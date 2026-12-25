## Analysis

首先观察到题目中的一个关键性质：对于点 $(i,j)$，其所在行帐篷个数小于或等于 $2$，其所在列的帐篷个数也小于或等于 $2$，且其中最多只能有一个取等。所以一旦确定一对帐篷，其所在行和所在列可以一起确定为空，直接从方案中删去。

我们设 $dp_{i,j}$ 表示营地长 $i$ 宽 $j$ 时的合法方案数。下面考虑转移，我们从上一行转移到这一行来，那么我们这一行就有三种选择：

- 什么都不放
- 放单独的帐篷
- 放一对帐篷

分别讨论每种的答案：

- 第一种最简单，直接继承 $dp_{i-1,j}$ 的答案。

- 第二种有两种情况：
  - 我选的点与上面不组成一对，那么我想朝哪边朝哪边，想放在哪一列就放哪一列（放的那一列已经确定上面不能放数，所以供你选择的列数要减一），直接乘法原理即可：$dp_{i,j} \gets \binom{j}{1} \times 4 \times dp_{i-1,j-1}$
  - 我选的点要与上面组成一对，朝向确定，随便选列（减一的理由同上），还要随便选与上面哪一行的点组成一对（也要减一）：$dp_{i,j} \gets \binom{j}{1} \times \binom{i-1}{1} \times dp_{i-2,j-1}$
- 第三种，说明有两列是确定的，这两列也可以随便选，从这两列除外的列里转移就行了：$dp_{i,j} \gets \binom{j}{2} \times dp_{i-1,j-2}$

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <vector>

using ll = long long int;
const int MAXN = 3e3 + 10, mod = 1e9 + 7;

int n, m;
ll dp[MAXN][MAXN];

ll C (ll n, ll m) { // it seems that "m" must be less than 2..
    if (m == 1) return n;
    else if (m == 2) return n * (n - 1) / 2; // the answer cannot be greater than mod
}

int main () {
    std::cin >> n >> m;

    for (int i = 0; i <= m; i++)
        dp[0][i] = 1;
    for (int i = 0; i <= n; i++)
        dp[i][0] = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            dp[i][j] = dp[i - 1][j] + 
                    (C(j, 1) * 4 % mod * dp[i - 1][j - 1] % mod) + (i >= 2 ? C(j, 1) * C(i - 1, 1) % mod * dp[i - 2][j - 1] % mod : 0) +
                    (j >= 2 ? C(j, 2) * dp[i - 1][j - 2] % mod : 0);
            dp[i][j] %= mod;
        }
    }

    std::cout << ((dp[n][m] - 1) + mod) % mod;


    return 0;
}
```
