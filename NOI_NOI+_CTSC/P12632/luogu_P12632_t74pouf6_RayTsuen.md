# This Is Sparta! 题解

## 1. 题目描述

给定 $N$ 个正整数和次数 $K$，要求执行如下操作 $K$ 次并输出结果：

一，将所有数按升序排序；
二，按顺序执行 $a_{i} \gets a_{i} - a_{i-1}$。

数据范围：$N \le 10^{5}$，$K \le 10^{18}$，$M \le 10^{18}$（$M$ 为正整数上界）。

## 2. 题目分析

### 2.1 初步观察

暴力解法的时间复杂度为 $O(KN \log N)$，完全不可行。

大部分数字最终都会变成 $0$。由于每次操作前需要先排序，不会出现负数。因此我们可以将变为 $0$ 的数暂时忽略，只记录 $0$ 的个数并维护非零部分。

**性质 1**：$0$ 的个数不影响非 $0$ 的数。

> **约定**：下文讨论的序列均指非零部分，$N$ 也指非零部分长度。

### 2.2 操作优化

当 $N = 2$ 时，类似于辗转相除法，每轮进行多次操作，直到 $a_{1} < a_{0}$：

$$a_{1,new} \gets a_{1} - q \cdot a_{0}$$

复杂度可降至 $O(\log M)$（$M$ 为序列中最大整数的值）。

这启发我们：在单轮中同时进行若干次操作，直到顺序发生改变。

**定义** $P$ 次操作后顺序改变：指排序后重复执行 $P$ 次 $a_{i} \gets a_{i} - a_{i-1}$（过程中不重新排序），最终结果不再是有序序列。

假设有 $N$ 个非零数，且 $P$ 次操作恰好改变顺序。由于操作前数组是有序的，可推得：

$$
\begin{aligned}
v_{P,0} &= v_{0} \\
v_{P,1} &= v_{1} - P \cdot v_{0} \\
v_{P,2} &= v_{2} - P \cdot v_{1} + \frac{P(P-1)}{2} \cdot v_{0} \\
&\dots
\end{aligned}
$$

不难看出：在 $v_{P,j}$ 中，若 $i \le j$，则 $v_{i}$ 的贡献为：

$$(-1)^{j-i} \cdot C(P + j - i - 1, j - i)$$

**性质 2** 假设 $P$ 次操作恰好改变序列顺序，且 $i$ 是第一个发生改变的数位（即 $v_{P,i} < v_{P,i-1}$），则有：

$$v_{P,i} < \frac{v_{i}}{2}$$

**证明**：分类讨论。

- 若 $v_{P,i-1} > \frac{v_{i}}{2}$，则：
$$v_{P,i} = v_{P-1,i} - v_{P,i-1} < v_{i} - v_{P,i-1} < \frac{v_{i}}{2}$$
- 若 $v_{P,i-1} \le \frac{v_{i}}{2}$，由于顺序改变，有：
$$v_{P,i} < v_{P,i-1} \le \frac{v_{i}}{2}$$

由性质 2 可知，无论 $K$ 多大，至多 $O(N \log M)$ 轮后，序列必然收敛到形式：

$$0, 0, \dots, 0, (v_{0}, v_{1}, v_{2}, \dots)$$

（此处 $v_{0}, v_{1}, v_{2}$ 为下标，不是序列）

### 2.3 寻找操作次数下界

问题是：如何找到恰好改变顺序的操作次数？实际上，我们只能估计一个不改变顺序的操作次数下界。

$$m = \min_{k} \left\lfloor \frac{v_{k+1}}{v_{k}} \right\rfloor$$

（此处 $v_{k+1}, v_{k}$ 为下标，不是序列）

**性质 3** 当 $N$ 较小且 $m$ 较大时，$m$ 趋近于恰好改变顺序的操作次数。

这是通过观察得到的结论，笔者能力不足，无法给出证明，在此致歉。

### 2.4 单次操作的分析

由于 $N \gg \log M$，绝大多数情况下，下界都会退化为单次操作。因此，为了给出可靠的复杂度分析，我们进一步推导单次操作的结果。

