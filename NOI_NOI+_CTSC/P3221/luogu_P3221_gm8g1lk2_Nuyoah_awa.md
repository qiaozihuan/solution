### 题目大意

给定一个 $R\times C$ 的 `01` 矩阵，求这个 `01` 矩阵中有多少个双十字。

### 题目分析

首先考虑暴力，不妨枚举两个十字上的两个交叉点，然后看能延伸多少，用前缀和预处理后时间复杂度为 $\mathcal O(R^2\times C)$。

然后我们考虑怎么优化掉那一层 $R$，我们想若只枚举下方的交叉点，能否计算出上方十字有多少种可能。

先考虑处理较上方的横的情况，若下面的横长度最长为 $y$，上面那一横最长取 $x$。因为 $x$ 与 $y$ 的关系不同，方案数也会不同，所以不妨分类讨论一下。

1. $x \ge y$

则下横取 $y$ 时，上横可取 $1\sim y-1$，方案数为 $y-1$。以此类推，下横取 $i \in [1, y]$ 时，上横可取 $1\sim i-1$，则总的方案数即为 $1 + 2 + \dots y-1$，计算时等差数列求和即可。

2. $x < y$

则下横取 $i \in [x+1, y]$ 时，上横可以取 $1\sim x$，方案数为 $x \times (y-x)$；当下横取 $i \in [1, x]$ 时，上横可取 $1 \sim i-1$，方案数为 $1 + 2 + \dots x-1$。

所以我们得出总的方案数为：

$$ans_y = \sum\limits_{x\in[x_1, x_{i-1}]}\begin{cases}\dfrac{y\times (y-1)}{2} & x\ge y \\ x\times(y-x)+\dfrac{x\times(x-1)}{2} & x<y\end{cases}$$

化简得：

$$ans_y = \sum\limits_{x\in[x_1, x_{i-1}]}\begin{cases}\dfrac{1}{2}\times y^2 - \dfrac{1}{2}\times y & x\ge y \\ x\times y - \dfrac{1}{2}\times x^2 - \dfrac{1}{2}\times x & x<y\end{cases}$$

由于我们只需要将 $x$ 和 $y$ 比较大小，即、要知道所有比 $y$ 小/大的 $x$ 对应的方案数，所以我们不妨考虑用树桩数组维护前缀和。根据化简后的式子可以知道我们需要维护：$x$ 值的个数，$x$ 的和，$x^2$ 的和（也可以用非简化的式子，不过要多维护一个 $1\sim x$ 等差数列的和）。

最后，我们把横的方案数乘上向上延伸有多少种可能，向下延伸有多少种可能，都乘起来即为答案。

特别的，向上延伸的系数需要在维护多个前缀和时一并乘上，否则不好计算。

### code
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <algorithm>
#define lowbit(x) (x&-x)
#define int long long

using namespace std;

const int N = 2e6 + 5, MOD = 1e9 + 9;
int n, m, T, t[10][N], r[N], ans, dis[N];
vector <int> a[N], b[N];

void add(int id, int x, int val)
{
    while(x <= m)
    {
        (t[id][x] += val) %= MOD;
        x += lowbit(x);
    }
}

int query(int id, int x)
{
    int res = 0;
    while(x)
    {
        (res += t[id][x]) %= MOD;
        x -= lowbit(x);
    }
    return res;
}

signed main()
{
    scanf("%lld %lld %lld", &n, &m, &T);
    for(int i = 1, x, y;i <= T;i++)
    {
        scanf("%lld %lld", &x, &y);
        a[x].push_back(y);
        b[y].push_back(x);
    }
    for(int i = 1;i <= n;i++)   a[i].push_back(0), a[i].push_back(m+1), r[i] = 1;
    for(int i = 1;i <= n;i++)   sort(a[i].begin(), a[i].end());
    for(int i = 1;i <= m;i++)   b[i].push_back(0), b[i].push_back(n+1);
    for(int i = 1;i <= m;i++)   sort(b[i].begin(), b[i].end());
    for(int i = 1;i <= m;i++)
    {
        for(int j = 1;j <= n;j++)
            if(a[j][r[j]] == i) r[j]++;
        for(int j = 1;j < b[i].size();j++)
        {
            dis[b[i][j-1]] = 0;
            for(int k = b[i][j-1] + 1;k < b[i][j] - 1;k++)
            {
                dis[k] = min(a[k][r[k]] - i - 1, i - a[k][r[k]-1] - 1);
                if(dis[k] > 0)
                {
                    (ans += 1ll * (query(0, m) - query(0, dis[k]) + MOD) % MOD * (dis[k] * (dis[k]-1) / 2) % MOD * (b[i][j] - 1 - k) % MOD) %= MOD;   //chang
                    (ans += 1ll * (query(1, dis[k]) * dis[k] - query(2, dis[k]) + query(3, dis[k]) + MOD) % MOD * (b[i][j] - 1 - k) % MOD) %= MOD;
                }
                if(dis[k-1] > 0)
                {
                    add(0, dis[k-1], k-1 - b[i][j-1] - 1); //geshu
                    add(1, dis[k-1], dis[k-1] * (k-1 - b[i][j-1] - 1));   //he
                    add(2, dis[k-1], dis[k-1] * dis[k-1] * (k-1 - b[i][j-1] - 1)); //pingfang
                    add(3, dis[k-1], dis[k-1] * (dis[k-1]-1) / 2 * (k-1 - b[i][j-1] - 1)); //dengcha
                }
            }
            for(int k = b[i][j-1] + 1;k < b[i][j] - 1;k++)
            {
                if(dis[k-1] > 0)
                {
                    add(0, dis[k-1], -(k-1 - b[i][j-1] - 1)); //geshu
                    add(1, dis[k-1], -dis[k-1] * (k-1 - b[i][j-1] - 1));   //he
                    add(2, dis[k-1], -dis[k-1] * dis[k-1] * (k-1 - b[i][j-1] - 1)); //pingfang
                    add(3, dis[k-1], -dis[k-1] * (dis[k-1]-1) / 2 * (k-1 - b[i][j-1] - 1)); //dengcha
                }
            }
        }
    }
    printf("%lld\n", ans);
    return 0;
}

```
