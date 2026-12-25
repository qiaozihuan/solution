:::info[费用流]

建立源点 $s$ 和汇点 $t$，一个容易想到的建图就是:

+ 对于每个 $p_i$，$s$ 向 $p_i$ 连容量为 $1$ 费用为 $0$ 的边。

+ 对于每个点 $i$，$i$ 向 $t$ 连容量为 $c_i$ 费用为 $0$ 的边。

+ 对于每个点 $i$，$i$ 向 $\lfloor\frac{i}{2}\rfloor$ 连容量为 $\operatorname{inf}$ 费用为 $1$ 的双向边。

然后直接跑最小费用最大流即可，无法通过。

:::

:::info[模拟费用流]

考虑逐个加入 $p_i$ 然后模拟增广的过程。

设 $g_i,f_i$ 分别表示 $i$ 子树内距离 $i$ 最近的 $j$ 满足 $c_j>0$，$i$ 和 $g_i$ 的距离。

增广的时候不妨从 $p_i$ 暴力向上跳，由于是完全二叉树那么至多跳 $O(\log n)$ 次，找到距离 $i$ 最近的合法点后，暴力改变两点之间的路径的流量和边权即可，同时要维护 $f,g$，注意这里更新要更新到根节点。

综上，我们得到了一个 $O(n\log n)$ 的算法。

:::


:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
#define ls rt << 1
#define rs rt << 1 | 1
const int N = 2e5 + 7;
const int inf = 1e18;
int n, m, A[N], f[N], g[N], c[N];
inline int cf(int x)
{ // x结点向上跳的代价
    if (c[x] < 0)
        return -1;
    return 1;
}
inline int cs(int y)
{ // 从y的父亲到y的代价
    if (c[y] <= 0)
        return 1;
    return -1;
}
inline void pushup(int rt)
{
    f[rt] = inf, g[rt] = -1;
    if (A[rt] > 0)
    {
        f[rt] = 0;
        g[rt] = rt;
    }
    if ((ls) <= n)
    {
        if (f[rt] > f[ls] + cs(ls))
        {
            f[rt] = f[ls] + cs(ls);
            g[rt] = g[ls];
        }
    }
    if ((rs) <= n)
    {
        if (f[rt] > f[rs] + cs(rs))
        {
            f[rt] = f[rs] + cs(rs);
            g[rt] = g[rs];
        }
    }
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
        cin >> A[i];
    for (int i = n; i >= 1; i--)
        pushup(i);
    int res=0;
    while (m--)
    {
        int u;
        cin >> u;
        int mn = inf, id = -1;
        for (int v = u, t = 0; v; t += cf(v), v >>= 1ll){
            if (mn > f[v] + t)
            {
                mn = f[v] + t;
                id = v;
            }
        }
        res += mn;
        for (int v = u; v != id; v >>= 1ll)
            c[v]++, pushup(v);
        A[g[id]]--;
        for (int v = g[id]; v != id; v >>= 1ll)
            c[v]--, pushup(v);
        for (int v = id; v; v >>= 1ll)
            pushup(v);
        cout << res << " ";
    }
}
```
:::
