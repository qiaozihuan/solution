容易想到二分答案。

我们可以直接二分答案，令 $ c_i = [a_i \ge mid] $，这样序列可以转化为 01 序列，当操作后最终剩下的是 1，即表示答案 $\ge mid$。

---

设序列中  
- $cnt0 = 0$ 的数量  
- $cnt1 = 1$ 的数量  

讨论如下：

### 情况一：$cnt1 > cnt0$  
只需要分割成两个序列，第一个序列为**前缀中第一个满足**
$ cnt1 = cnt0 $ 的即可。  
这样能保证对方无论怎么保留，先手必胜。

---

### 情况二：$cnt1 < cnt0$  
先手无论怎么切割，对方都可以拿到 $cnt1 < cnt0$ 的部分。  
这与情况一类似，最终结果是先手无论如何操作都会失败。

---

### 情况三：$cnt1 = cnt0$  
先手可以将序列分割出**前缀中第一个满足**  
$ cnt1 = cnt0 $ 的部分。  

- 如果后手选择前者，就一定会陷入 $cnt1 > cnt0$ 的情况，此时先手必胜。  
- 因此，只需要统计**有多少个前缀满足 $cnt1 = cnt0$** ：  
  - 若数量为偶数，先手必胜  
  - 若数量为奇数，先手必败


```cpp
#include <bits/stdc++.h>
// #define int long long
using namespace std;
namespace Cosh_X
{
    typedef pair<int, int> PII;
    typedef long long ll;
    typedef unsigned long long ull;
    const int N = 52;
    inline int read()
    {
        int x = 0, f;
        char ch = ' ';
        while (!isdigit(ch) && ch != '-')
            ch = getchar();
        f = (ch == '-' ? (ch = getchar(), -1) : 1);
        while (isdigit(ch))
        {
            x = (x << 1) + (x << 3);
            x += ch - '0';
            ch = getchar();
        }
        return x * f;
    }
}
using namespace Cosh_X;
int mp[N][N];
int n, m;
int dis[300][300];
inline void link(int u, int v, int w)
{
    dis[u][v] = min(dis[u][v], w), dis[v][u] = min(dis[v][u], w);
}
signed main()
{
    // freopen("path.in", "r", stdin);
    // freopen("path.out", "w", stdout);
    m = read(), n = read();
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            mp[i][j] = ((i - 1) * n) + j;
        }
    }
    memset(dis, 0x3f, sizeof dis);
    for (int i = 1; i <= n * n; i++)
        dis[i][i] = 0;
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            link(mp[i][j], mp[i + 1][j], 1);
            link(mp[i][j], mp[i][j + 1], 1);
        }
    }
    for (int i = 1; i <= m; i++)
    {
        int a = read(), b = read(), c = read(), d = read();
        link(mp[a][b], mp[c][d], abs(a - c) + abs(b - d) - 1);
    }
    for (int u = 1; u <= n * n; u++)
    {
        for (int v = 1; v <= n * n; v++)
        {
            for (int k = 1; k <= n * n; k++)
            {
                dis[u][v] = min(dis[u][v], dis[u][k] + dis[k][v]);
            }
        }
    }
    int ans = 0;
    for (int u = 1; u <= n * n; u++)
    {
        for (int v = u + 1; v <= n * n; v++)
        {
            if (dis[u][v] == 0x3f3f3f3f)
                dis[u][v] = 0;
            ans += dis[u][v];
        }
    }
    cout << ans;
    return 0;
}
```
