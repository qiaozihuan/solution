全新费用流做法。

每个任务可以自由选择是否手写，这样不会把答案算大。假设我们确定了哪些任务用 ai 写，显然我们会按照 $B_i$ 从小到大的顺序去执行它。假设这些用 ai 的任务为 $B_1 \ge B_2 \ge \dots \ge B_k$，则这部分的代价为 $\sum i \times B_i$。

这启发我们用费用流来刻画这个过程。初始每个任务都预先支付 $A_i$ 的代价。之后，每个 $i$ 可以与 $j$ 匹配，带来 $A_i - j \times B_j$ 的价值。

考虑依次加入 $j = 1, \dots, n$。假设已经匹配了 $B_1, \dots, B_j$。假设增广出来的新任务为 $(A_i, B_i)$，设 $B_{k - 1} \lt B_i \le B_k$，则此次的增量为：

$$
C_i = A_i - k \times B_i - \sum_{x \ge k} B_x
$$

考虑在增广了 $i$ 之后，立即更新别的任务 $x$ 加入时的贡献。可以发现其实就是：

$$
C_x \gets C_x - \min(B_i, B_x)
$$

把所有 $i$ 按 $B$ 从小到大排序，则我们要支持以下事情：

- 初始化 $C_i \gets A_i - B_i$；
- 查询全局最大值及其位置 $p$；
- 单点删除（指赋为 $-\infty$）；
- 对 $i \lt p$ 执行 $C_i \gets C_i - B_i$；
- 对 $i \ge p$ 执行 $C_i \gets C_i - B_p$；

除了第四点都是简单的，可以用线段树实现。对于第四点，如果没有单点删除操作，则所有线段树区间，左儿子的最大值和右儿子的最大值之间的大小关系只会变化 $1$ 次，所以可以用一个标记来记录啥时候会变化，要变了就暴力递归就行了。

删除操作只会重置线段树叶子到根路径上所有点的标记，所以总共标记触发的次数 $\sim O(n\log n)$。总复杂度 $O(n\log^2 n)$，比很多平衡树快。

:::success[Code]{open}

```cpp

#include <algorithm>
#include <iostream>
#include <limits>
#include <vector>
using namespace std;

#define MAXN 200005

using ll = long long;

template <typename T>
constexpr T INF = numeric_limits<T>::max() >> 3;

int n;

struct Item
{
    ll a, b;
} v[MAXN];

ll su = 0, res = 0;

struct SegTree
{
    struct Tree
    {
        ll mx, mt;
        int mxp;
        ll ta, tf;
    } t[MAXN << 2];
    #define ls (p << 1)
    #define rs (p << 1 | 1)

    void pushup(int p)
    {
        t[p].mt = min(t[ls].mt - t[ls].tf, t[rs].mt - t[rs].tf);
        if (t[ls].mx < t[rs].mx)
        {
            t[p].mx = t[rs].mx;
            t[p].mxp = t[rs].mxp;
            if (v[t[rs].mxp].b != v[t[ls].mxp].b)
            {
                t[p].mt = min(t[p].mt, (t[rs].mx - t[ls].mx + v[t[rs].mxp].b - v[t[ls].mxp].b - 1) / (v[t[rs].mxp].b - v[t[ls].mxp].b));
            }
        }
        else
        {
            t[p].mx = t[ls].mx;
            t[p].mxp = t[ls].mxp;
            // doesn't need to update mt
        }
    }

    void build(int p, int l, int r)
    {
        if (l == r)
        {
            t[p] = {v[l].a, INF<ll>, l, 0, 0};
            return;
        }
        int mid = (l + r) >> 1;
        build(ls, l, mid);
        build(rs, mid + 1, r);
        pushup(p);
    }

    void pushdown(int p, int l, int r)
    {
        if (t[p].ta || t[p].tf)
        {
            int mid = (l + r) >> 1;
            pushtag(ls, l, mid, t[p].ta, t[p].tf);
            pushtag(rs, mid + 1, r, t[p].ta, t[p].tf);
            t[p].ta = t[p].tf = 0;
        }
    }

    void upd(int p, int l, int r)
    {
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        if (t[ls].tf >= t[ls].mt)
        {
            upd(ls, l, mid);
        }
        if (t[rs].tf >= t[rs].mt)
        {
            upd(rs, mid + 1, r);
        }
        pushup(p);
    }

    void pushtag(int p, int l, int r, ll ta, ll tf)
    {
        t[p].mx -= tf * v[t[p].mxp].b;
        t[p].tf += tf;
        t[p].mx += ta;
        t[p].ta += ta;
        if (t[p].tf >= t[p].mt)
        {
            upd(p, l, r);
        }
    }

    void add(int p, int l, int r, int ql, int qr, ll v)
    {
        if (ql <= l && r <= qr)
        {
            return pushtag(p, l, r, v, 0);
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

    void inc(int p, int l, int r, int ql, int qr)
    {
        if (ql <= l && r <= qr)
        {
            return pushtag(p, l, r, 0, 1);
        }
        pushdown(p, l, r);
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            inc(ls, l, mid, ql, qr);
        }
        if (mid < qr)
        {
            inc(rs, mid + 1, r, ql, qr);
        }
        pushup(p);
    }

    void modi(int p, int l, int r, int q, ll v)
    {
        if (l == r)
        {
            t[p] = {
                v, INF<ll>, l, 0, 0
            };
            return;
        }
        int mid = (l + r) >> 1;
        if (mid >= q)
        {
            modi(ls, l, mid, q, v);
        }
        else
        {
            modi(rs, mid + 1, r, q, v);
        }
        pushup(p);
    }

} t;

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        cin >> v[i].a;
        su += v[i].a;
    }
    for (int i = 1; i <= n; i++)
    {
        cin >> v[i].b;
        v[i].a -= v[i].b;
    }
    res = su;
    sort(v + 1, v + n + 1, [] (const Item &a, const Item &b) {
        return a.b < b.b;
    });
    t.build(1, 1, n);
    for (int i = 1; i <= n; i++)
    {
        int p = t.t[1].mxp;
        // clog << i << ' ' << p << ' ' << v[p].b << ' ' << t.t[1].mx <<endl;
        if (t.t[1].mx < 0)
        {
            break;
        }
        su -= t.t[1].mx;
        res = min(res, su);
        t.modi(1, 1, n, p, -INF<ll>);
        if (p > 1)
        {
            t.inc(1, 1, n, 1, p - 1);
        }
        if (p < n)
        {
            t.add(1, 1, n, p + 1, n, -v[p].b);
        }
    }
    cout << res << '\n';
    return 0;
}

```

:::
