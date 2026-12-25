线段树单侧递归。

先求出询问区间 $[L, R]$ 的最大值 $M$，那么 $[L, M), (M, R]$ 变成了两个独立的部分。对于 $(M, R]$，可以发现其中左侧的最大值没有意义，换句话说，我们只用求出 $(M, R]$ 中所有元素右侧的最大值之和。暴力肯定可以 $O(nq)$ 单调栈。

考虑在线段树上做这个事情。假设当前线段树区间为 $[l, r]$，中点为 $m$，右侧询问区间中的最大值为 $v$。那么可以分类讨论：

- 若 $v \ge \max (m, r]$，那么右子节点的贡献为 $v(r - m) - \sum (m, r]$，只用维护区间和。然后直接用 $v$ 递归左子树。
- 否则，用 $v$ 递归右子树，用 $\max (m, r]$ 递归左子树。

对于第二类，可以发现递归左子树的过程不受 $v$ 影响，因此也可以预处理。这样每次询问一个线段树节点都只需要递归 $O(\log n)$ 次。加上预处理的复杂度为 $O(n + q\log^2 n)$（注意由主定理分析可得，前面的是 $O(n)$ 而不是 $O(n\log n)$）。

当然也可以在用到的时候再预处理，可能常数会小一点。

区间加是容易的。

:::success[[Code](https://www.luogu.com.cn/record/282371786)]{open}

```cpp
#include <iostream>
#include <limits>
#include <vector>
using namespace std;

#define MAXN 5000006

using ll = long long;

template <typename T>
constexpr T INF = numeric_limits<T>::max() >> 2;

int n, q;

int h[MAXN];

struct Node
{
    int p, l, r;
};

struct Item
{
    int p;
    ll v;
};

struct SegTree
{
    struct Tree
    {
        ll su, mx;
        int mxp; // 最大值的位置
        ll t;
        ll lv, rv;
    } t[MAXN << 2];
    #define ls (p << 1)
    #define rs (p << 1 | 1)

    void build(int p, int l, int r)
    {
        t[p].lv = t[p].rv = -1; // 用到的时候再计算
        if (l == r)
        {
            t[p].su = t[p].mx = h[l];
            t[p].mxp = l;
            return;
        }
        int mid = (l + r) >> 1;
        build(ls, l, mid);
        build(rs, mid + 1, r);
        t[p].su = t[ls].su + t[rs].su;
        t[p].mx = max(t[ls].mx, t[rs].mx);
        if (t[p].mx == t[ls].mx)
        {
            t[p].mxp = t[ls].mxp;
        }
        else
        {
            t[p].mxp = t[rs].mxp;
        }
    }

    void pushtag(int p, int l, int r, ll v)
    {
        t[p].su += (r - l + 1) * v;
        t[p].mx += v;
        t[p].t += v;
    }

    void pushdown(int p, int l, int r)
    {
        if (t[p].t)
        {
            int mid = (l + r) >> 1;
            pushtag(ls, l, mid, t[p].t);
            pushtag(rs, mid + 1, r, t[p].t);
            t[p].t = 0;
        }
    }

    ll quer(int p, int l, int r, ll v)
    {
        if (t[p].mx <= v)
        {
            return (r - l + 1) * v - t[p].su;
        }
        if (l == r)
        {
            return 0;
        }
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        if (t[rs].mx >= v)
        {
            return quer(rs, mid + 1, r, v) +
                   (t[p].lv == -1 ? t[p].lv = quer(ls, l, mid, t[rs].mx) : t[p].lv); // 用到的时候再计算
        }
        return quer(ls, l, mid, v) + (r - mid) * v - t[rs].su;
    }

    ll quel(int p, int l, int r, ll v)
    {
        if (t[p].mx <= v)
        {
            return (r - l + 1) * v - t[p].su;
        }
        if (l == r)
        {
            return 0;
        }
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        if (t[ls].mx >= v)
        {
            return quel(ls, l, mid, v) +
                   (t[p].rv == -1 ? t[p].rv = quel(rs, mid + 1, r, t[ls].mx) : t[p].rv);
        }
        return (mid - l + 1) * v - t[ls].su + quel(rs, mid + 1, r, v);
    }

    void pushup(int p, int l, int r)
    {
        t[p].su = t[ls].su + t[rs].su;
        t[p].mx = max(t[ls].mx, t[rs].mx);
        if (t[p].mx == t[ls].mx)
        {
            t[p].mxp = t[ls].mxp;
        }
        else
        {
            t[p].mxp = t[rs].mxp;
        }
        int mid = (l + r) >> 1;
        t[p].lv = quer(ls, l, mid, t[rs].mx);
        t[p].rv = quel(rs, mid + 1, r, t[ls].mx);
    }

    void add(int p, int l, int r, int ql, int qr, ll v)
    {
        if (ql <= l && r <= qr)
        {
            return pushtag(p, l, r, v);
        }
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            add(ls, l, mid, ql, qr, v);
        }
        if (mid < qr)
        {
            add(rs, mid + 1, r, ql, qr, v);
        }
        pushup(p, l, r);
    }

    void dfs(int p, int l, int r, int ql, int qr, vector<Node> &v)
    {
        if (ql <= l && r <= qr)
        {
            return v.push_back({p, l, r});
        }
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            dfs(ls, l, mid, ql, qr, v);
        }
        if (mid < qr)
        {
            dfs(rs, mid + 1, r, ql, qr, v);
        }
    }

    Item qmx(int p, int l, int r, int ql, int qr)
    {
        if (ql <= l && r <= qr)
        {
            return {t[p].mxp, t[p].mx};
        }
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        Item res{.v = -INF<ll>};
        if (mid >= ql)
        {
            Item cur = qmx(ls, l, mid, ql, qr);
            if (cur.v > res.v)
            {
                res = cur;
            }
        }
        if (mid < qr)
        {
            Item cur = qmx(rs, mid + 1, r, ql, qr);
            if (cur.v > res.v)
            {
                res = cur;
            }
        }
        return res;
    }

} t;

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
    {
        cin >> h[i];
    }
    t.build(1, 1, n);
    while (q--)
    {
        int o, l, r;
        cin >> o >> l >> r;
        l++, r++;
        if (o == 0)
        {
            ll v;
            cin >> v;
            t.add(1, 1, n, l, r, v);
        }
        else
        {
            int mx = t.qmx(1, 1, n, l, r).p;
            ll res = 0;
            if (mx < r)
            {
                vector<Node> v;
                t.dfs(1, 1, n, mx + 1, r, v);
                ll cv = -INF<ll>;
                while (!v.empty())
                {
                    Node cur = v.back();
                    v.pop_back();
                    res += t.quer(cur.p, cur.l, cur.r, cv);
                    cv = max(cv, t.t[cur.p].mx);
                }
            }
            if (mx > l)
            {
                vector<Node> v;
                t.dfs(1, 1, n, l, mx - 1, v);
                ll cv = -INF<ll>;
                for (Node cur : v)
                {
                    res += t.quel(cur.p, cur.l, cur.r, cv);
                    cv = max(cv, t.t[cur.p].mx);
                }
            }
            cout << res << '\n';
        }
    }
    return 0;
}
```



:::
