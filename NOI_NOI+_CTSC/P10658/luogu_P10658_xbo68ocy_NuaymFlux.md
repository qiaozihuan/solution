# 题解：P10658 BZOJ2959 长跑

## 同类题目

- [P2542 [AHOI2005] 航线规划](https://www.luogu.com.cn/problem/P2542)
- [P10657 BZOJ4998 星球联盟](https://www.luogu.com.cn/problem/P10657)

## 算法分析

观察发现：

- 注意到对于一个边双联通分量，其内部所有卡都能被刷到；
- 动态加边、单点改、路径查询可以使用 LCT 维护；

所以这道题我们用 **LCT 维护边双联通分量**。

具体怎么实现呢？

注意到 LCT 维护的是一颗树，所以对于每个边双，我们可以用并查集将其缩点，维护缩完点后的代表元即可。（具体实现细节看下文代码实现的说明）

在加边时分讨一下：

- 如果两端点**不联通**，则执行一次标准的 `link` 操作即可
- 否则将两端点之间的路径 `split` 出来，此时路径上所有点都在一颗 Splay 里面，我们可以通过一次 `dfs` 来遍历路径上的所有点并用并查集合并，并令代表元的点权为这整颗 Splay 的点权和即可。

这里我们还要查询路径上的点权和，在 LCT 的 Splay 上记一下权值和即可。

## 代码实现

这题代码与 LCT 版子最明显的差别是需要**用并查集的代表元当节点**，注意到缩点后辅助树中**用虚边连接的节点的父亲不会更新**，因此代码中**找父亲时**都需要搭配并查集的 `find` 操作。

当然在每次操作前也要 `find` 一下确保使用的是代表元。

~~~cpp
// P10658 (AC)

#include <iostream>
#include <cstdio>

#define far(p) (tree[p].far)
#define son(p) (tree[p].son)
#define val(p) (tree[p].val)
#define sum(p) (tree[p].sum)
#define rev(p) (tree[p].rev)

using namespace std;

inline int read()
{
    int val = 0;
    bool si = 0;
    char ch = getchar();
    for (; !isdigit(ch); ch = getchar())
        si ^= ch == '-';
    for (;  isdigit(ch); ch = getchar())
        val = (val << 3) + (val << 1) + (ch ^ 48);
    return si == 0 ? val : -val;
}

const int N = 2e5 + 5;

int n, m;
int a[N];

int fa[N];

int find(int u)
{
    return fa[u] == u ? u : fa[u] = find(fa[u]);
}

inline void merge(int u, int v)
{
    fa[find(v)] = find(u);
}

struct node
{
    int far, son[2];
    int val, sum, rev;

    inline void upd(int tag)
    {
        if (tag == 0) return;
        swap(son[0], son[1]);
        rev ^= 1;
    }
} tree[N];

inline bool plr(int p) {return p == son(find(far(p)))[1]; }
inline bool nrt(int p) {return p == son(find(far(p)))[0] || plr(p); }

inline void push_up(int p)
{
    sum(p) = val(p);
    if (son(p)[0]) sum(p) += sum(son(p)[0]);
    if (son(p)[1]) sum(p) += sum(son(p)[1]);
}

inline void push_dn(int p)
{
    if (son(p)[0]) tree[son(p)[0]].upd(rev(p));
    if (son(p)[1]) tree[son(p)[1]].upd(rev(p));
    rev(p) = 0;
}

void update(int x)
{
    if (nrt(x)) update(find(far(x)));
    push_dn(x);
}

inline void rotate(int x)
{
    int y = find(far(x)), s = plr(x);
    int z = find(far(y)), t = plr(y);
    if (nrt(y)) son(z)[t] = x;
    son(y)[s] = son(x)[s ^ 1];
    if (son(x)[s ^ 1])
    far(son(x)[s ^ 1]) = y;
    son(x)[s ^ 1] = y;
    far(y) = x, push_up(y);
    far(x) = z, push_up(x);
}

inline void splay(int x)
{
    update(x = find(x));
    for (int f = find(far(x)); nrt(x); rotate(x), f = find(far(x)))
        if (nrt(f))
            rotate(plr(f) == plr(x) ? f : x);
}

inline int access(int x, int f = 0)
{
    for (x = find(x); x; f = x, x = find(far(x)))
    {
        splay(x);
        son(x)[1] = f;
        push_up(x);
    }
    return f;
}

inline void make_rt(int x)
{
    x = find(x);
    access(x);
    splay(x);
    tree[x].upd(1);
}

inline int find_rt(int x)
{
    x = find(x);
    access(x);
    splay(x);
    while  (son(x)[0])
        x = son(x)[0];
    splay(x);
    return x;
}

inline void split(int x, int y)
{
    make_rt(x);
    access(y);
    splay(y);
}

void dfs(int x)
{
    push_dn(x);
    if (son(x)[0]) dfs(son(x)[0]), merge(son(x)[0], x);
    if (son(x)[1]) dfs(son(x)[1]), merge(son(x)[1], x);
}

inline void link(int x, int y)
{
    x = find(x);
    y = find(y);
    if (x == y)
        return;
    if (find_rt(x) != find_rt(y))
    {
        make_rt(x);
        far(x) = y;
        return;
    }
    split(x, y);
    dfs(y);
    int t = find(y);
    val(t) = sum(y);
    far(t) = find(far(y));
    son(t)[0] = son(t)[1] = 0;
    push_up(t);
}

int main()
{
    n = read();
    m = read();
    for (int i = 1; i <= n; i ++)
    {
        fa[i] = i;
        a[i] = val(i) = read();
    }
    for (int i = 1; i <= m; i ++)
    {
        int o = read();
        int u = read();
        int v = read();
        if (o == 1)
            link(u, v);
        else if (o == 2)
        {
            int t = find(u);
            make_rt(u);
            splay(u);
            val(t) += v - a[u];
            sum(t) += v - a[u];
            a[u] = v;
        }
        else if (o == 3)
        {
            if (find_rt(u) != find_rt(v))
            {
                printf("-1\n");
                continue;
            }
            split(u, v);
            printf("%d\n", sum(find(v)));
        }
    }

    return 0;
}
~~~
