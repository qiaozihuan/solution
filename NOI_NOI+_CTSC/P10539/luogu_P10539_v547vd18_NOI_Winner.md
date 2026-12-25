本文介绍的是一种不确定性做法，但它是一种在考场上能够容易想到且容易拿分的解法。

我们考虑依次处理 $X$ 的每一位。假设当前枚举到第 $i$ 位，我们分配 $2c$ 个节点给它，设它们分别为 $a_1,a_2,a_3,\cdots,a_c$ 和 $b_1,b_2,b_3,\cdots,b_c$。如果第 $i$ 位为 $1$，就将 $a_1$ 和 $b_1$ 连边，$a_2$ 和 $b_2$ 连边，以此类推。如果第 $i$ 位为 $0$，就不用处理。最后剩下的边随机连，但是要注意不能将编号相邻的两个节点连边。在 Bob 的程序中我们判断这 $c$ 对节点中是否存在一对有边相连的。如果有，那么这一位为 $1$，否则为 $0$。我们可以取 $c=40$。

由题意发现每条边被删除的概率不到 $\frac{1}{2}$，所以出错的概率很小。我们还可以生成完树后将点的编号加密（也就是重新排列），在 Bob 的程序开始时解密，进一步减小被卡的风险。

`Alice.cpp` 代码示例：
```cpp
#include "Alice.h"
#include <vector>
#include <random>
#include <ctime>

using namespace std;

using ll = long long;
constexpr int n = 4800;
int fa[n + 5];              // 并查集
mt19937 rnd(time(nullptr));

int get(int x)
{
    if (x == fa[x])
        return x;
    return fa[x] = get(fa[x]);
}

vector<pair<int, int>> Alice()
{
    ll x = setN(n);
    for (int i = 1; i <= n; i++)
        fa[i] = i;
    
    vector<pair<int, int>> ans;
    for (int bit = 0; bit < 60; bit++)
        if (x >> bit & 1)
            for (int i = 1; i <= 80; i += 2)
            {
                int x = bit * 80 + i, y = bit * 80 + i + 1;
                int fx = get(x), fy = get(y);
                fa[fx] = fy;
                ans.emplace_back(x, y);
            }

    while (ans.size() < n - 1)
    {
        int x, y;
        do
        {
            x = rnd() % n + 1;
            y = rnd() % n + 1;
            if (x > y)
                swap(x, y);
        } while (x == y || y == x + 1 || get(x) == get(y));
        fa[get(x)] = get(y);
        ans.emplace_back(x, y);
    }

    for (auto& [x, y] : ans)   // 加密
    {
        x = (x + 1736) % n + 1;
        y = (y + 1736) % n + 1;
    }
    return ans;
}
```

`Bob.cpp` 代码示例：
```cpp
#include "Bob.h"
#include <vector>
#include <utility>

using namespace std;

using ll = long long;
constexpr int n = 4800;
bool g[n + 5][n + 5];

ll Bob(vector<pair<int, int>> v)
{
    for (auto [x, y] : v)    // 解密
    {
        x = (x - 1 + n - 1737) % n + 1;
        y = (y - 1 + n - 1737) % n + 1;
        g[x][y] = g[y][x] = true;
    }

    ll ans = 0;
    for (int bit = 0; bit < 60; bit++)
    {
        bool flag = false;
        for (int i = 1; i <= 80; i += 2)
            if (g[bit * 80 + i][bit * 80 + i + 1])
            { flag = true; break; }
        if (flag)
            ans |= 1ll << bit;
    }
    return ans;
}
```
