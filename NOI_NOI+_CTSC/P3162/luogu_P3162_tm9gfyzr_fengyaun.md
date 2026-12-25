## [P3162 组装](https://www.luogu.com.cn/problem/P3162)

### 前言

数学题。

以及貌似没给 $x_i$ 的下界。

### 分析

推个式子，对于第 $i$ 种选择 $x_i$ 时，总花费 $f(x)$ 就是

$$f(x) = \sum\limits_{i = 1}^{n}(x - x_i)^2$$

$$ = nx^2 - 2\sum\limits_{i = 1}^{n}xx_i + \sum\limits_{i = 1}^{n}x_i^2$$

这显然是个二次函数求最值，大家都会。

但是我们就会惊奇的发现这道题每种有很多车间~~，然后就只能喜提 40 分回家了~~。

我们考虑什么时候会更换 $x_i$，贪心的想，会是在同种的两个相邻的 $x_i$ 的中间，这样显然有最优。

那这个总函数就是一个有 $m$ 段的分段（函数？）图像。每一段都是一个二次函数。

那么我们就可以处理出来总函数的每一段的 $b$ 和 $c$ 的值，就可以 $O(1)$ 求解答案了。

至于两个点的中间值，因为题目给出的是整数，所以将所有的点乘二就可以避免小数的问题，至于负数，加上就行了。

这么作貌似是线性的，虽然这个线性的复杂度比 $n\log(n)$ 做法复杂度要劣。

### 实现

```Cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long

const int N = 1e4 + 10;

const int M = 1e5 + 1;

int n, m;

long double ans;

vector<int> cnt[N];

long double b[4 * M + 10], c[4 * M + 10];

signed main()
{
    cin >> n >> m;
    for (int i = 1, x, p; i <= m; i++)
    {
        cin >> x >> p;
        cnt[p].push_back(x);
    }
    for (int i = 1, k; i <= n; i++)
    {
        k = cnt[i].size();
        for (int j = 0, l, r; j < k; j++)
        {
            l = (j == 0 ? 1 : cnt[i][j] + cnt[i][j - 1] + 2 * M);
            r = (j == k - 1 ? 4 * M + 1 : cnt[i][j] + cnt[i][j + 1] + 2 * M);
            b[l] -= cnt[i][j] * 2;
            b[r] += cnt[i][j] * 2;
            c[l] += cnt[i][j] * cnt[i][j];
            c[r] -= cnt[i][j] * cnt[i][j];
        }
    }
    for (int i = 1; i <= 4 * M; i++) 
    {
        b[i] += b[i - 1];
        c[i] += c[i - 1];
    }
    long double tot = 1e18;
    for (int i = 1, now; i <= 4 * M; i++)
    {
        now = c[i] - (b[i] * b[i]) / (4 * n);
        if (now < tot) 
        {
            tot = now;
            ans = -b[i] / (2 * n);
        }
    }
    printf("%.4Lf", ans);
    return 0;
}
```
