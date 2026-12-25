由于当时读题读反了，下文当作要使得区间降序。

我们考虑把每个数都变成 $k \times 2^p$ 的形式，其中 $k \in [1, 2)$（当然实现的时候可以把 $k$ 变成 $[2^{30}, 2^{31})$，这是完全等价的），记为二元组 $(k, p)$，则 $(k_1, p_1)$ 要不小于 $(k_2, p_2)$ 需要 $p_2 - p_1 + [k_2 \gt k_1]$ 次 $\times 2$。

于是考虑离线，我们从左往右扫，并且维护当前前缀的一个划分：将这个前缀拆成若干个区间 $[l_i, r_i]$ 使得在同一个区间中，如果将 $r_i$ 位置的数 $\times 2$，则 $[l_i, r_i)$ 的所有数都需要恰好一次 $\times 2$ 才能仍然符合要求。并且，对于相邻的两个区间 $[l_i, r_i], [l_{i + 1}, r_{i + 1}]$，还要有 $r_i$ 对应的数不小于 $l_{i + 1}$。其实就是维护了将整个前缀都降序的操作结果。当然我们还要用一个数据结构去记录每个位置 $\times 2$ 的次数。

当我们加入 $R$ 这个数时，我们新建一个区间 $[l, r] = [R, R]$，我们从右往左扫这些区间，如果有 $r_i \lt l$，则说明 $[l_i, r_i]$ 同时都要 $\times 2$ 一个次数来比 $r$ 大。次数是一样的，所以我们可以在一棵线段树上用区间加法来维护。之后，我们就可以把 $[l_i, r_i]$ 和 $[l, r]$ 合并成一个新的区间了，然后继续往前推。

来分析一下复杂度。显然，加入和删除一个区间都是 $O(1)$ 的，并且，每个 $i$ 作为区间的右端点，只会被恰好加入一次。因此，总共的区间数是 $O(n)$ 级别的。又当一个区间删除时我们才会有一个线段树操作，所以线段树复杂度为 $O(n\log n)$。查询显然是 $O(q\log n)$ 的。最终复杂度为 $O((n + q)\log n)$。

```cpp
#include <iostream>
#include <vector>
using namespace std;

using ll = long long;

constexpr int MAXN = 250'005;
constexpr ll MAXV = 1 << 30;

int n, m;

struct Query
{
    int p, i;
};
vector<Query> q[MAXN];
ll res[MAXN];

struct Num
{
    ll p, v;
    int pos;
    bool operator>(const Num b) const
    {
        return p == b.p ? v > b.v : p > b.p;
    }
} a[MAXN];

struct Tree
{
    ll s, t;
} t[MAXN << 2];

#define ls (p << 1)
#define rs (p << 1 | 1)

void pushup(int p)
{
    t[p].s = t[ls].s + t[rs].s;
}

void pushdown(int p, int l, int r)
{
    if (t[p].t)
    {
        int mid = (l + r) >> 1;
        t[ls].s += t[p].t * (mid - l + 1);
        t[ls].t += t[p].t;
        t[rs].s += t[p].t * (r - mid);
        t[rs].t += t[p].t;
        t[p].t = 0;
    }
}

void add(int p, int l, int r, int ql, int qr, ll v)
{
    if (ql <= l && r <= qr)
    {
        t[p].s += (r - l + 1) * v;
        t[p].t += v;
        return;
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
    pushup(p);
}

ll query(int p, int l, int r, int ql, int qr)
{
    if (ql <= l && r <= qr)
    {
        return t[p].s;
    }
    pushdown(p, l, r);
    int mid = (l + r) >> 1;
    ll res = 0;
    if (mid >= ql)
    {
        res += query(ls, l, mid, ql, qr);
    }
    if (mid < qr)
    {
        res += query(rs, mid + 1, r, ql, qr);
    }
    return res;
}

struct Val
{
    Num l, r;
};

int main()
{
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        int v;
        cin >> v;
        int o = 0;
        while (v < MAXV)
        {
            o--;
            v <<= 1;
        }
        a[n - i + 1] = {o, v, n - i + 1};
    }
    for (int i = 1; i <= m; i++)
    {
        int l, r;
        cin >> l >> r;
        q[n - l + 1].push_back({n - r + 1, i});
    }
    vector<Val> stk;
    for (int i = 1; i <= n; i++)
    {
        Num cl = a[i];
        while (!stk.empty() && cl > stk.back().r)
        {
            auto [l, r] = stk.back();
            stk.pop_back();
            int ofs = cl.p - r.p + (cl.v > r.v);
            add(1, 1, n, l.pos, r.pos, ofs);
            cl = l;
            cl.p += ofs;
        }
        stk.push_back({cl, a[i]});
        for (auto [l, p] : q[i])
        {
            res[p] = query(1, 1, n, l, i);
        }
    }
    for (int i = 1; i <= m; i++)
    {
        cout << res[i] << endl;
    }
    return 0;
}
```
