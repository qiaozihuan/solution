### [P17387 [PacNW 2025] Pair-Linked Mokepon](https://www.luogu.com.cn/problem/P17387)


### 解题思路

令 $n = n_A$，$m=n_B$ 以方便叙述。

既然是计算方案数，那么可以考虑 dp。

设 $dp_{i,j}$ 表示当前游戏 A 处于 $i$ 站点、游戏 B 处于 $j$ 站点时的方案数。

很显然 $dp_{i,j}$ 只能由 $dp_{i-1,j}$ 和 $dp_{i,j-1}$ 转移而来，由于在到 $i$ 站点时必须已经拿到属于该局、编号为 $i$ 的道具，而只有 $i+j-1$ 个空位可以获取，同理在到 $j$ 站点时必须已经拿到属于该局、编号为 $j$ 的道具，而只有 $i+j-1$ 个空位可以获取，那么可以初步列出转移方程：

$$
dp_{i,j} = (dp_{i-1,j}+dp_{i,j-1}) \times (i+j-1)-\dots
$$
明显这里会重复计算，由于 A，B 需要的两个道具互相独立，因此只考虑这两个道具重复的方案数为 $(i+j-2)^2$，其余的方案数为 $dp_{i-1,j-1}$，相乘即可。

那么最终的转移就是：

$$
dp_{i,j}=(dp_{i-1,j}+dp_{i,j-1}) \times (i+j-1)-dp_{i-1,j-1} \times(i+j-2)^2
$$

时间复杂度 $O(nm)$。


:::success[Code]

```cpp
# include <bits/stdc++.h>
using namespace std;
const int N = 3e3 + 10;
long long dp[N][N];
int main() {
    int n, m, p;
    scanf("%d%d%d", &n, &m, &p);
    dp[1][1] = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (i == 1 && j == 1) {
                continue;
            }
            dp[i][j] = ((dp[i - 1][j] + dp[i][j - 1]) * (i + j - 1) % p - dp[i - 1][j - 1] * (i + j - 2) * (i + j - 2) % p + p) % p;
        }
    }
    printf("%lld", dp[n][m]);
    return 0;
}
```

:::