设 $v_{i}$ 为排序后的数组，$\operatorname{res}_{i} = v_{i} - v_{i-1}$ 为一阶差分：

$$
\begin{aligned}
v_{new,0} &= v_{0} \\
v_{new,1} &= v_{1} - v_{0} = \operatorname{res}_{1} \\
v_{new,2} &= v_{2} - v_{new,1} = v_{0} - v_{1} + v_{2} = v_{0} + \operatorname{res}_{2} \\
&\dots
\end{aligned}
$$

可得：

- 对于奇数 $i = 2{t}+1$，有 $v_{new,i} = \sum_{k=0}^{t} \operatorname{res}_{2k+1}$（奇数位累加）。
- 对于偶数 $i = 2{t}$，有 $v_{new,i} = v_{0} + \sum_{k=0}^{t} \operatorname{res}_{2k}$（偶数位从 $v_{0}$ 开始累加）。

**性质 4** 单次操作后，奇数位和偶数位仍然分别保持有序性。

**证明**：由于初始序列有序，所有 $\operatorname{res}_{i} > 0$，从上述表达式易得该性质。

因此单次操作后的重新排序只需一次归并。

### 2.5 数值下降分析

计算单次操作后 $v_{i}$ 的下降幅度：

$$\frac{v_{new,2{k}+1}}{v_{2{k}+1}} = \frac{\sum_{j=1}^{2{k}+1} \operatorname{res}_{j}}{v_{2{k}+1}}$$

$$\frac{v_{new,2{k}}}{v_{2{k}}} = \frac{v_{0} + \sum_{j=2}^{2{k}} \operatorname{res}_{j}}{v_{2{k}}}$$

注意到 $v_{new,2{k}} + v_{new,2{k}+1} = v_{2{k}+1}$，因此：

$$\frac{v_{new,2{k}}}{v_{2{k}+1}} + \frac{v_{new,2{k}+1}}{v_{2{k}+1}} = 1$$

整理得：

$$\frac{v_{new,2{k}+1}}{v_{2{k}+1}} + \frac{v_{2{k}}}{v_{2{k}+1}} \cdot \frac{v_{new,2{k}}}{v_{2{k}}} = 1$$

直观上看，非 $0$ 部分的整体数值应呈指数级别下降。

根据抽屉原理，$\frac{v_{new,2{k}+1}}{v_{2{k}+1}}$ 和 $\frac{v_{new,2{k}}}{v_{2{k}}}$ 至少有一个小于 $\left(1 + \frac{v_{2{k}}}{v_{2{k}+1}}\right)^{-1}$。

由于每个数不超过 $M$，最多有 $\lfloor \log_{2} M \rfloor$ 个 $k$ 满足 $\frac{v_{2{k}+1}}{v_{2{k}}} \ge 2$。

因此至少有 $\frac{N}{2} - \log M$ 个数满足 $\frac{v_{new,i}}{v_{i}} < (1 + \frac{1}{2})^{-1} = \frac{2}{3}$。

**性质 5** 至多 $O(\log M \cdot \log N)$ 次操作后，$N$ 的数量级下降到 $O(\log M + \log N)$。

**证明**：即使考虑最劣情况，也只需 $O(\log M)$ 次操作就能使非零部分长度从 $N$ 下降到 $N - (\frac{N}{2} - \log M) = \frac{N}{2} + \log M$。

继续进行 $O(\log N)$ 轮，每轮进行 $O(\log M)$ 次操作，非零部分的长度变化如下所示：

$$\frac{N}{2} + \log M \to \frac{N}{4} + \frac{\log M}{2} + \log M \to \frac{N}{8} + \frac{\log M}{4} + \frac{\log M}{2} + \log M \to \dots$$

注意到 $\log M$ 项的系数之和趋于 $2$，因此 $O\left((\log M)^{2}\right)$ 次操作即可使 $N$ 的数量级下降到 $O(\log M + \log N)$。

