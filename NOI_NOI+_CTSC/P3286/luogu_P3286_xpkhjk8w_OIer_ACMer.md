~~这个商场我下次也去一趟！~~

------------
## 警钟敲烂：
这道题千万不要放弃写 dfs，因为，加上个记忆化再加一个数位 DP 的模板你就 AC 了！

------------
## 大致思路：
本题偏模板数位 DP，比较适合我这种新手做，下面我就来讲一讲我这道题的思路。

首先，先固定集合点在最低位（也就是**合并的第一位**），很容易用数位 DP 求出来所有数的贡献，然后考虑集合点往高位移动移位的贡献改变，显然变化量是集合点左边的数位之和 $\operatorname{solve(l)}$ 减去右边的数位之和 $\operatorname{solve(r)}$。也就是前缀和减去后缀和，又因为，**前缀和是不断递增的，后缀和是不断递减的**（从左往右看），所以答案的函数是满足单调性的，即当变化量为负就移动，否则此时一定是最优情况。

接着，我们就来分析一下转移方程。我们先判断 $limit$ 有没有到头（也就是是否为 $0$），是的，则直接将此时的 $ans$ 值赋值给 $dp[x][s]$，否则就啥都不用做。同时，我们还不能忘记**设计状态**：**我们设** $dp[x][s]$ **为最高位到第** $x + 1$ **位的石子移到第** $1$ **位需要的代价为** $s$ **时**，**后** $x$ **位可以是任意个石子，其所需要的代价**。则在在当 $p$ 为 $1$时（$p$ 就是对应 $k$ 进制的第几个数，此时前面没有数）转移的时候我们除了要让 $x$ 减去 $1$，从而减小距离，还要将 $s$ 加上 $i$（石子个数）与 $x - 1$（同上）。还有一种可能，当 $p$ 的值不为 $1$ 时，我们就要考虑另外一种情况，我们判断此时 $x$ 最大值是否比 $p$ 小，是的话则可以减小代价，用 $-i$，否则代价增加，用 $i$（没有这个判断你一分也别想得到）。

注意开 long long，不然泪两行，还有空间要开足够。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 105, M = 5005, inf = 0x3f3f3f3f, mod = 1e9 + 7;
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
int dp[N][M];
int a[N], k;
int l, r;
int dfs(int x, int s, int p, bool limit)
{
    if (!x)
    {
        return max(s, 0LL);
    }
    if (!limit && dp[x][s] != -1)
    {
        return dp[x][s];
    }
    int mx = limit ? a[x] : k - 1;
    int ans = 0;
    for (int i = 0; i <= mx; i++)
    {
        ans += dfs(x - 1, s + (p == 1 ? i * (x - 1) : (x < p ? -i : i)), p, limit & (i == mx));
    }
    if (!limit)
    {
        dp[x][s] = ans;
    }
    return ans;
}
int solve(int n)
{
    int w = 0;
    int ans = 0;
    while (n)
    {
        a[++w] = n % k, n /= k;
    }// 拆成 k 进制形式
    for (int i = 1; i <= w; i++)
    {
        memset(dp, -1, sizeof(dp)); 
        ans += (i == 1 ? 1 : -1) * dfs(w, 0, i, 1);
    }
    return ans;
}
signed main()
{
    l = read();
    r = read();
    k = read();
    cout << solve(r) - solve(l - 1);
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/122120390)
