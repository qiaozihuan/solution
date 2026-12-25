题目描述：[P6126 [JSOI2012] 始祖鸟](https://www.luogu.com.cn/problem/P6126)

## 题目简述

你有 $N$ 只始祖鸟，要将它们分配到“上游”或“下游”两个聚会地点，要求：无论在哪，每只鸟在同地点认识的鸟数量必须是偶数。请输出一种可行的方案。（注意，$A$ 认识 $B$ 并不等价于 $B$ 认识 $A$）

## 推导过程

根据题目的要求，我们需要给始祖鸟分类。

我们设 $x_i = 1$ 代表始祖鸟在上游，$x_i = 0$ 代表始祖鸟在下游，$D_i = |S_i| \pmod 2$（即第 $i$ 只鸟认识的鸟的总数的奇偶性）。

现在我们分类讨论鸟在上游和下游的情况。

1. **当 $x_i = 1$（鸟在“上游”）时**

题目要求：它在上游的朋友数必须是**偶数**。

由于 $x_j=1$ 代表朋友 $j$ 在上游，$x_j=0$ 代表在下游，那么它在上游的朋友总数就是

$$\sum_{j \in S_i} x_j$$

约束方程：

$$\sum_{j \in S_i} x_j \equiv 0 \pmod 2$$

2. **当 $x_i = 0$（鸟在“下游”）时**

题目要求：它在下游的朋友数必须是**偶数**。

如果朋友 $j$ 在下游，那么 $(1 - x_j) = 1$；如果在上游，则 $(1 - x_j) = 0$。

所以它在下游的朋友总数是

$$\sum_{j \in S_i} (1 - x_j)$$

约束方程：

$$\sum_{j \in S_i} (1 - x_j) \equiv 0 \pmod 2$$

我们可以把这个式子拆开：

$$\sum_{j \in S_i} 1 - \sum_{j \in S_i} x_j \equiv 0 \pmod 2$$

即：

$$|S_i| - \sum_{j \in S_i} x_j \equiv 0 \pmod 2$$

注意到，在模 $2$ 运算中，减法和加法是一样的（本质上都是异或运算），所以：

$$\sum_{j \in S_i} x_j \equiv |S_i| \equiv D_i \pmod 2$$

我们根据两种情况列出了两个方程，现在我们考虑是否能将两个方程合并成一种方程。

现在我们有两个条件：

- 如果 $x_i = 1$，则 $\sum x_j \equiv 0$。
- 如果 $x_i = 0$，则 $\sum x_j \equiv D_i$。

我们需要构造一个右侧项 $R(x_i)$，使得：

- $R(1) = 0$
- $R(0) = D_i$

很容易，我们就能发现 $R(x_i) = (1 - x_i) \cdot D_i$ 完美符合这个特征。

- 当 $x_i = 1$ 时，$(1 - 1) \cdot D_i = 0$。
- 当 $x_i = 0$ 时，$(1 - 0) \cdot D_i = D_i$。

所以，方程合并为：

$$\sum_{j \in S_i} x_j \equiv (1 - x_i) \cdot D_i \pmod 2$$

可以看出，这是**线性方程组**，但不是**高斯消元**的基本形式。我们需要把所有的变量 $x$ 移到左边，常数留在右边。展开右侧：

$$\sum_{j \in S_i} x_j \equiv D_i - x_i \cdot D_i \pmod 2$$

$$\left( \sum_{j \in S_i} x_j \right) + x_i \cdot D_i \equiv D_i \pmod 2$$

这样我们就巧妙的建立了固定的方程，就能愉快的用高斯消元进行解决了。

## 时间复杂度分析

对于 $N=2000$，$O(N^3)$ 的普通消元会达到 $8 \times 10^9$ 次运算，在这道题用必超时。

我们可以用 bitset 进行优化。

在这道题用加法就是异或。我们可以用 bitset 存储每一行，消元时的行交换和行异或都可以加速大概 $64$ 倍。

这样就可以通过这道题了。

## 参考代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int MAX = 2010;

int n;

bitset <MAX> matrix[MAX];

int solution[MAX];
int res[MAX], sub;

inline bool gauss()
{
    int rank = 1;

    for (int i = 1; i <= n; ++i)
    {
        int maxt = rank;

        while (maxt <= n && matrix[maxt][i] == 0) maxt++;

        if (maxt > n) continue;

        swap(matrix[maxt], matrix[rank]);

        for (int j = 1; j <= n; ++j)
        {
            if (j != rank && matrix[j][i] == 1)
            {
                matrix[j] ^= matrix[rank];
            }
        }

        rank++;
    }

    for (int i = rank; i <= n; ++i)
    {
        if (matrix[i][n + 1] == 1) return false;
    }

    for (int i = 1; i < rank; ++i)
    {
        for (int j = 1; j <= n; ++j)
        {
            if (matrix[i][j]) { solution[j] = matrix[i][n + 1]; break; }
        }
    }

    for (int i = 1; i <= n; ++i)
    {
        if (solution[i] == 1) res[++sub] = i;
    }

    return true;
}

int main()
{
    scanf("%d", &n);

    for (int i = 1; i <= n; ++i)
    {

        int m; scanf("%d", &m);

        matrix[i][n + 1] = m % 2;
        if (m % 2 == 1) matrix[i][i] = 1;

        for (int j = 1; j <= m; ++j)
        {
            int friends; scanf("%d", &friends);
            matrix[i][friends] = 1;
        }
    }

    if (gauss())
    {
        printf("%d\n", sub);

        for (int i = 1; i <= sub; ++i) printf("%d ", res[i]);
    }
    else puts("Impossible");


    return 0;
}
```

## 说明

- 由于题目说明如果有多组解，请输出任何一组解。因此对于自由元可以设置成默认值 $0$。

- [P3429 [POI 2005] DWA-Two Parties](https://www.luogu.com.cn/problem/P3429) 这道题和本题几乎一样。
