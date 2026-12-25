### 一个简单的方法
我们看到题目给的是图以及求点和边是否是必经的，就可以想到用圆方树。判断询问二更为轻松，只用求 $A$ 和 $B$ 两点的 LCA，每次跳重链时判断 $C$ 是否是在这条重链上就行了，如果是输出 `no`，不要搞反了。

而询问一可能处理要棘手一点，要求一条边是不是必经的，我们可以先判断 $G_1$ 和 $G_2$ 是否在路径上，如果都在，我们再寻找两点共同连接的方点，提前在 `tarjan` 缩点时保存每个方点所连的点的个数，如果该方点个数为 2，就说明它只连接了 $G_1$、$G_2$，那么这条路就是必经的，不然个数大于三，就总会有其他路径可以不走这条边，这是点双的性质之一，而仅仅两个点相连也会有方点我 `tarjan` 写法的不同，不过这么写要方便很多。两点相连的方点就是时间戳较大者的父亲。满足两点在路径上且边为必经边才能输出 `no`。

最后是代码：
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <map>
#include <cstring>
#define ll long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 400005
#define M 1000000007
using namespace std;

char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int read()
{
    int x=0,f=1;
    char ch=nc();
    while(ch<48||ch>57)
    {
        if(ch=='-')
            f=-1;
        ch=nc();
    }
    while(ch>=48&&ch<=57)
        x=(x<<3)+(x<<1)+(ch^48),ch=nc();
   	return x*f;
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
int n, m, q, u, v, tp, bcc, cnt, lca, tot;
int dfn[N], low[N], stack[N];
int w[N], fa[N], sz[N], top[N], bson[N], deep[N];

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
                    t.tdd(stack[tp--], bcc), w[bcc]++;
                t.tdd(u, bcc), w[bcc]++;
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
    dfn[u] = ++tot;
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

bool get_lca(int a, int b, int x, int y)
{
    int ansx = 0, ansy = 0, answ = 0;
    while (top[a] != top[b])
    {
        if (deep[top[a]] < deep[top[b]])
            swap(a, b);
        if (dfn[x] >= dfn[top[a]] && dfn[x] <= dfn[a])
            ansx = 1;
        if (dfn[y] >= dfn[top[a]] && dfn[y] <= dfn[a])
            ansy = 1;
        a = fa[top[a]];
    }
    if (deep[a] > deep[b])
        swap(a, b);
    if (dfn[x] >= dfn[a] && dfn[x] <= dfn[b])
        ansx = 1;
    if (dfn[y] >= dfn[a] && dfn[y] <= dfn[b])
        ansy = 1;
    if (dfn[x] < dfn[y])
        swap(x, y);
    if (w[fa[x]] == 2)
        answ = 1;
    return (ansx&&ansy&&answ);
}

bool get_lca(int a, int b, int x)
{
    int ans = 0;
    while (top[a] != top[b])
    {
        if (deep[top[a]] < deep[top[b]])
            swap(a, b);
        if (dfn[x] >= dfn[top[a]] && dfn[x] <= dfn[a])
            ans = 1;
        a = fa[top[a]];
    }
    if (deep[a] > deep[b])
        swap(a, b);
    if (dfn[x] >= dfn[a] && dfn[x] <= dfn[b])
        ans = 1;
    return ans;
}

int main()
{
    bcc = n = read(), m = read();
    for (rnt i = 1; i <= m; i++)
        u = read(), v = read(), g.tdd(u, v);
    tarjan(1), dfs1(1, 0), dfs2(1, 1);
    q = read();
    for (rnt i = 1; i <= q; i++)
        switch (read())
        {
            case 1:
                u = read(), v = read();
                if (get_lca(u, v, read(), read()))
                    puts("no");
                else
                    puts("yes");
                break;
            case 2:
                u = read(), v = read();
                if (get_lca(u, v, read()))
                    puts("no");
                else
                    puts("yes");
                break;
        }
    return 0;
}
```
### 感谢您的观看！
