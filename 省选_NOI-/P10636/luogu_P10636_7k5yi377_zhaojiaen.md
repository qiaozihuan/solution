题目描述：[P10636 BZOJ3518 点组计数](https://www.luogu.com.cn/problem/P10636)

## 题目简述

在一个 $n \times m$ 的点阵中，找三个点满足共线，且不计顺序。

## 推导过程

这道题的核心是统计平面点阵中三点共线的组合数。我们可以将共线的情况分为三类：**水平**、**竖直**、**斜向**。

* **水平共线**：

每一行有 $m$ 个点，从中选 3 个点的方案数为 $\binom{m}{3}$。共有 $n$ 行。
  $$Ans_{low} = n \times \frac{m(m-1)(m-2)}{6}$$
* **竖直共线**：

每一列有 $n$ 个点，从中选 3 个点的方案数为 $\binom{n}{3}$。共有 $m$ 列。
  $$Ans_{col} = m \times \frac{n(n-1)(n-2)}{6}$$

* **斜向**：

我们考虑以任意两个点 $A(x_1, y_1)$ 和 $B(x_2, y_2)$ 作为一条线段的端点，如果这条线段中间恰好包含 $k$ 个整点，那么这 $k$ 个点每一个都能与 $A, B$ 组成一个三元共线点对。

由于斜率可以是正（/）或负（\），且两者对称。我们先算正斜率，最后乘以 2。

已知线段 $(0,0)$ 到 $(\Delta x, \Delta y)$ 之间的整点个数（不含端点）为 $\gcd(\Delta x, \Delta y) - 1$。过原点的线段假如一个端点是 $(x, y)$，那么 $(x / 2, y / 2)$ 必然也在这个线段上，以此类推，所以算上端点的话是 $\gcd(x, y) + 1$，减去两个端点答案就是 $\gcd(x, y) - 1$。

设 $\Delta x = i, \Delta y = j$，斜向（假设斜率为正）的方案数为：

$$Ans_{slant} = \underbrace{\sum_{i=1}^{n-1} \sum_{j=1}^{m-1}}_{\text{枚举所有可能的跨度}} \overbrace{(n-i)(m-j)}^{\text{这种跨度的线段有多少条}} \times \underbrace{(\gcd(i, j) - 1)}_{\text{每条线段中间有多少个可选的点}}$$

我先把大家可能的疑惑点讲解一下。

1. **为什么是$(n-i)(m-j)$ ？**

我们要寻找一个斜向的线段，它的水平跨度（横坐标之差）为 $i$，垂直跨度（纵坐标之差）为 $j$。

水平方向：在一个长度为 $n$ 的范围内，放入一个跨度为 $i$ 的线段，共有 $n - i$ 种放法（例如 $n=3, i=1$，可以放 $(1,2)$ 或 $(2,3)$，共 $3-1=2$ 种）。

垂直方向：同理，在一个高度为 $m$ 的范围内，放入一个跨度为 $j$ 的线段，共有 $m - j$ 种放法。

所以所有合法的线段数是 $(n-i)(m-j)$。

2. **枚举线段为什么不会算重？**

这源于我们对**端点**的定义。

在公式 $\sum (n-i)(m-j)(\gcd(i, j) - 1)$ 中：

我们枚举的是线段的两个最外侧端点（即 $a$ 和 $c$）。我们乘以的 $(\gcd(i, j) - 1)$ 是在这两个端点之间选择第 3 个点（即 $b$）。

逻辑保证：对于平面上任意三个共线的点，无论这条线上总共有多少个点，这三个点中一定有且仅有两个点是距离最远的（即处于两端）。

只要我们规定：必须选最外侧的两个点作为线段端点，并在它们之间选第三个点，那么每一组三元点对就对应唯一的“最外端”组合。

那么**斜向**最终答案是 $2 \times Ans_{slant}$。

回归正题，计算**斜向**的方案数瓶颈在如何计算

$$S = \sum_{i=1}^{n-1} \sum_{j=1}^{m-1} (n-i)(m-j)\gcd(i, j)$$

利用 **欧拉函数性质** $\gcd(i, j) = \sum_{d|\gcd(i, j)} \phi(d)$ 进行替换：

$$S = \sum_{i=1}^{n-1} \sum_{j=1}^{m-1} (n-i)(m-j) \sum_{d|i, d|j} \phi(d)$$

现在这个式子比较难算，看起来很难受，我们尝试交换枚举顺序，从而化简式子达到降低时间复杂度的效果。这里我们先枚举 $d$：

$$S = \sum_{d=1}^{\min(n-1, m-1)} \phi(d) \sum_{d|i}^{n-1} (n-i) \sum_{d|j}^{m-1} (m-j)$$

令 $i = kd, j = ld$，式子变为：
$$S = \sum_{d=1} \phi(d) \left( \sum_{k=1}^{\lfloor \frac{n-1}{d} \rfloor} (n - kd) \right) \left( \sum_{l=1}^{\lfloor \frac{m-1}{d} \rfloor} (m - ld) \right)$$

括号里的等差数列求和公式：$\sum_{k=1}^K (n-kd) = nK - d \cdot \frac{K(K+1)}{2}$，其中 $K = \lfloor \frac{n-1}{d} \rfloor$。

现在我们可以 $O(n)$ 的时间算出 $S$ 了。

不要忘记，最后我们要减去一个

$$ \sum \sum (n-i)(m-j) \times 1$$

因为最初的**斜向**答案为：

$$Ans_{slant} = \sum_{i=1}^{n-1} \sum_{j=1}^{m-1} (n-i)(m-j) \times {(\gcd(i, j) - 1)}$$

我们把它拆成了：

$$Ans_{slant} = \underbrace{\sum \sum (n-i)(m-j)\gcd(i, j)}_{\text{这一项我们设为 S}} \quad - \quad \sum \sum (n-i)(m-j) \times 1$$

这里我们拆成这样是因为因为 $\gcd(i, j)$ 有很好用的性质，但 $\gcd(i, j)-1$ 没有。

计算 $ C = \sum \sum (n-i)(m-j) \times 1$，我们利用等差数列求和：
$$\sum_{i=1}^{n-1} (n-i) = (n-1) + (n-2) + \dots + 1 = \frac{n(n-1)}{2}$$

所以：
$$ C = \sum \sum (n-i)(m-j) \times 1 = \left( \sum_{i=1}^{n-1} (n-i) \right) \times \left( \sum_{j=1}^{m-1} (m-j) \right) = \frac{n(n-1)}{2} \times \frac{m(m-1)}{2}$$

最终答案就为：$(Ans_{low} + Ans_{col} + 2 \times (S - C)) \pmod{10^9+7}$。

我们只需要用**线性筛**预处理出欧拉函数，再照着式子推一遍就好啦。

## 参考代码

```cpp
#include <bits/stdc++.h>

#define ll long long

using namespace std;

const int MOD = 1e9 + 7;
const int MAX = 5e4 + 10;

int n, m;
int prime[MAX], sub;
bool isprime[MAX];
int phi[MAX], sumphi[MAX];

inline void init(int limit)
{
    fill(isprime + 1, isprime + 1 + limit, true);

    phi[1] = 1;

    for (int i = 2; i <= limit; ++i)
    {
        if (isprime[i]) { prime[++sub] = i; phi[i] = i - 1; }

        for (int j = 1; j <= sub && i * prime[j] <= limit; ++j)
        {
            isprime[i * prime[j]] = false;

            if (i % prime[j] == 0) { phi[i * prime[j]] = phi[i] * prime[j]; break; }
            else phi[i * prime[j]] = phi[i] * phi[prime[j]];
        }
    }
}

inline int qmi(int a, int b)
{
    int res = 1;

    while (b)
    {
        if (b & 1) res = (ll)res * a % MOD;
        a = (ll)a * a % MOD;
        b >>= 1;
    }

    return res;
}

inline int calc(int n, int d)
{
    int k = (n - 1) / d;
    int res = (ll)((ll)n * k % MOD - (ll)d * k % MOD * (k + 1) % MOD * qmi(2, MOD - 2) % MOD + MOD) % MOD;
    return res;
}

int main()
{
    scanf("%d %d", &n, &m);

    if (n < m) swap(n, m);

    init(n);

    int row = (ll)n * m % MOD * (m - 1) % MOD * (m - 2) % MOD * qmi(6, MOD - 2) % MOD;
    int col = (ll)m * n % MOD * (n - 1) % MOD * (n - 2) % MOD * qmi(6, MOD - 2) % MOD;

    int res = 0;

    for (int i = 1; i < m; ++i)
    {
        res = (ll)(res + (ll)phi[i] * calc(n, i) % MOD * calc(m, i) % MOD) % MOD;
    }

    int c = (ll)n * (n - 1) % MOD * qmi(2, MOD - 2) % MOD * m % MOD * (m - 1) % MOD * qmi(2, MOD - 2) % MOD; 

    int slant = (2ll * (ll)((res - c + MOD) % MOD)) % MOD;

    int ans = (ll)((row + col) % MOD + slant) % MOD;

    printf("%d\n", ans);

    return 0;
}
```
