## 题意解释
简单来说就是让你去找重点发展城市路径上的必经的非重点发展城市，再加上重点发展城市的个数，所有城市个数减去这个数就是答案了。既然是从图上找必经点，我们可以自然地想到圆方树，路径上经过的圆点就是必经点了（毕竟重点发展城市的路径上本身也算必经点）。

## 错误方法一
找必经点我们也会想到另一道题，作为圆方树的经典例题，它的出场率可不低：[战略游戏](https://www.luogu.com.cn/problem/P4606)。所以我当初直接拿战略游戏的树剖线段树实现区间推平求和的代码改了一下就提交了，结果[ T 飞了](https://www.luogu.com.cn/problem/P4606)。然后一看，两道题数据大小差不多，但是本题时限是战略游戏的五分之一（但是不至于差这么多吧……）。所以我们要用更快的方式。

## 错误方法二
没错，这个方法还是会[ T 飞](https://www.luogu.com.cn/record/216149795)，但是正解需要这个方法。我们先求出从 1 号点到每个点（例如点 $u$）经过的圆点个数 `d[u]`，然后按时间戳把各个重点发展城市从小到大排序，求出每两个排序后相邻的点之间的圆点个数，这可以用 `d[u]+d[v]-2*d[lca]` 算出，最后再加上第一个点到最后一个点路径上的圆点个数，我们发现除了第一个点和最后一个点的 LCA 可能是圆点但没被算入，其他圆点都被算了两次，将得出的数除以二，如果第一个点和最后一个点的 LCA 是圆点就加上一。这就是所有的必经点，拿所有点的个数减去它就得到答案了。

## 正确做法
对于这道题，我们发现每次询问与上一次重点发展城市的个数只差距一个，而且其他不变。比起[战略游戏](https://www.luogu.com.cn/problem/P4606)每次询问都不同要好得多（这应该也是时限小的原因）。所以我们可以这个性质来解决这道题。

我们先考虑加点和删点的区别，为了方便维护重点发展城市的个数，我们使用 `set` 来维护，这样还可以帮我们依照时间戳来排序。然后我们发现删点相较于加点就是把减去的贡献改为加上，加上的贡献改为减去就行了，所以我们只要在执行加减贡献的函数再传个参 $f$，使它加点时为 1，删点时为 -1。

接下来考虑怎么计算加点产生和减少的贡献（删点同理），这里要用到分类讨论，假如加入后只有一座重点发展城市，那么产生的贡献只有它自己。否则如果它是 `set` 的开头，即它是时间戳最小的数，他需要加上与第二小的数产生的贡献和最后一个数产生的贡献，第二小的数和最后一个数产生的贡献也要减去。如果是结尾那也差不多。而如果是中间的一个数，就减去它前一个和后一个数产生的贡献，在加上自身分别与前一个数和后一个数产生的贡献。

另外注意还要用一个变量储存第一个数和最后一个数的 LCA 是否是圆点，为了格式好看（虽然也没多好看），这里判断只有一个重点发展城市并没有直接返回，而是修改了这个变量（~~毕竟不修改总会错，而且这个函数没有返回值~~），记得每次算第一个和最后一个点贡献是也要修改这个变量的值，另外别忘了乘上 $f$ 以及贡献算前加点，算完才删点，还有 `set` 的 `end()` 返回的不是最后一个数，要用 `rbegin()`，但它又不能拿来比较。

奉上我丑陋的代码：
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <set>
#include <cstring>
#define ll long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 400005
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
int n, m, q, u, v, tp, ans, ans1, bcc, cnt, lca, tot;
int dfn[N], low[N], stack[N];
int a[N], d[N], fa[N], sz[N], to[N], top[N], bson[N], deep[N];
set<int> st;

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
            if (low[v] == dfn[u])
            {
                bcc++;
                while (stack[tp + 1] != v)
                    t.tdd(stack[tp--], bcc);
                t.tdd(u, bcc);
            }
        }
        else
            low[u] = min(low[u], dfn[v]);
    }
}

void dfs1(int u, int f)
{
    d[u] = d[f] + (u <= n);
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
    dfn[u] = ++tot;
    to[tot] = u;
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

int get_lca(int a, int b)
{
    while (top[a] != top[b])
    {
        if (deep[top[a]] < deep[top[b]])
            swap(a, b);
        a = fa[top[a]];
    }
    if (deep[a] > deep[b])
        swap(a, b);
    return a;
}

void work(int x, int f)
{
    if (a[x])//算前加点
        st.insert(dfn[x]);
    auto now = st.find(dfn[x]);
    if (now == st.begin())//如果是开头
        if (st.size() != 1)//不止一个
        {
            auto rs = next(now);
            int u = to[*now], v = to[*rs];
            ans += (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f;
            v = to[*st.rbegin()];
            ans += (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f, ans1 += (get_lca(u, v) <= n) * f;
            u = to[*rs];
            ans -= (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f, ans1 -= (get_lca(u, v) <= n) * f;
        }
        else//只有一个
            ans1 += 1 * f;
    else if (next(now) == st.end())//如果是结尾
    {
        auto ls = prev(now);
        int u = to[*ls], v = to[*now];
        ans += (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f;
        u = to[*st.begin()];
        ans += (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f, ans1 += (get_lca(u, v) <= n) * f;
        v = to[*ls];
        ans -= (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f, ans1 -= (get_lca(u, v) <= n) * f;
    }
    else//是中间的数
    {
        auto ls = prev(now), rs = next(now);
        int u = to[*ls], v = to[*rs], w = to[*now];
        ans -= (d[u] + d[v] - 2 * d[get_lca(u, v)]) * f;
        ans += (d[u] + d[w] - 2 * d[get_lca(u, w)]) * f;
        ans += (d[v] + d[w] - 2 * d[get_lca(v, w)]) * f;
    }
    if (!a[x])//算完删点
        st.erase(st.find(dfn[x]));
}

int main()
{
    bcc = n = read(), m = read(), q = read();
    for (rnt i = 1; i <= m; i++)
        u = read(), v = read(), g.tdd(u, v);
    tarjan(1), dfs1(1, 0), dfs2(1, 1);
    for (rnt i = 1; i <= q; i++)
    {
        u = read();
        a[u] ^= 1;
        if (a[u])//添加
            work(u, 1);
        else//删除
            work(u, -1);
        write(n - ans / 2 - ans1), pr(10);
    }
    return 0;
}
```
顺带一提，这道题也有大佬写了线段树做法，但这个方法跑的更快。

### 感谢您的观看！