实验观察表明，在前几百次操作中，非零数的个数很快稳定在几十个左右。

### 2.6 最终思路

- 当 $N \gg \log (MN)$ 时，每轮进行单次操作，操作后只需一次归并，不需要整体重新排序。
- 当 $N \sim \log (MN)$ 时，每轮进行 $P$ 次操作，操作后需要整体重新排序。

## 3. 复杂度分析

根据性质 4、5：

- 当剩余非零序列长度 $N \gg \log (MN)$ 时，每轮 $O(N)$ 操作加归并，总复杂度不超过 $O(N \cdot \log M \log N)$。

根据性质 2、3：

- 当剩余非零序列长度 $N \sim \log (MN)$ 时，$N_{\text{res}} = O(\log (MN))$。
- 每轮 $O(N_{\text{res}}^{2} + N_{\text{res}} \log N_{\text{res}})$，最多 $O(N_{\text{res}} \log N_{\text{res}} \log M)$ 轮，复杂度 $O\left((\log (MN))^{4}\right)$。

对于 $N = 10^{5}$，$M = 10^{18}$，完全可以在时间限制内通过。

## 4. 参考代码

```cpp
#include <bits/stdc++.h>
using ll = long long;
const int MAXN = 100000 + 5;
const ll INF = 1e18;

int n, m;
ll a[MAXN];
ll k;

ll combination(ll x, int y)
{
    ll res = (y & 1) ? -1 : 1;
    for (int i = 0; i < y; ++i)
        res *= x + i;
    for (int i = 1; i <= y; ++i)
        res /= i;
    return res;
}

void shift()
{
    int pos = 0;
    while (pos < m && !a[pos + 1])
        ++pos;
    if (!pos)
        return;
    m -= pos;
    for (int i = 1; i <= m; ++i)
        a[i] = a[i + pos];
}

void mergeOddEven()
{
    if (m <= 1)
        return;

    static ll odd[MAXN];
    static ll even[MAXN];
    int odd_len = 0, even_len = 0;

    for (int i = 1; i <= m; i += 2)
        odd[odd_len++] = a[i];
    for (int i = 2; i <= m; i += 2)
        even[even_len++] = a[i];

    int i = 0, j = 0, idx = 1;
    while (i < odd_len && j < even_len)
    {
        if (odd[i] <= even[j])
            a[idx++] = odd[i++];
        else
            a[idx++] = even[j++];
    }
    while (i < odd_len)
        a[idx++] = odd[i++];
    while (j < even_len)
        a[idx++] = even[j++];
}

void applyOperation()
{
    shift();
    for (int i = 2; i <= m; ++i)
        a[i] -= a[i - 1];
}

void printResult()
{
    for (int i = 0; i < n - m; ++i)
        std::cout << 0 << ' ';
    for (int i = 1; i <= m; ++i)
        std::cout << a[i] << ' ';
    std::cout << std::endl;
}

void solve()
{
    std::cin >> n >> k;
    for (int i = 1; i <= n; ++i)
        std::cin >> a[i];
    m = n;
    std::sort(a + 1, a + m + 1);

    while (m >= 20)
    {
        mergeOddEven();
        applyOperation();
        --k;
        if (m <= 1 || !k)
        {
            printResult();
            return;
        }
    }

    while (k)
    {
        std::sort(a + 1, a + m + 1);
        shift();
        if (m <= 1)
        {
            printResult();
            return;
        }
        ll res = INF;
        for (int i = 2; i <= m; ++i)
            res = std::min(res, a[i] / a[i - 1]);
        res = std::min(res, k);
        for (int i = m; i >= 2; --i)
        {
            for (int j = 1; j < i; ++j)
                a[i] += a[j] * combination(res, i - j);
        }
        k -= res;
    }
    printResult();
}

int main()
{
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    solve();
    return 0;
}
```

## 5. 附录：生成式 AI 使用说明

本篇题解使用了生成式 AI（DeepSeek V3.2）进行排版整理和格式规范化，题解中的算法思路、数学证明及代码实现均为原创内容，AI 仅用于格式整理。
