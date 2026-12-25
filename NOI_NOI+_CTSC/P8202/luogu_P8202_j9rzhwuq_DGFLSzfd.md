## 题意
在给定一棵包含 $n$ 个节点的树和 $m$ 种可选颜色的前提下，求满足以下条件的**树的染色方案数**（结果对 $998244353$ 取模）：

1. 每个节点都必须染上 $m$ 种颜色中的某一种。
2. 树中任意一条边连接的两个相邻节点，颜色**不能相同**。
3. 任何一种颜色在整棵树中被使用的总次数不能超过 $\lfloor\frac{n}{3}\rfloor + 1$ 次。

## 思路
观察题意其实很容易往树形 DP 和容斥方向思考。


我们可以先退一步想如果没有颜色使用次数的限制，应该怎么算方案？  
这是个基础的树上染色问题。根节点有 $m$ 种选法，它的子节点为了和它不同，有 $m-1$ 种选法。总方案数就是：
$$\mathrm{Total}=m(m-1)^{n-1}$$

那么现在考虑如何减去不合法的情况。

由于 $m \le 10^6$，一般的容斥复杂度是不可接受的，这进而引导我们思考题目的条件是否可以推导出一些限制。  

根据颜色的使用次数限制条件可以发现：在一棵只有 $n$ 个节点的树上，**最多只会有 2 种颜色同时超限。**  
如果是 3 种颜色同时不合法，那么它们在树上的总出现次数至少是：
$$3\lfloor \frac{n}{3} \rfloor + 6 \ge (n - 2) + 6 = n + 4 > n$$
这与 $n$ 个节点的条件相矛盾了。

根据容斥原理：
$$Ans = \text{任意染色的方案数} - \sum \text{指定 1 种颜色超限的方案数} + \sum \text{指定 2 种颜色超限的方案数}$$

因为所有颜色是**对称**的，我们可以进一步化简：
$$Ans = Total - \binom{m}{1} \times (\text{某 1 种特定颜色超限方案}) + \binom{m}{2} \times (\text{某 2 种特定颜色超限方案})$$


对于 $1$ 种特定颜色超限（记为颜色 A）可以设 $f[u][i][0/1]$ 表示在 $u$ 的子树中，颜色 A 出现了 $i$ 次的方案数。$0$ 表示节点 $u$ 染了颜色 A，$1$ 表示节点 $u$ 染了“其他颜色”中的某一种。

对于计算 $2$ 种特定颜色超限（记为颜色 A 和颜色 B）可以设 $g[u][i][j][0/1/2]$ 表示在 $u$ 的子树中，颜色 A 出现 $i$ 次，颜色 B 出现 $j$ 次的方案数。$0$ 表示节点 $u$ 染了颜色 A，$1$ 表示节点 $u$ 染了颜色 B，$2$ 表示点 $u$ 染了“其他颜色”中的某一种。

观察上述状态定义不难发现，这个 DP 的本质其实就是经典的树形背包模型。可以将特定颜色在子树中使用的次数视为背包的“体积”，此时转移的逻辑是显然的，此处不再赘述。

## 时间复杂度
复杂度瓶颈主要在于“某 2 种特定颜色超限方案”的计算。树形背包在运算时，其实等同于在树上选出 4 个点的组合，实际运算次数的上限是 $\binom{n}{4}$。对于 $n=100$ 来说，$\binom{100}{4} \approx 3.9 \times 10^6$，足够在时间限制内通过。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 105, P = 998244353;
int n, m, K, sz[N];
int f[N][N][2];    // f[u][i][0/1]: 以u为根，指定颜色A出现i次。0代表u染颜色A，1代表u染其他(m-1种等价)
int g[N][N][N][3]; // g[u][i][j][0/1/2]: 指定颜色A出现i次, B出现j次。0代表u染A，1代表u染B，2代表u染其他(m-2种等价)
int tf[N][2], tg[N][N][3];

vector<int> e[N];

ll qpow(ll a, ll b)
{
    ll res = 1;
    while (b > 0)
    {
        if (b & 1)
            res = res * a % P;
        a = a * a % P;
        b >>= 1;
    }
    return res;
}
void dfs(int u, int p)
{
    sz[u] = f[u][1][0] = f[u][0][1] = g[u][1][0][0] = g[u][0][1][1] = g[u][0][0][2] = 1;

    ll c1 = m - 1, c2 = m - 2, c3 = m - 3;
    for (int v : e[u])
    {
        if (v == p)
            continue;
        dfs(v, u);

        memset(tf, 0, sizeof(tf));
        memset(tg, 0, sizeof(tg));

        for (int i = 0; i <= sz[u]; i++)
        {
            for (int j = 0; j <= sz[v]; j++)
            {
                tf[i + j][0] = (tf[i + j][0] + 1ll * f[u][i][0] * f[v][j][1] % P * c1) % P;
                tf[i + j][1] = (tf[i + j][1] + 1ll * f[u][i][1] * (f[v][j][0] + 1ll * f[v][j][1] * c2 % P)) % P;
            }
        }

        for (int i = 0; i <= sz[u]; ++i)
            for (int j = 0; i + j <= sz[u]; ++j)
                for (int x = 0; x <= sz[v]; ++x)
                    for (int y = 0; x + y <= sz[v]; ++y)
                    {
                        ll w0 = (g[v][x][y][1] + 1ll * g[v][x][y][2] * c2) % P;
                        ll w1 = (g[v][x][y][0] + 1ll * g[v][x][y][2] * c2) % P;
                        ll w2 = (g[v][x][y][0] + g[v][x][y][1] + 1ll * g[v][x][y][2] * c3) % P;

                        tg[i + x][j + y][0] = (tg[i + x][j + y][0] + 1ll * g[u][i][j][0] * w0) % P;
                        tg[i + x][j + y][1] = (tg[i + x][j + y][1] + 1ll * g[u][i][j][1] * w1) % P;
                        tg[i + x][j + y][2] = (tg[i + x][j + y][2] + 1ll * g[u][i][j][2] * w2) % P;
                    }

        sz[u] += sz[v];
        memcpy(f[u], tf, sizeof(tf));
        memcpy(g[u], tg, sizeof(tg));
    }
}
int main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin >> n >> m;

    for (int i = 1, u, v; i < n; i++)
    {
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }

    if (n == 1)
        return cout << m % P << "\n", 0;

    K = n / 3 + 1;
    dfs(1, 0);

    ll A = 0, B = 0;

    for (int i = K + 1; i <= n; i++)
    {
        A = (A + f[1][i][0] + 1ll * f[1][i][1] * (m - 1)) % P;
        for (int j = K + 1; j <= n; j++)
            B = (B + g[1][i][j][0] + g[1][i][j][1] + 1ll * g[1][i][j][2] * (m - 2)) % P;
    }

    ll res = (1ll * m * qpow(m - 1, n - 1) - 1ll * m * A) % P;
    res = (res + 1ll * m * (m - 1) / 2 % P * B) % P;
    res = (res + P) % P;

    cout << res;

    return 0;
}
```
