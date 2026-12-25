## 前言
这道题的题解不多，而且贴代码的只有一半，而且贴代码的题解的代码也并没有那么好懂，导致我花了一个上午才 AC 了这道题，所以想写一篇相对好懂的题解，防止有人像我一样花费了过多的时间完成这道题。
## 正式开始
稍微吐槽这个题干，明明可以直接说明的经过后翻转颜色，却非要说所谓的价格状况会发生变化，还用了 `可能` 的字眼。简述一下题意：有 $n$ 个点，编号从 $0\sim n-1$，每个点是黑色或者白色，求问如何找到一个环，从环上一个点 $u$ 可以只走异色边（即白色点到黑色点或黑色点到白色点的边）到达环上的点 $v$，$v$ 到 $u$ 有一条同色边（即白色点到白色点或黑色点到黑色点）到达点 $u$，环上有且只有这样一条同色边，且从 0 号点可以只走非环上异色边到点 $u$，这么说看起来有些麻烦，不过应该算是准确的。

来说一下这么描述的原因：
1. 一个环：因为你从白点到黑点，白点会变成黑点，导致你无法回头。
2. 只走异色边，如题干所示。
3. 有且只有一条同色边：这个环应除了一条同色边其他都是异色边，同色边是为了返回环上的出发点（并不特指 0 号点，当然有的时候环上的出发点是 0 号点），白点走过后变成黑点，就需要一个白点返回这个黑点，这就是同色边的用处，这样我们才有一条无限盈利的道路。
4. 0 号点可以只走非环上的异色边到环上出发点（即点 $u$）：因为从 0 号点出发，你要到出发点才能开始走无限盈利的道路。而非环上的是因为环上一部分走了，无法再走，而继续往前走就只有同色边可走了。

既然已经明确要找的情况的特征，现在的问题就是怎么去找到它。我们知道，环上只需要一条同色边，找到满足这个条件的情况条件苛刻，而其他全是异色边的情况或许更好寻找。我们可以想一下，如果异色边全部连上，然后一条条枚举同色边或许更好做。所以我们可以先把异色边全部连上，然后逐一枚举同色边，判断其是否可行。

现在就是如何保证 0 号点可以只走非环上异色边到环上出发点且同色边两端可以只走异色边到达对方，而同色边两端都可以作为出发点，所以只要其中一个满足条件我们就找到满足题意的路径。我们知道，连上异色边的图上与 0 号点相连的点都是 0 号点只走异色边到达的点，只要同色边两端（设为 $u$ 和 $v$）两点都与 0 号点相连就满足条件。而不走环上的点我们可以通过求 LCA 来解决，当前只当 $u$、$v$ 两点的 LCA 是 $u$ 或 $v$ 时，条件才满足，我们可以画图分析：

