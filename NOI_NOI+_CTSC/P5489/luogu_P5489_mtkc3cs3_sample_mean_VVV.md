一道练习 LCT 很不错的题（当然难度不小），也是用 LCT 维护割边割点的模板题，当然单独维护[割边](https://www.luogu.com.cn/problem/P2542)和[割点](https://www.luogu.com.cn/problem/P5622)也有自己的模板题。

看到操作，第一个就是基础的连边，这也是我们选择 LCT 的原因，这里略过。

## 维护割边
我们知道，一个环所有边都不是割边，一条链所有边都是割边，所以我们连边时判断两点是否连通，连通就不连边直接推平，否则连边。这里我最开始忘了 LCT 维护边权的方式是新建一个节点令其点权为 1 来表示边权，还在纳闷怎么维护（还是我太**蒻**了），其他操作都是 LCT 板子。

## 维护割点
这个可能不太好想，但是好写，也是连边时检测两点是否连通，如果不连通就直接连边，否则 `split()` 让 $y$ 成为树根，然后 `dfs` 把 $y\to x$ 路径上所有点都与一个新建节点相连，这个节点的点权设为 0，具体操作就是让路径上的点的父亲设为方点，下传标记以后 `dfs` 左右儿子，然后清空左右儿子，最后别忘了 `push_up()` 这样我们就动态建立圆方树，然后查询就直接查就可以了。

代码重度卡常（其实火车头被我删了），马蜂丑陋，如果观感不好请见谅（不过在我这里居然是[人蒻常数小吗](https://www.luogu.com.cn/record/list?pid=P5489&orderBy=1&status=&page=1)）：

```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#define ll long long
#define rnt register int
#define gr getchar_unlocked
#define pr putchar_unlocked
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

int n, m, u, v, bcc, tot;
ll last;

struct giedian//维护割点
{
    struct tree
    {
        int ch[2];
        int fa, tag;
        ll w, sum;
    } s[N << 1];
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

    void dfs(int u, int f)//dfs 连接方点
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
        make_root(u);
        if (find_root(v) != u)
            fa(u) = v;
        else
            bcc++, split(u, v), dfs(v, bcc);//新建方点，连接
    }
} s;

struct giebian//维护割边
{
    struct tree
    {
        int ch[2];
        int fa, tag, tag2;
        ll w, sum;
    } s[N << 1];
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
        if (s[u].tag2)//区间推平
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

    void link(int u, int v)
    {
        make_root(u);
        if (find_root(v) != u)
            fa(u) = ++tot, fa(tot) = v, s[tot].w = s[tot].sum = 1;//新建点权表示边权节点，别忘了设置点权
        else
            split(u, v), s[v].w = s[v].sum = 0, s[v].tag2 = 1;//区间推平
    }
} k;

int main()
{
    tot = bcc = n = read(), m = read();
    for (rnt i = 1; i <= n; i++)
        s.s[i].w = s.s[i].sum = 1;
    for (rnt i = 1; i <= m; i++)
        switch (read())
        {
            case 1:
                u = read()^last, v = read()^last;
                s.link(u, v);
                k.link(u, v);
                break;
            case 2:
                u = read()^last, v = read()^last;
                if (k.find_root(u) == k.find_root(v))
                {
                    k.split(u, v);
                    last = k.s[v].sum;
                    write(last), pr(10);
                }
                else
                    printf("-1\n");
                break;
            case 3:
                u = read()^last, v = read()^last;
                if (s.find_root(u) == s.find_root(v))
                {
                    s.split(u, v);
                    last = s.s[v].sum;
                    write(last), pr(10);
                }
                else
                    printf("-1\n");
                break;
        }
    return 0;
}
```

### 感谢您的观看！
