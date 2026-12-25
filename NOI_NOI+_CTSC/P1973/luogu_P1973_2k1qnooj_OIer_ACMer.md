~~早年 NOI 的题是真水呀！~~

------------
注意：

1. 本题由于涉及到的知识点比较单一，笔者的讲述可能不会那么全面，一些证明和解释可能不会出现在题解中，望周知！

2. 我给那些想要最优解的同学们提个醒：笔者的思路**偏向于从题目中发现规律，并不是很巧妙的方法**，时间复杂度会很高，如果你是抱着学知识的态度来读我这篇题解，倒是可以，但如果你想最优解，我建议你还是去看看别的大佬的题解，因为我太蒟蒻了~~唉~~。

------------
## 大致思路：
本题是一道练习单调队列优化的好题，我建议大家可以先思考再来看我这篇题解。

首先，我们观察到 $n \le 200$，但是经过题目要求中的各个时间段的“润色”时间复杂度可就不止这么点了，那么怎么办呢？我们先用最简朴的办法——离散化，这样一来**遍历一整个数组的**（不是全部）时间复杂度就全是 $O(n)$ 了，我们就可以大展拳脚地来~~被这道题切~~切这道题了！

首先，由于询问的次数 $T \le 10^9$，这个次数我们是不能接受的，所以我们就先定义一个数组 $sum$，设 $sum[i][j]$ 是表示 $i$ 到 $j$ 时间有多少个活动。同时，我们还要在 $sum$ 数组的基础上设计一个做多能安排多少场次的**辅助数组**（注意，**不是正式的 DP 数组**）：设 $f[i][j]$ 表示到第 $i$ 时间为止，第一个场地已经举办了 $j$ 场活动时第二个场地最多举办多少场活动。根据以上这些信息，我们就很容易写出预处理公式：

$f[i][j] = \max(f[i-1][j],f[k][j]+sum[k+1][i],f[k][j-sum[k+1][i]])$。

这个方程分别表示 $sum[k+1][i]$ 这一段的活动不演出、在第二个场地演出、在第一个场地演出。再用同样的方法求 $g[i][j]$ 表示倒序时间到 $i$ 时，第一个场地举办了 $j$ 个活动时第二个场地最多举办多少个活动。

接着，预处理做完了，我们就要开始 DP 了。首先我们要设计状态：我们设 $dp[i][j]$ 表示 $i$ 到 $j$ 这一段所有的活动同时选到某一个场地的最大答案。那么，我们很容易就可以推出转移方程：

