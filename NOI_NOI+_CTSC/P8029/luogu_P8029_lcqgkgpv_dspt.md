## 前置知识：A*

A\*：启发式搜索，利用**估价函数**来优化搜索的过程。

为什么想到 A\*？因为题目要求前 $k$ 优的所有方案，我们不可能把所有方案搜索一遍，于是可以用启发式搜索。

比较经典地用 A\* 求前 $k$ 优的例子是 **$k$ 短路**（虽然时间复杂度不正确），可以参考[这篇文章](https://www.mina.moe/archives/2777)的 Solution 2。

&nbsp;
## 本题解法

由于有购买时间 $d_i$ 的限制，我们先将物品按 $d_i$ 从小到大排序。

记 $f_{i,j}$ 表示考虑了第 $i$ 个物品 ~ 第 $n$ 个物品，并且前面已经购买了 $j$ 个物品的估价函数。本题中要求物品最多，代价最少。考虑到我们最多买 $n$ 个物品，我们将不买的物品认为是代价是 $\infin$ 的物品，这样就不用考虑物品最多，只需要考虑代价最少了。那么 $f_{i,j}$ 的含义就是**第 $i$ 个物品 ~ 第 $n$ 个物品，购买 $n-j$ 个物品的最小代价**。

显然这可以 $i:n\rightarrow 1$ 转移，如果 $j<d_i$，$f_{i,j}=\min(f_{i+1,j},f_{i+1,j+1}+w_i)$，否则 $f_{i,j}=f_{i+1,j}$，分别对应买第 $i$ 个物品和不买两种情况。可以在 $O(n^2)$ 的时间里处理出估值函数 $f$。

接下来我们枚举 $i:1\rightarrow n$，枚举每个物品是否购买并求出当前情况下前 $k$ 优。我们记二元组 $(s,w)$ 表示购买了 $s$ 个物品，这些物品价值为 $w$ 的状态。每次我们用二元数组 $b$ 记录最优的 $k$（不足 $k$ 个则全部）个二元组。转移时，我们枚举 $b$ 的每个二元组，分买和不买两种情况转移至二元数组 $c$。

每次转移完后，把 $c$ 按照 $w+f_{i+1,s}$（即当前价值 + 估值函数）从小到大排序，取前 $k$ 个（不足 $k$ 个则全部）放回 $b$ 中，最后 $b$ 中所有二元组就是答案。

时间复杂度 $O(n^2+nk\log k)$。

&nbsp;
## 代码

```c++
#include <stdio.h>
#include <algorithm>
using namespace std;
long long f[2002][2002]; pair<int, int> a[2001]; pair<int, long long> b[2001], c[4001];
#define w second
#define d first
#define s first
int main()
{
    int n, k, t(1); scanf("%d%d", &n, &k);
    for (int i(1); i <= n; ++i) scanf("%d%d", &a[i].w, &a[i].d);
    sort(a + 1, a + n + 1); // 按时间排序
    for (int i(0); i <= n; ++i) f[n + 1][i] = (n - i) * 2e12; // 初始化 (n - i) * \infin
    for (int i(n); i > 1; --i) for (int j(0); j <= i; ++j) // 预处理估值函数 f
    {
        f[i][j] = f[i + 1][j]; // 不买
        if (j < a[i].d && j < i) f[i][j] = min(f[i][j], f[i + 1][j + 1] + a[i].w); // 买
    }
    for (int i(1), m(0); i <= n; ++i, m = 0)
    {
        for (int j(1); j <= t; ++j)
        {
            c[++m] = {b[j].s, b[j].w}; // 不买
            if (b[j].s < a[i].d && b[j].s < i) c[++m] = {b[j].s + 1, b[j].w + a[i].w}; // 买
        }
        sort(c + 1, c + m + 1, [i](const pair<int, long long> x, const pair<int, long long> y)
                               { return x.w + f[i + 1][x.s] < y.w + f[i + 1][y.s]; } ); // 当前价值 + 估值函数 排序
        t = min(m, k); for (int j(1); j <= t; ++j) b[j] = c[j];
    }
    for (int i(1); i <= k; ++i) printf("%d %lld\n", b[i].s, b[i].w); return 0;
}
```
