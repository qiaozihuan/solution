一道动态维护割点的题，完成它您就可以去做[ EntropyIncreaser 与 动态图](https://www.luogu.com.cn/problem/P5489)了。根据题意，我们发现，前两个操作就是 LCT 的模版，我们在于第三个，我们发现，驱魔清除的所谓的崩坏能是路径上的关键点的（~~废话~~），而其他点是不清除的。我们可以发现，如果不是动态加边和强制在线，而是先把边都建好，再逐一修改和查询，这就是圆方树的板子，只需要让方点点权为 0，就可以线段树维护区间求和、查询和推平了。

而有动态加边，我们要用 LCT 解决这个问题，我们会发现差不多，问题是怎么做到动态构建圆方树，其实这并不难，只要建边时判断两点的根相同（记得先判自环），如果是，就用 `split()` 将 $y$ 移到所在树的根，然后 `dfs` 让每个节点连接方点即可，每个方点都要新建一个节点。

```
void dfs(int u, int f)
{
    if (!u)
        return;
    fa(u) = f;
    push_down(u);//这里要记得下传
    dfs(lc(u), f);
    dfs(rc(u), f);
    lc(u) = rc(u) = 0;
    push_up(u);
}

void link(int u, int v)
{
    if (u == v)
        return;
    make_root(u);
    if (find_root(v) != u)
        fa(u) = v;
    else
        k++, split(u, v), dfs(v, k);
}
```

这样 $y$ 的其他儿子与 $y$ 的链会变成虚链， $x\sim y$ 的 splay 上的点都会与方点相连，$x$ 没有儿子，$y$ 没有父亲，其他点的父亲和儿子都连接了方点，所以这样连并不会造成什么其他的影响。

至于查询也不难，特判两点不连通的情况输出 0，否则仍然 `split()` 一次，输出 $y$ 的点权总和，记得打上区间推平标记。

代码：
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#define ll long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 500005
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
#define fa(x) s[x].fa
#define lc(x) s[x].ch[0]
#define rc(x) s[x].ch[1]
#define is_root(x) (lc(fa(x))==x||rc(fa(x))==x)

struct tree
{
    int ch[2];
    int fa, tag, tag2;
    ll w, sum;
} s[N << 1];
int n, m, u, v, k;
ll last;

inline const void decode(int &x)
{
    x ^= last % n;
    if (x > n)
        x %= n;
    if (!x)
        x = 1;
}

inline void push_up(int u)
{
    s[u].sum = s[lc(u)].sum + s[rc(u)].sum + s[u].w;
}

inline void push_down(int u)
{
    if (s[u].tag)
    {
        swap(lc(u), rc(u));
        s[lc(u)].tag ^= 1;
        s[rc(u)].tag ^= 1;
        s[u].tag = 0;
    }
    if (s[u].tag2)
    {
        s[lc(u)].tag2 = s[rc(u)].tag2 = 1;
        s[lc(u)].w = s[lc(u)].sum = 0;
        s[rc(u)].w = s[rc(u)].sum = 0;
        s[u].tag2 = 0;
    }
}

void push_all(int u)
{
    if (is_root(u))
        push_all(fa(u));
    push_down(u);
}

inline void rotate(int x)
{
    int y = fa(x), z = fa(y);
    bool k1 = rc(y) == x, k2 = rc(z) == y;
    if (is_root(y))
        s[z].ch[k2] = x;
    fa(x) = z;
    s[y].ch[k1] = s[x].ch[k1 ^ 1];
    fa(s[x].ch[k1 ^ 1]) = y;
    s[x].ch[k1 ^ 1] = y;
    fa(y) = x;
    push_up(y), push_up(x);
}

void splay(int x)
{
    push_all(x);
    while (is_root(x))
    {
        int y = fa(x), z = fa(y);
        if (is_root(y))
            (rc(y) == x)^(rc(z) == y) ? rotate(x) : rotate(y);
        rotate(x);
    }
}

void access(int x)
{
    for (rnt y = 0; x; y = x, x = fa(x))
    {
        splay(x);
        rc(x) = y;
        push_up(x);
    }
}

void make_root(int u)
{
    access(u);
    splay(u);
    s[u].tag ^= 1;
}

int find_root(int u)
{
    access(u);
    splay(u);
    while (lc(u))
        push_down(u), u = lc(u);
    splay(u);
    return u;
}

void split(int u, int v)
{
    make_root(u);
    access(v);
    splay(v);
}

void dfs(int u, int f)
{
    if (!u)
        return;
    fa(u) = f;
    push_down(u);
    dfs(lc(u), f);
    dfs(rc(u), f);
    lc(u) = rc(u) = 0;
    push_up(u);
}

void link(int u, int v)
{
    if (u == v)
        return;
    make_root(u);
    if (find_root(v) != u)
        fa(u) = v;
    else
        k++, split(u, v), dfs(v, k);
}

void modify(int u, int v)
{
    splay(u);
    s[u].w += v;
    push_up(u);
}

int main()
{
    k = n = read(), m = read();
    for (rnt i = 1; i <= m; i++)
        switch (read())
        {
            case 1:
                u = read(), v = read();
                decode(u), decode(v);
                link(u, v);
                break;
            case 2:
                u = read(), v = read();
                decode(u), decode(v);
                modify(u, v);
                break;
            case 3:
                u = read(), v = read();
                decode(u), decode(v);
                if (find_root(u) != find_root(v))
                    last = 0;
                else
                {
                    split(u, v);
                    last = s[v].sum;
                    s[v].w = s[v].sum = 0;
                    s[v].tag2 = 1;
                }
                write(last), pr(10);
                break;
        }
    return 0;
}
```
### 感谢您的观看！