$dp[i][j] = \max(dp[i][j], \min(\max(f[i-1][x] + g[j + 1][y], x + y), \min(f[i - 1][x] + g[j+1][y], x + y) + sum[i][j])$，意思是把 $sum[i][j]$，这段区间内的所有活动，给一二场地中较小的一个场地，再更新答案~~是不是很简单~~。

然而，我从开头就说了：$t \le 10^9$，这个时间复杂度不容小觑，加上如果直接这样暴力就会产生 $O(n^4)$ 的时间复杂度，但是，我们冷静地思考一下，**由于随着 $x$ 的增加，$y$ 的值时单调不递减的**（说白了你的开始时间增加结束时间最小也得是开始时间，不可能时光倒流），所以综合来看，整体时间复杂度只有 $O(n^3)$（具体证明笔者在这里不多赘述，请同学们自行下去思考）。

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
const int N = 1001;
int n, m, x[N], b[N], pos[N], l[N], r[N], cnt, inf;
int f[N][N], sum[N][N], g[N][N], dp[N][N], ans1[N];
struct dat
{
    int x, pd, num, k;
} a[N];
int cmp(dat x, dat y)
{
    return x.x < y.x;
}
void solve()
{
    for (int i = 1; i <= cnt; i++)
    {
        for (int j = i; j <= cnt; j++)
        {
            for (int k = 1; k <= n; k++)
            {
                if (l[k] >= i && r[k] <= j)
                {
                    sum[i][j]++;
                }
            }
        }
    }
}
void calc_f()
{
    memset(f, 128, sizeof(f));
    f[0][0] = 0;
    for (int i = 1; i <= cnt; i++)
    {
        for (int j = 0; j <= n; j++)
        {
            f[i][j] = f[i - 1][j];
            for (int k = 0; k <= i - 1; k++)
            {
                f[i][j] = max(f[i][j], f[k][j] + sum[k + 1][i]);
                if (j - sum[k + 1][i] >= 0)
                {
                    f[i][j] = max(f[i][j], f[k][j - sum[k + 1][i]]);
                }
            }
        }
    }
}
void calc_g()
{
    memset(g, 128, sizeof(g));
    inf = g[0][0];
    g[cnt + 1][0] = 0;
    for (int i = cnt; i >= 1; i--)
    {
        for (int j = 0; j <= n; j++)
        {
            g[i][j] = g[i + 1][j];
            for (int k = cnt + 1; k > i; k--)
            {
                g[i][j] = max(g[i][j], g[k][j] + sum[i][k - 1]);
                if (j - sum[i][k - 1] >= 0)
                {
                    g[i][j] = max(g[i][j], g[k][j - sum[i][k - 1]]);
                }
            }
        }
    }
}
int calc(int i, int j, int x, int y)
{
    if (f[i - 1][x] < 0 || g[j + 1][y] < 0)
    {
        return inf;
    }
    int t = max(x + y, f[i - 1][x] + g[j + 1][y]);
    int t1 = min(x + y, f[i - 1][x] + g[j + 1][y]);
    return min(t, t1 + sum[i][j]);
}
int main()
{
    n = read();
    int size = 0;
    for (int i = 1; i <= n; i++)
    {
        int s, t;
        s = read();
        t = read();
        ++size;
        a[size].pd = 1;
        a[size].x = s;
        a[size].num = i;
        ++size;
        a[size].pd = 0;
        a[size].x = s + t - 1;
        a[size].num = i;
    }
    sort(a + 1, a + 2 * n + 1, cmp);
    cnt = 0;
    a[0].x = -1;
    for (int i = 1; i <= 2 * n; i++)
    {
        if (a[i].x != a[i - 1].x)
        {
            cnt++, a[i].k = cnt;
        }
        else
        {
            a[i].k = cnt;
        }
    }
    for (int i = 1; i <= 2 * n; i++)
    {
        if (a[i].pd)
        {
            l[a[i].num] = a[i].k;
        }
        else
        {
            r[a[i].num] = a[i].k;
        }
    }
    solve();
    calc_f();
    calc_g();
    for (int i = 1; i <= cnt; i++)
    {
        for (int j = i; j <= cnt; j++)
        {
            if (sum[i][j])
            {
                int y = n, t;
                for (int x = 0; x <= n; x++)
                {
                    int now = calc(i, j, x, y);
                    while (y)
                    {
                        int nxt = calc(i, j, x, y - 1);
                        if (now <= nxt)
                        {
                            now = nxt, y--;
                        }
                        else
                        {
                            break;
                        }
                    }
                    dp[i][j] = max(dp[i][j], now);
                }
            }
        }
    }
    int ans = 0;
    for (int i = 1; i <= n; i++)
    {
        ans = max(ans, min(g[1][i], i));
    }
    // cout << "ans=" << ans << endl;
    for (int k = 1; k <= n; k++)
    {
        for (int i = 1; i <= cnt; i++)
        {
            for (int j = i; j <= cnt; j++)
            {
                if (l[k] >= i && r[k] <= j)
                {
                    ans1[k] = max(ans1[k], dp[i][j]);
                }
            }
        }
    }
    cout << ans << endl;
    for (int i = 1; i <= n; i++)
    {
        cout << ans1[i] << endl;
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/122465821)
