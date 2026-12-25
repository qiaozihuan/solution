一道 LCT 的练习题，对于建多棵 LCT 维护信息有一定的启发性。

首先，看到题目范围，最多有十个颜色，每个颜色都有相当独立的操作，那怎么办？建十棵 LCT 呗！然后改边颜色就相当于把原来边颜色对应的 LCT 上删掉这条边，在现在边颜色对应的 LCT 上加入这条边，另外特别注意加入与原来颜色相同的边的情况。

## 具体操作
### 〇：
把所有 LCT 上的 $x$ 转到树根，然后改点权，不要忘了 `push_up()`。
### 一：
先判断是否有边，这里用了 `map` 但是有颜色为 0 的边，所以全部加一，然后判断是否是同色改同色，然后用数组装每个节点每个颜色连了几条边判断条件一，在连边时判断是否连通（特判防的就是这个，同色改同色会判定成不满足条件二），最后成功再删边，改 `map` 和数组。
### 二：
维护最大值，然后判断两点是否连通（不是有边），是就输出值，否就 `puts("-1")`。

然后你就可以 AC 一道紫题。

给出（丑陋的）代码：
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <map>
#define ll long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 100005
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
int n, m, q, u, v, k, c, color;
int w[N], num[N][11];

struct bu_shi_ge_men_ni_rang_wo_kai_ji_ke_LCT
{
#define fa(x) s[x].fa
#define lc(x) s[x].ch[0]
#define rc(x) s[x].ch[1]
#define is_root(x) lc(fa(x))==x||rc(fa(x))==x
    struct tree
    {
        int ch[2];
        int fa, tag;
        int max;
    } s[N << 1];
    inline void push_up(int u)
    {
        s[u].max = w[u];
        s[u].max = max(s[u].max, max(s[lc(u)].max, s[rc(u)].max));
    }
    inline void push_down(int u)
    {
        if (!s[u].tag)
            return;
        swap(lc(u), rc(u));
        s[lc(u)].tag ^= 1;
        s[rc(u)].tag ^= 1;
        s[u].tag = 0;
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
    bool link(int u, int v)
    {
        make_root(u);
        if (find_root(v) != u)
            fa(u) = v;
        else
            return 1;
        return 0;
    }
    bool cut(int u, int v)
    {
        make_root(u);
        if (find_root(v) == u && fa(v) == u && !lc(v))
            rc(u) = fa(v) = 0;
        else
            return 1;
        return 0;
    }
} lct[12];

void modify(int u, int v)
{
    for (rnt i = 1; i <= color; i++)
        lct[i].access(u), lct[i].splay(u);
    w[u] = v;
    for (rnt i = 1; i <= color; i++)
        lct[i].push_up(u);
}
map<pair<int, int>, int> mp;

int main()
{
    n = read(), m = read(), color = read(), q = read();
    for (rnt i = 1; i <= n; i++)
        w[i] = read();
    for (rnt i = 1; i <= m; i++)
        u = read(), v = read(), k = read() + 1, lct[k].link(u, v), num[u][k]++, num[v][k]++, mp[make_pair(u, v)] = k, mp[make_pair(v, u)] = k;
    for (rnt i = 1; i <= q; i++)
        switch (read())
        {
            case 0:
                u = read(), v = read();
                modify(u, v);
                break;
            case 1:
                u = read(), v = read(), k = read() + 1;
                c = mp[make_pair(u, v)];
                if (!mp[make_pair(u, v)])
                    puts("No such edge.");
                else
                {
                    if (c == k)
                        puts("Success.");
                    else if (num[u][k] >= 2 || num[v][k] >= 2)
                        puts("Error 1.");
                    else if (lct[k].link(u, v))
                        puts("Error 2.");
                    else
                    {
                        lct[mp[make_pair(u, v)]].cut(u, v);
                        num[u][c]--, num[v][c]--, num[u][k]++, num[v][k]++;
                        mp[make_pair(u, v)] = k, mp[make_pair(v, u)] = k;
                        puts("Success.");
                    }
                }
                break;
            case 2:
                k = read() + 1, u = read(), v = read();
                if (lct[k].find_root(u) != lct[k].find_root(v))
                    puts("-1");
                else
                    lct[k].split(u, v), write(lct[k].s[v].max), pr(10);
                break;
        }
    return 0;
}
```
### 感谢您的观看！