该图说明为什么 0 号点只能走非环上异色边：
![](https://cdn.luogu.com.cn/upload/image_hosting/nb503hlv.png)

我们看红线走到 $u$ 点，不能返回了但是也不能走同色边，所以无法满足条件，顺带一提： ~~好丑的图。~~

而两个端点有一个是 LCA 的原因也可以知道了：这样才不会走到环上的边：
![](https://cdn.luogu.com.cn/upload/image_hosting/ntsvuk4a.png)

但原题中给出的是图，而求 LCA 的是树，而这个问题就要请到圆方树了，它是处理这些问题的好手，不会的可以先去做一下[铁人两项](https://www.luogu.com.cn/problem/P4630)和[战略游戏](https://www.luogu.com.cn/problem/P4606)。通过圆方树的板子，我们可以将由异色边连起来的图转化成树，然后逐一枚举同色边。

而求 LCA 又出现问题了，可能 $u$ 和 $v$ 是非割点的圆点，这样满足条件但是 LCA 却是它们其中一个连接的方点，而这个问题只要求 LCA 和判断时用的 $u$ 和 $v$ 都是它们连接的方点，我们发现所有圆点（除了 0 号点）变为的方点都是它的父亲，树剖求 LCA 就行了，另外记得特判 $u$ 或 $v$ 是 0 号点的情况（为了方便写代码，下面的代码点的编号都加了 1）。当然也有建完树后没有在点 1 的子树上的点，对于这种直接跳过就行了。

最后谈一嘴清空的问题，这里用 `memset` 会超时，所以有 `for` 循环情况，另外清空是清空所有圆点和方点的数据，只清空 $1\sim n$ 会爆栈。

最后附上丑陋马蜂的代码：
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
#include <cstring>
#define ll long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 200005
#define M 1000000007
using namespace std;

inline ll read()
{
    ll x = 0, f = 1;
    char ch = gr();
    while (ch < '0' || ch > '9')
        ch == '-' ? f = -1, ch = gr() : ch = gr();
    while (ch >= '0' && ch <= '9')
        x = (x << 3) + (x << 1) + (ch ^ 48), ch = gr();
    return x * f;
}

inline void write(ll x)
{
    static int sta[39], top = 0;
    if (x < 0)
        pr('-'), x = -x;
    do
        sta[++top] = x % 10, x /= 10;
    while (x);
    while (top)
        pr(sta[top--] ^ 48);
}

struct Edge
{
    struct edge
    {
        int v, next;
    } e[N << 2];
    int head[N << 1], cnt;
    inline void tdd(int u, int v)
    {
        e[++cnt] = {v, head[u]}, head[u] = cnt;
        e[++cnt] = {u, head[v]}, head[v] = cnt;
    }
} g, t;
int n, m, tp, bcc, cnt, lca;
int dfn[N], low[N], stack[N];
int u[N], v[N], fa[N << 1], sz[N << 1], top[N << 1], bson[N << 1], deep[N << 1];
bool a[N << 1];

void tarjan(int u)
{
    dfn[u] = low[u] = ++cnt;
    stack[++tp] = u;
    for (rnt i = g.head[u]; i; i = g.e[i].next)
    {
        int v = g.e[i].v;
        if (!dfn[v])
        {
            tarjan(v), low[u] = min(low[u], low[v]);
            if (dfn[u] == low[v])
            {
                bcc++;
                while (stack[tp + 1] != v)
                    t.tdd(bcc, stack[tp--]);
                t.tdd(bcc, u );
            }
        }
        else
            low[u] = min(low[u], dfn[v]);
    }
}

void dfs1(int u, int f)
{
    fa[u] = f, sz[u] = 1;
    deep[u] = deep[f] + 1;
    for (rnt i = t.head[u]; i; i = t.e[i].next)
    {
        int v = t.e[i].v;
        if (v == f)
            continue;
        dfs1(v, u);
        sz[u] += sz[v];
        if (sz[v] > sz[bson[u]])
            bson[u] = v;
    }
}

void dfs2(int u, int tp)
{
    top[u] = tp;
    if (!bson[u])
        return;
    dfs2(bson[u], tp);
    for (rnt i = t.head[u]; i; i = t.e[i].next)
    {
        int v = t.e[i].v;
        if (v == fa[u] || v == bson[u])
            continue;
        dfs2(v, v);
    }
}

int get_lca(int u, int v)
{
    while (top[u] != top[v])
    {
        if (deep[top[u]] < deep[top[v]])
            swap(u, v);
        u = fa[top[u]];
    }
    if (deep[u] > deep[v])
        swap(u, v);
    return u;
}

int main()
{
    int time = read();
    cin.tie(0);
    while (time--)
    {
        char ch;
        bool f = 0;
        bcc = n = read(), m = read();
        for (rnt i = 1; i <= n; i++)
            cin >> ch, a[i] = (ch == 'H');
        for (rnt i = 1; i <= m; i++)
        {
            u[i] = read() + 1, v[i] = read() + 1;
            if (a[u[i]] != a[v[i]])
                g.tdd(u[i], v[i]);
        }
        tarjan(1), dfs1(1, 0), dfs2(1, 1);//这里只用处理点 1 的子树
        for (rnt i = 1; i <= m; i++)
        {
            int x = u[i], y = v[i];
            if (a[x] != a[y])
                continue;
            if (!dfn[x] || !dfn[y])//不是点 1 的子树直接跳过
                continue;
            if (x == 1 || y == 1)//特判 1 的情况
            {
                f = 1;
                break;
            }
            x = fa[x];
            y = fa[y];
            lca = get_lca(x, y);
            if (lca == x || lca == y)
            {
                f = 1;
                break;
            }
        }
        if (!f)
            puts("no");
        else
            puts("yes");
        for (rnt i = 1; i <= bcc; i++)//这里要清空 1~bcc 的数据，手写栈也清空
            dfn[i] = 0, bson[i] = 0, stack[i] = 0, g.head[i] = 0, t.head[i] = 0;
        tp = cnt = g.cnt = t.cnt = 0;
    }
    return 0;
}
```

### 感谢您的观看！
