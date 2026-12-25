~~这保镖干脆不雇得了。~~

------------
注：本题思路较为简单（真的！！！），所以笔者不会过多赘述证明以及原理，望周知！

------------
## 大致思路：
看到题目，首先想到可以用贪心做，将每个保镖对应一个亭子，但很显然，贪心只能过样例，因此，我们得想一想这道题 DP 怎么做。

我们首先先设计状态，我们设 $dp_{l,r}$ 表示区间 $l$ 到 $r$ 的答案，接着，我们定义一个数组 $ggg$，表示在每个位置安排保镖，那个保镖能看到的亭子有哪些。

数组安排好了，我们就来想一想 DP 策略是什么。根据我们不断枚举的结果，**显然 $r$ 位置一定有一个保镖**。同时不难观察到一个性质：拿区间 $[1,n]$ 来说，设其观察不到的某个区间为 $[ll,rr]$，那么 $rr$ 与 $rr$ 加 $1$ 一定有一个保镖，而且每段区间的贡献都是独立的。这一段的数据就可以先预处理出来，同时将结果储存到 $ggg$ 数组里面，还要设置一个中转量 $poss$，表示目前遍历到了那个亭子。然后直接枚举 $r$，不断把 $l$ 往左移动更新答案，这样可以保证更新的时候中间的区间都计算过，可以直接前缀和优化。

之后，就是用 DP 的转移方程将每个亭子安排保镖或者不安排保镖的情况计算代价，这段笔者就不细讲，具体看代码。

不要忘记个事：数组能开多大开多大！！！不要吝惜！！！

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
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
const int N = 5001;
int n, dp[N][N];
double a[N];
bool ggg[N][N];
signed main()
{
    // Fin(a);
    n = read();
    for (int i = 1; i <= n; i++)
    {
        a[i] = read();
    }
    for (int i = 1; i <= n; i++)
    {
        for (int j = i - 1, poss = -1; j; j--)
        {
            if ((poss == -1) || (1ll * (a[i] - a[poss]) * (i - j) > 1ll * (a[i] - a[j]) * (i - poss)))
            {
                ggg[i][j] = ggg[j][i] = 1, poss = j;
            }
        }
    }
    int ans = 0;
    for (int i = 1; i <= n; i++)
    {
        int s = 1, pos = 0;
        for (int j = i; j; j--)
        {
            if (ggg[j][i])
            {
                if (!ggg[j + 1][i])
                {
                    s += min(dp[j + 1][pos], dp[j + 1][pos + 1]);
                }
                dp[j][i] = s;
            }
            else
            {
                if (ggg[j + 1][i])
                {
                    pos = j;
                }
                dp[j][i] = s + min(dp[j][pos], dp[j][pos + 1]);
            }
            ans ^= dp[j][i];
        }
    }
    cout << ans;
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/122971860)
