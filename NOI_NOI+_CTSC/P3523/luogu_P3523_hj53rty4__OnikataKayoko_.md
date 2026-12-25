先贴上从某个地方拿来的若干倍经验，基本全是一个套路：
- [P3942 将军令](https://www.luogu.com.cn/problem/P3942)
- [P2279 [HNOI2003] 消防局的设立](https://www.luogu.com.cn/problem/P2279)
- [P2899 [USACO08JAN] Cell Phone Network G](https://www.luogu.com.cn/problem/P2899)
- [UVA1218 完美的服务 Perfect Service](https://www.luogu.com.cn/problem/UVA1218)
- [AT_arc116_e [ARC116E] Spread of Information](https://www.luogu.com.cn/problem/AT_arc116_e)

---

首先对答案进行二分，问题转化为判断给定时间内选择 $m$ 个点点燃，能否使所有炸药引爆。

设两个状态 $f,g$，$f_u$ 表示 $u$ 子树内没有覆盖的有炸药的点的最远距离，当点都覆盖时值为 $-\infty$；$g_u$ 表示 $u$ 子树内选择的点的最近距离，当没有点被选择时值为 $\infty$。对于 $u$ 和其儿子 $v$，进行状态转移：

$$f_u=\max(f_v+1),g_u=\max(g_v+1)$$

最后进行几个判断：

1. 当 $u$ 点有炸药时，取 $f_u=\max(f_u,0)$。
2. 当 $f_u+g_u\le\mathrm{mid}$ 时，表明 $u$ 子树内均能被覆盖，使 $f_u=-\infty$。
3. 当 $f_u=\mathrm{mid}$ 时，此时 $u$ 点必须被选择，记录进选择的点数，并使 $f_u=-\infty,g_u=0$。为什么这么选是对的？考虑因为已经 $f_u=\mathrm{mid}$ 了，所以无法选择 $u$ 的祖先，而如果选择 $u$ 子树内的其他结点的话，覆盖祖先的长度会比选择 $u$ 小，这一定是不优的。

最后判断选择的点数是否超过 $m$ 即可，注意当根的 $f$ 不等于 $-\infty$ 时要把根也选上。

```cpp
#include <iostream>
#include <vector>
using namespace std;
const int inf = 0x3f3f3f3f;
const int N = 3e5 + 5;
int n, m, d[N];
vector<int> to[N];
int f[N], g[N], mid = 0, tot = 0;
void dfs(int u, int fa) {
    f[u] = -inf, g[u] = inf;
    for (int v : to[u]) {
        if (v == fa)
            continue;
        dfs(v, u);
        f[u] = max(f[u], f[v] + 1);
        g[u] = min(g[u], g[v] + 1);
    }
    if (g[u] > mid && d[u])
        f[u] = max(f[u], 0);
    if (f[u] + g[u] <= mid)
        f[u] = -inf;
    if (f[u] >= mid) {
        f[u] = -inf;
        g[u] = 0;
        tot++;
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
        cin >> d[i];
    for (int i = 1; i < n; i++) {
        int u, v;
        cin >> u >> v;
        to[u].push_back(v);
        to[v].push_back(u);
    }
    int l = 0, r = n;
    while (l < r) {
        mid = (l + r) >> 1;
        tot = 0;
        dfs(1, 0);
        if (f[1] >= 0)
            tot++;
        if (tot <= m)
            r = mid;
        else
            l = mid + 1;
    }
    cout << l << "\n";
    return 0;
}
```
