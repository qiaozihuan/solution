~~大哥，能简单一点吗？~~

------------
## 警钟敲烂：
这道题在初始化 $dp$ 数组时千万不要傻不拉几地直接 memset 大法，因为那样会让你 TLE 好几个点，将 ```sizeof(dp)``` 改为 ```(sizeof dp[0]) * (n + 2)``` 就可以过了。

------------
## 题意（主要是我自己都看了半天）：
$n$ 个人按顺序排队，每个人有一个服务时间 $t$，忍耐度 $b$，允许排在他后面的 $b$ 个人进行插队~~真没素质~~。

第一个人的实际时间为 $0$，其他人的时间为 $t$ 异或前一个被服务的人的 $t$，问总服务时间的最小值。

------------
## 大致思路：
这道题不难看出是一道经典的状压 DP 题，由于状压 DP 的特征是一般运用在集合问题里，这道题由于问的是最小时间，就要**一种方案**，每一个方案就是一个集合，因此也不难想到状压 DP 上去。

我们定义 $dp[i][j][k]$ 是第 $i$ 个人，状态为 $j$（就是**状压 DP 的二进制序列转换为十进制的结果**），前一个服务的人为 $k$ 号人的最小值。这时，那些想要拿满分的同志们肯定会隐隐不安：啊？$n$ **可是小于等于 $1000$ 的呀**，这么开不直接 MLE 一片？！不慌，因为 $b_i$ 最大只有 $7$，所以 $j$ 只需要表示 $i$ 及后面 $7$ 个人的状态即可。但别高兴的太早，我们要注意一个点：前一个服务的人可能是 $i-8$ 到 $i+7$（前面第 $8$ 个人让前面 $1$ 至 $7$ 个人先服务）。

这一次，我们的下一步不再是直接推状态转移方程，而是要先预处理第一个人耗时为 $0$ 的饭~~不然一片 WA 你自己单独欣赏去吧~~。好，那我们进入下一步推转移方程了，吗？不不不，我们还要思考一个很重要的问题：**这种状态能否出现**？由于我们的限制条件是**一个人只能允许他身后的 $b_i$ 个人拿到饭**。所以在遍历**人进行服务的时候，我们要注意维护可以服务的范围。**

然而，我们很容易就会发现，对于一个状态，**不需要判断是否合理（有的人没被服务但是忍耐度之外的人被服务）**，因为我们在选择人进行服务的时候，一定会考虑到这一点。所以，只要 $dp$ 值不是 $inf$，就合理。 

同时，我们在做遍历可行位置这步预处理的时候，我们有可以发现一个剪枝：到了第 $i$ 个人的时候，假设有一个状态已经服务了 $i$ 时，可以不管了。因为当前继续的所有操作在 $i+1$ 时都会再次进行（说白了就是有人已经照顾到你了）。

最后，我们从第一个位置一直枚举到最后一个可行位置（之前已经被照顾到的位置我们已经在“遍历可行位置”这一步时已经处理完了），至于状态转移方程，笔者在这里不多赘述（说实话这也十分好推）。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
int T;
int n;
int t[1009], b[1009];
int dp[1009][330][22];
int maxb;
inline int id(int i, int idx)
{
    return i + maxb - idx;
}
int main()
{
    T = read();
    while (T--)
    {
        n = read();
        memset(dp, 0x3f, (sizeof dp[0]) * (n + 2));
        maxb = 0;
        for (int i = 1; i <= n; i++)
        {
            t[i] = read();
            b[i] = read();
            maxb = max(maxb, b[i]);
        }
        maxb++;
        maxb = min(maxb, n);
        int maxsta = (1 << maxb) - 1;
        int last = maxb - b[1];
        for (int i = maxb; i >= last; i--)
        {
            if (id(1, i) > n)
            {
                break;
            }
            dp[1][1 << i - 1][i] = 0;
            last = max(last, i - b[id(1, i)]);
        }
        for (int i = 1; i <= n; i++)
        {
            int cmp = (1 << maxb - b[i] - 1) - 1;
            for (int sta = 0; sta <= maxsta; sta++)
            {
                bool f = 0;
                for (int j = 2 * maxb; j >= 1; j--)
                {
                    if (dp[i][sta][j] < 0x3f3f3f3f)
                    {
                        f = 1;
                    }
                }
                if (!f)
                {
                    continue;
                }
                if (sta & (1 << maxb - 1))
                {
                    continue;
                }
                last = maxb - b[i];
                for (int j = maxb; j >= last; j--)
                {
                    if (id(i, j) > n)
                    {
                        break;
                    }
                    if (!(sta & (1 << j - 1)))
                    {
                        for (int k = 2 * maxb + 1; k >= 1; k--)
                        {
                            if (k > maxb || (sta & (1 << k - 1)))
                            {
                                dp[i][sta | (1 << j - 1)][j] = min(dp[i][sta | (1 << j - 1)][j], dp[i][sta][k] + (t[id(i, k)] ^ t[id(i, j)]));
                            }
                        }
                        last = max(last, j - b[id(i, j)]);
                    }
                }
            }
            for (int sta = 0; sta <= maxsta; sta++)
            {
                if (sta & (1 << maxb - 1))
                {
                    for (int j = 2 * maxb + 1; j >= 1; j--)
                    {
                        if (dp[i][sta][j] < 0x3f3f3f3f)
                        {
                            dp[i + 1][(sta << 1) & maxsta][j + 1] = min(dp[i + 1][(sta << 1) & maxsta][j + 1], dp[i][sta][j]);
                        }
                    }
                }
            }
        }
        int ans = 0x3f3f3f3f;
        for (int j = 2 * maxb + 1; j >= 1; j--)
        {
            ans = min(ans, dp[n][1 << maxb - 1][j]);
        }
        cout << ans << endl;
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/122266872)
