:::info[题外话]
这是我们模拟赛的 T3，令人惊喜的是，我虽然 T1 没过但是场切 T3 了，看到题解区没有和我相似的解法，于是来写一下题解。
:::

### 解法 1

直接暴力枚举每一个 ```1``` 位置是开启还是关闭。

时间复杂度：约为 $O(2^{r\times c})$。


### 解法 2

由于 $r \times c \le 400$，易得 $\min(r, c) \le 20$，考虑进行状压 dp。

设 $ma[i][S],dp[i][S]$ 分别表示当第 $i$ 行的状态为 $S$ 时，所能得到的最大数量和方案数。

枚举上一行的状态 $T$，判断是否合法再进行转移。

时间复杂度：$O(r 4^c)$（默认 $c$ 为较小值）。

### 解法 3

考虑对解法 2 进行优化。

我们发现，解法 2 的瓶颈在于转移时枚举了过多有相邻开启服务器的状态。

我们可以在一开始先把没有相邻开启服务器的状态枚举出来，这样可以大大的减少转移的复杂度。

时间复杂度：预处理的时间复杂度为 $2^c$，而筛出来的合法状态约为 $\varphi ^ c$，所以总时间复杂度为 $O(2 ^c + n \varphi ^ {2c})$。

### 解法 4

对解法 3 继续进行优化。

我们可以预处理出来对于每个 $S$ 对应的合法的 $T$，这样转移的时间复杂度就进一步减少了。

时间复杂度：预处理的时间复杂度为 $2^c + \varphi ^ {2c}$，而转移的时间复杂度大约为 $(1 + \sqrt{2}) ^ c$，所以总时间复杂度为 $O(2 ^ c + \varphi ^ {2c} + n(1 + \sqrt{2}) ^ c)$。

code:

```cpp line-numbers
#include <bits/stdc++.h>
#define ll long long
#define check(x) (((x << 1) & x) | ((x >> 1) & x))
using namespace std;
const int mod = 998244353;
vector<int> v[1500001], hf;
ll n, m, b[1001], k[1001], dp[2][1500001], ans, ma[2][1500001], mans, g;
char c;
int main()
{
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    if (m > n) // 如果 m > n 则进行翻转输入
    {
        swap(m, n);
        for (int j = 0; j < m; ++j)
        {
            for (int i = 1; i <= n; ++i)
            {
                cin >> c;
                if (c - '0')
                    k[i] |= 1 << j; // 统计可能为 1 的位置
                if (c == '2')
                    b[i] |= 1 << j, g++; // 统计必须为 1 的位置
            }
        }
    }
    else
    {
        for (int i = 1; i <= n; ++i)
        {
            for (int j = 0; j < m; ++j)
            {
                cin >> c;
                if (c - '0')
                    k[i] |= 1 << j;
                if (c == '2')
                    b[i] |= 1 << j, g++;
            }
        }
    }
    for (int i = 0; i < (1 << m); ++i) // 预处理合法状态
    {
        if (!check(i))
        {
            hf.push_back(i);
        }
    }
    for (int i : hf) // 预处理合法转移
    {
        for (int j : hf)
        {
            if (!(i & j))
            {
                v[i].push_back(j);
            }
        }
    }
    dp[0][0] = 1;
    for (int d = 1; d <= n; ++d) // 进行状压 dp
    {
        for (int i : hf)
        {
            dp[d & 1][i] = 0, ma[d & 1][i] = 0; // 由于直接开满会 MLE，所以需要进行滚动数组
            if ((i & b[d]) != b[d] || (i & k[d]) != i)
            {
                continue;
            }
            ll w = __builtin_popcount(i);
            for (int j : v[i]) // 转移
            {
                ma[d & 1][i] = max(ma[d & 1][i], ma[(d + 1) & 1][j] + w);
            }
            for (int j : v[i])
            {
                if (ma[d & 1][i] != ma[(d + 1) & 1][j] + w)
                    continue;
                dp[d & 1][i] += dp[(d + 1) & 1][j];
                dp[d & 1][i] %= mod;
            }
        }
    }
    for (int i : hf) // 统计答案
    {
        mans = max(mans, ma[n & 1][i]);
    }
    for (int i : hf)
    {
        if (mans != ma[n & 1][i])
            continue;
        ans += dp[n & 1][i];
        ans %= mod;
    }
    cout << mans - g << " " << ans;
    return 0;
}
```

这可能是本题思路最简单的题解了。
