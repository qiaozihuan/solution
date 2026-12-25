同时要让 $a, b$ 到达 $c, d$ 还是太难了。考虑先求一个弱化问题：假设只要求让 $a$ 走到 $c$，对 $b$ 的位置没有限制。先判掉 $c \ge a$ 的简单情况。

可以发现这等价于找到一个区间 $[l, r]$，满足 $c \lt l \le a, b \le r$，且不存在从 $[l, r]$ 内部指向外部的跳板。即，如果两个指针都在 $[l, r]$ 内部，那肯定都跳不出去。如果能找到这样的区间，说明无解。否则，每次一定能找到一种办法扩大区间 $[a, b]$。只要 $a$ 还 $\gt c$，就一定能找到拓展的方式。

问题变为查询一个这样的“后缀矩形”中有没有不合法的点。初始时每个点都是不合法的，若有一个 $x \lt y$ 的跳板，相当于将 $l \in [1, x), r \in [x, y)$ 的区间都标为合法。这是一个矩形覆盖的形式，可以扫描线。因为要查询的是后缀矩形，所以可以对每个 $l$ 求出最大的非法的 $r$，所以只需要支持线段树二分即可，最后再套一个 RMQ 来查询。

对于原问题，我们有两个要求。实际上，只要分别有“$a$ 能到 $c$”“$b$ 能到 $d$”，那肯定能同时满足。感性理解一下就是两者之间没有相互限制的关系，反而是相互促进的。

:::success[[Code](https://www.luogu.com.cn/record/297085934)]{open}

```cpp line-numbers
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 500005

struct Seg
{
    int l, r;
};
vector<Seg> hr, vt;

int n, m;

struct SegTree
{
    struct Tree
    {
        int m, t;
    } t[MAXN << 2];
    #define ls (p << 1)
    #define rs (p << 1 | 1)

    void pushup(int p)
    {
        t[p].m = min(t[ls].m, t[rs].m);
    }

    void pushtag(int p, int v)
    {
        t[p].m += v;
        t[p].t += v;
    }

    void pushdown(int p)
    {
        if (t[p].t)
        {
            pushtag(ls, t[p].t);
            pushtag(rs, t[p].t);
            t[p].t = 0;
        }
    }

    void build(int p, int l, int r)
    {
        t[p] = {};
        if (l == r)
        {
            return;
        }
        int mid = (l + r) >> 1;
        build(ls, l, mid);
        build(rs, mid + 1, r);
        pushup(p);
    }

    void add(int p, int l, int r, int ql, int qr, int v)
    {
        if (ql <= l && r <= qr)
        {
            return pushtag(p, v);
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            add(ls, l, mid, ql, qr, v);
        }
        if (mid < qr)
        {
            add(rs, mid + 1, r, ql, qr, v);
        }
        pushup(p);
    }

    int bsl(int p, int l, int r)
    {
        if (t[p].m)
        {
            return n + 1;
        }
        if (l == r)
        {
            return l;
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if (t[ls].m)
        {
            return bsl(rs, mid + 1, r);
        }
        return bsl(ls, l, mid);
    }

    int bsr(int p, int l, int r)
    {
        if (t[p].m)
        {
            return 0;
        }
        if (l == r)
        {
            return l;
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if (t[rs].m)
        {
            return bsr(ls, l, mid);
        }
        return bsr(rs, mid + 1, r);
    }
} t;

vector<Seg> ad[MAXN], de[MAXN];

int mxh[MAXN], mxv[MAXN];

struct SegMin
{
    int t[MAXN << 2];

    void pushup(int p)
    {
        t[p] = min(t[ls], t[rs]);
    }

    void build(int p, int l, int r, int *f)
    {
        if (l == r)
        {
            t[p] = f[l];
            return;
        }
        int mid = (l + r) >> 1;
        build(ls, l, mid, f);
        build(rs, mid + 1, r, f);
        pushup(p);
    }

    int query(int p, int l, int r, int ql, int qr)
    {
        if (ql <= l && r <= qr)
        {
            return t[p];
        }
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            if (mid < qr)
            {
                return min(query(ls, l, mid, ql, qr), query(rs, mid + 1, r, ql, qr));
            }
            return query(ls, l, mid, ql, qr);
        }
        return query(rs, mid + 1, r, ql, qr);
    }
} th, tv;

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= m; i++)
    {
        int x, y;
        cin >> x >> y;
        if (x < y)
        {
            if (x > 1)
            {
                hr.push_back(Seg{x, y});
            }
        }
        else
        {
            if (x < n)
            {
                vt.push_back(Seg{y, x});
            }
        }
    }
    {
        t.build(1, 1, n);
        for (auto [l, r] : hr)
        {
            ad[l].push_back(Seg{1, l - 1});
            de[r].push_back(Seg{1, l - 1});
        }
        for (auto [l, r] : vt)
        {
            ad[r + 1].push_back(Seg{l + 1, r});
        }
        for (int i = 1; i <= n; i++)
        {
            for (auto [l, r] : ad[i])
            {
                t.add(1, 1, n, l, r, 1);
            }
            for (auto [l, r] : de[i])
            {
                t.add(1, 1, n, l, r, -1);
            }
            mxh[i] = t.bsl(1, 1, n);
        }
        th.build(1, 1, n, mxh);
    }
    {
        t.build(1, 1, n);
        for (int i = 1; i <= n; i++)
        {
            ad[i].clear();
            de[i].clear();
        }
        for (auto [l, r] : hr)
        {
            t.add(1, 1, n, l, r - 1, 1);
            de[l].push_back(Seg{l, r - 1});
        }
        for (auto [l, r] : vt)
        {
            ad[l + 1].push_back(Seg{r + 1, n});
            de[r + 1].push_back(Seg{r + 1, n});
        }
        for (int i = 1; i <= n; i++)
        {
            for (auto [l, r] : ad[i])
            {
                t.add(1, 1, n, l, r, 1);
            }
            for (auto [l, r] : de[i])
            {
                t.add(1, 1, n, l, r, -1);
            }
            mxv[i] = -t.bsr(1, 1, n);
        }
        tv.build(1, 1, n, mxv);
    }
    int q;
    cin >> q;
    while (q--)
    {
        int a, b, c, d;
        cin >> a >> b >> c >> d;
        if (a > c)
        {
            int mv = -tv.query(1, 1, n, c + 1, a);
            if (mv >= b)
            {
                cout << "NO\n";
                continue;
            }
        }
        if (b < d)
        {
            int mh = th.query(1, 1, n, b, d - 1);
            if (mh <= a)
            {
                cout << "NO\n";
                continue;
            }
        }
        cout << "YES\n";
    }
    return 0;
}
```

:::
