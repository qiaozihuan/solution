树形 dp。

设 $f_{i, j}$ 表示只考虑 $i$ 子树所有点到父节点的边，从 $\mathit{fa}_i$ 向下走，走 $j + 1$ 步（或者走不到这么多步）一定有重复颜色的最大颜色数量。初始值即对于所有叶子 $v$，$f_{v, j} = 1$。

考虑在点 $u$ 处合并。设所有儿子的链长（即状态下标中的 $j$）为 $a_1, \dots, a_t$，并且假设 $a_1 \ge a_2 \ge \dots \ge a_t$。若 $a_1 + a_2 \lt k$，那么显然它们之间的颜色可以互异。若 $a_1 + a_2 \ge k$，可以发现让 $1, 2$ 到 $u$ 之间的边同色是最优的。因为别的层边的数量肯定比直接相连的 $1$ 条要多。

进一步，设 $a_1 + a_j \ge k \gt a_1 + a_{j + 1}$，则最优策略为 $1, \dots, j$ 到 $u$ 的颜色都要相同，剩下的可以随意。

接下来考虑 $u$ 到父节点的边：

- 与所有子节点边颜色都不一样，那么转移到 $f_{i, a_1 + 1}$。这一类可以通过枚举 $a_1$ 来快速转移。
- 与 $a_1$ 相同，转移到 $f_{i, a_{j + 1} + 1}$。这一类可以枚举 $a_{j + 1}$ 来快速转移。

总复杂度 $O(nk)$。

:::success[[Code](https://www.luogu.com.cn/record/282034123)]{open}

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 100005
#define MAXM 35

vector<int> e[MAXN];

int n, k;

int f[MAXN][MAXM];

void dfs(int p, int fa)
{
    {
        auto it = find(e[p].begin(), e[p].end(), fa);
        if (it != e[p].end())
        {
            e[p].erase(it);
        }
    }
    if (e[p].empty()) // leaf
    {
        for (int i = 1; i < k; i++)
        {
            f[p][i] = 1;
        }
        return;
    }
    for (int u : e[p])
    {
        dfs(u, p);
    }
    // case 1: a1 + 1
    for (int i = 1; i < k - 1; i++)
    {
        int d = min(k - i - 1, i);
        int su[2] = {1, -n};
        for (int u : e[p])
        {
            su[1] = max({su[1] + f[u][i] - 1, su[0] + f[u][i], su[1] + f[u][d]});
            su[0] += f[u][d];
        }
        f[p][i + 1] = su[1];
    }
    // case 2: aj + 1
    for (int j = 0; j < k - 1; j++)
    {
        int d = k - j - 1;
        if (d <= j)
        {
            break;
        }
        int su[2] = {0, -n};
        for (int u : e[p])
        {
            su[1] = max({su[1] + f[u][d] - 1, su[0] + f[u][d], su[1] + f[u][j]});
            su[0] += f[u][j];
        }
        f[p][j + 1] = max(f[p][j + 1], su[1]);
    }
    for (int i = 1; i < k; i++)
    {
        f[p][i] = max(f[p][i], f[p][i - 1]);
    }
}

int main()
{
    cin >> n >> k;
    for (int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    if (n == 1)
    {
        cout << "0\n";
        return 0;
    }
    if (k == 1)
    {
        clog << "???????\n";
        return 123;
    }
    for (int u : e[1])
    {
        dfs(u, 1);
    }
    int res = 0;
    for (int i = 1; i < k; i++)
    {
        int d = min(k - 1 - i, i);
        int su[2] = {0, 0};
        for (int u : e[1])
        {
            su[1] = max({su[1] + f[u][i] - 1, su[0] + f[u][i], su[1] + f[u][d]});
            su[0] += f[u][d];
        }
        res = max(res, su[1]);
    }
    cout << res << '\n';
    return 0;
}
```

:::
