### 思路
依次考虑每一行。

每行的每个位置有两个状态：竖着摆的矩形的一部分和横着摆的矩形的一部分。由于 $N, M \le 11$，显然是状压的套路：$f _ {i, j}$ 表示 $i$ 行状态为 $j$ 的方案数。其中 $1 \le i \le N$，$0 \le j \le 2 ^ M$。$j$ 是一个二进制串，位置为 $1$ 表示该位置是一个竖着的 $1 \times 2$ 矩形的上半部分（只表示上半部分的原因是为了好区分是否与上面的矩形相连），$0$ 表示其它状态。

进行转移时，对于每一行枚举状态 $j$ 和上一行状态 $k$。能从 $k$ 转移到 $j$ 当且仅当满足以下两个条件：
- $j \operatorname {bitand} k = 0$，$\operatorname {bitand}$ 表示按位与（C++ 中的 `&` 或 `bitand`）。这是为了保证竖着的矩形相连，即 $1$ 下面必须填 $0$。
- 设字符串 $s$ 为 $j \operatorname {bitor} k$ 的结果转换为二进制，$\operatorname {bitor}$ 表示按位或（C++ 中的 `|` 或 `bitor`），则 $s$ 中的每一段连续的 $0$ 的个数必为偶数。这是为了保证每一个表示横着的 $1 \times 2$ 矩形的左半部分的 $0$ 右边都是 $0$。（即没有只有一半的横矩形）

为了保证速度，我们可以预处理出包含所有满足每一段连续的 $0$ 的个数为偶数的字符串的集合，判断是否在集合内即可。
### 代码

```cpp
#include <bits/stdc++.h>

#define reg register

typedef long long ll;
int n, m;
ll dp[12][1 << 11];
bool s[1 << 11], odd, cnt;

void init(int m)
{
    for (reg int i = 0; i < (1 << m); ++i)
    {
        odd = cnt = 0;
        for (reg int j = 0; j < m; ++j)
            if ((i >> j) & 1)
            {
                odd |= cnt;
                cnt = 0;
            }
            else
                cnt xor_eq 1;
        s[i] = not (odd | cnt);
    }
}

signed main()
{
    while (scanf("%d%d", &n, &m) and n)
    {
        init(m);
        memset(dp, 0, sizeof dp);
        dp[0][0] = 1;
        for (reg int i = 1; i <= n; ++i)
            for (reg int j = 0; j < (1 << m); ++j)
                for (reg int k = 0; k < (1 << m); ++k)
                    if (not (j & k) and s[j | k])
                        dp[i][j] += dp[i - 1][k];
        printf("%lld\n", dp[n][0]);
    }
    return 0;
}
```
