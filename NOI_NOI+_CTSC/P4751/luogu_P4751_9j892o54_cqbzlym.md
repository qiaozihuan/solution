前置任务：[P4719](https://www.luogu.com.cn/problem/P4719)。

考虑树剖能被卡的原因：每次线段树询问都会卡满 $O(\log n)$，找一条卡得满 $O(\log n)$ 次跳重链次数的路径一直薅，就可以卡到 $O(\log^2 n)$。

在实现线段树时发现，对于**路径操作**和**单点操作**，树剖只需要维护同一条重链的信息，建一个大线段树会产生许多重链间的无效维护。故一种经典的树剖卡常技巧是对于每一条重链建出线段树。

在本文中定义**全局二叉树**：将单个线段树按照在原树上重链顶的相对祖孙关系连边得到的模型。这里为了和**全局平衡二叉树**形成照应而命名，实际上模型并不是二叉树。容易发现**修改某个点花费的操作次数和其在全局二叉树中的深度相同**。

考虑本方法理论上仍可卡到 $O(\log^2 n)$ 单次操作的原因，虽然单个线段树平衡，但**全局二叉树**并不平衡；能够构造数据使得树高达到 $\log^2 n$。

考虑使得全局二叉树平衡，即调整线段树结构使得任何一个点在全局二叉树上的左右儿子大小最接近。发现是易做的，只需在建线段树时移动左右儿子分割点使得两边子树大小均为全树的一半即可。

*本方法较 **BST 全局平衡二叉树**的优势在于，在理论复杂度不变的情况下，只需要在朴素树剖的基础上略做修改，优化难度非常低；同时，在**路径问题**（尤其当不能标记永久化时）上实现起来非常轻松。~~最后，线段树实在非常轮椅，非常适合像我一样不会写 BST 的选手宝宝的体质~~*

故理论上只需要在 [P4719](https://www.luogu.com.cn/problem/P4719) 的基础上调整区间分割点的取值即可通过本题，可实际上由于线段树自带的点数常数导致跑得没有卡了常的朴素树剖快。

:::info[查看代码]

```cpp
#include <bits/stdc++.h>
const int maxn = 1e5 + 5;
const int LEN = (1 << 20);
int nec(void) {
    static char buf[LEN], *p = buf, *e = buf;
    if (p == e) {
        e = buf + fread(buf, 1, LEN, stdin);
        if (e == buf) return EOF;
        p = buf;
    }
    return *p++;
}
bool read(int &x) {
    x = 0;
    bool f = 0;
    char ch = nec();
    while (ch < '0' || ch > '9') {
        if (ch == EOF) return 0;
        if (ch == '-') f = 1;
        ch = nec();
    }
    while (ch >= '0' && ch <= '9') {
        x = x * 10 + ch - '0';
        ch = nec();
    }
    if (f) x = -x;
    return 1;
}
void read(char &x) {
    for (x = nec(); x != 'C' && x != 'Q'; x = nec());
    return;
}
void print(int x) {
    if (x < 0)
        putchar('-'), x = -x;
    if (x >= 10) print(x / 10);
    putchar(x % 10 + '0');
    return;
}
void print(int x, char ch) {
    print(x), putchar(ch);
    return;
}
class node {
private:
    int lt, rt;
public:
    int l, r, mid, lc, rc, u, d;
    node(): u(-1) {}
    inline int& ls(void) { return lt; }
    inline int& rs(void) { return rt; }
    node& operator= (const node &q) {
        lc = q.lc, rc = q.rc, u = q.u;
        return *this;
    }
    node operator+ (const node &q) const {
        if (u == -1)
            return q;
        if (q.u == -1)
            return *this;
        node res;
        res.lc = lc, res.rc = q.rc, res.u = u + q.u - (rc == q.lc);
        return res;
    }
    inline void swap(void) {
        if (~u)
            lc ^= rc ^= lc ^= rc;
        return;
    }
} t[maxn << 2]; 
int tab[maxn], ls[maxn], a[maxn];
#define lt t[p].ls()
#define rt t[p].rs()
void bld(int &p, int l, int r) {
    static int tot = 0;
    p = ++tot, t[p].l = l, t[p].r = r;
    if (l == r) {
        t[p].u = 1;
        t[p].lc = t[p].rc = a[tab[l]];
        return;
    }
    int s = 0, u = ls[tab[l]];
    for (int i = l; i <= r; ++i)
        s += ls[tab[i]];
    s >>= 1;
    t[p].mid = r - 1;
    for (int i = l + 1; i < r; ++i) {
        u += ls[tab[i]];
        if (u + ls[tab[i + 1]] > s) {
            t[p].mid = i;
            break;
        }
    }
    bld(lt, l, t[p].mid), bld(rt, t[p].mid + 1, r);
    t[p] = t[lt] + t[rt];
    return;
}
void pushdown(int p) {
    if (t[p].d) {
        t[lt].d = t[lt].lc = t[lt].rc = t[rt].d = t[rt].lc = t[rt].rc = t[p].d;
        t[lt].u = t[rt].u = 1;
        t[p].d = 0;
    }
    return;
}
void add(int p, int l, int r, int v) {
    if (l <= t[p].l && t[p].r <= r) {
        t[p].u = 1;
        t[p].lc = t[p].rc = t[p].d = v;
        return;
    }
    pushdown(p);
    if (l <= t[p].mid)
        add(lt, l, r, v);
    if (r > t[p].mid)
        add(rt, l, r, v);
    t[p] = t[lt] + t[rt];
    return;
}
node ask(int p, int l, int r) {
    if (l <= t[p].l && t[p].r <= r)
        return t[p];
    pushdown(p);
    if (r <= t[p].mid)
        return ask(lt, l, r);
    if (l > t[p].mid)
        return ask(rt, l, r);
    return ask(lt, l, r) + ask(rt, l, r);
}
#undef lt
#undef rt
int main() {
#ifdef ONLINE_JUDGE
#else
    std::freopen("paint17.in", "r", stdin);
    std::freopen(".out", "w", stdout);
    const auto stime = std::chrono::steady_clock::now();
#endif
    int n, q;
    read(n), read(q);
    std::vector<int> rt(n + 1);
    for (int i = 1; i <= n; ++i)
        read(a[i]);
    std::vector<std::vector<int> > g(n + 1);
    for (int i = 1, x, y; i < n; ++i) {
        read(x), read(y);
        g[x].push_back(y), g[y].push_back(x);
    }
    std::vector<int> siz(n + 1), son(n + 1), fa(n + 1), dep(n + 1);
    std::function<void(int)> DFS = [&](int x) {
        siz[x] = 1;
        for (auto i : g[x])
            if (i != fa[x]) {
                dep[i] = dep[x] + 1;
                fa[i] = x, DFS(i);
                siz[x] += siz[i];
                if (siz[i] > siz[son[x]])
                    son[x] = i;
            }
        return;
    };
    DFS(1);
    std::vector<std::array<int, 2> > f(n + 1);
    std::vector<int> top(n + 1), bot(n + 1), dfn(n + 1);
    DFS = [&](int x) {
        static int now = 0;
        dfn[x] = ++now, tab[now] = x, ls[x] = 1;
        if (son[x]) {
            top[son[x]] = top[x], DFS(son[x]);
            bot[x] = bot[son[x]];
        }
        else
            bot[x] = x;
        for (auto i : g[x])
            if (i != son[x] && i != fa[x]) {
                top[i] = i;
                DFS(i);
                ls[x] += siz[i];
            }
        if (x == top[x])
            bld(rt[x], dfn[x], dfn[bot[x]]);
        return;
    };
    top[1] = 1, DFS(1);
    for (char op; q--; ) {
        read(op);
        if (op == 'C') {
            int x, y, c;
            read(x), read(y), read(c);
            for (; top[x] != top[y]; x = fa[top[x]]) {
                if (dep[top[x]] < dep[top[y]])
                    std::swap(x, y);
                add(rt[top[x]], dfn[top[x]], dfn[x], c);
            }
            if (dep[x] > dep[y])
                std::swap(x, y);
            add(rt[top[x]], dfn[x], dfn[y], c);
        }
        else {
            int x, y;
            read(x), read(y);
            node res1, res2;
            for (; top[x] != top[y]; )
                if (dep[top[x]] < dep[top[y]]) {
                    res2 = ask(rt[top[y]], dfn[top[y]], dfn[y]) + res2;
                    y = fa[top[y]];
                }
                else {
                    res1 = ask(rt[top[x]], dfn[top[x]], dfn[x]) + res1;
                    x = fa[top[x]];
                }
            if (dep[x] > dep[y])
                res1 = ask(rt[top[y]], dfn[y], dfn[x]) + res1;
            else
                res2 = ask(rt[top[x]], dfn[x], dfn[y]) + res2;
            res1.swap();
            print((res1 + res2).u, '\n');
        }
    }
#ifndef ONLINE_JUDGE
    std::cerr << std::fixed << std::setprecision(6) << std::chrono::duration<double> (std::chrono::steady_clock::now() - stime).count() << "s\n";
#endif
    return 0;
}
```

:::
