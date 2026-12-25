真就一个难写的板子。

如果没有操作 3，这个题就是线段树 2。

对于操作 3，我们可以把它拆成两个操作，即封锁和解封。可以额外开一个 `vector<pll> [MAXM]` 来存第 $i$ 次操作跟着的解封操作有哪些。

因为封锁的点不受到懒标记及直接操作的影响，所以我们可以维护一个 tag $t$，表示被封锁的点的点权和。考虑到封可以重复，所以参考扫描线，额外维护一个 tag $v$ 表示当前区间被覆盖的次数，不下传。由于区间加需要知道区间未被封锁的次数，所以我们再维护一个 tag $l$ 表示当前区间没被封锁的点数。这样，一共维护 $6$ 个 tag，这题就可以解决了。

做区间加乘时，如果当前区间的 $v$ 不为 $0$，则可以直接跳过，因为被完全封锁了。

封锁时，记得先把加乘懒标记下传再清空。解封时，先把标记清空（不下传）再把 $t$ 转移到区间和 $s$ 上。

总之就是一个特大难写题。

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

#define MAXN 200005
#define MOD 1000000007ll
#define ls (p << 1)
#define rs (p << 1 | 1)

using ll = long long;
using pll = array<ll, 2>;

int n, m;

ll a[MAXN];

struct Tree
{
    ll s, l;
    ll a, m = 1;
    ll t, v;
} t[MAXN << 2];

void pushdown(int p)
{
    if (t[p].v)
    {
        t[p].m = 1;
        t[p].a = 0;
    }
    if (t[p].m != 1)
    {
        t[ls].s = t[ls].s * t[p].m % MOD;
        t[ls].m = t[ls].m * t[p].m % MOD;
        t[ls].a = t[ls].a * t[p].m % MOD;
        t[rs].s = t[rs].s * t[p].m % MOD;
        t[rs].m = t[rs].m * t[p].m % MOD;
        t[rs].a = t[rs].a * t[p].m % MOD;
        t[p].m = 1;
    }
    if (t[p].a)
    {
        t[ls].s = (t[ls].s + t[p].a * t[ls].l % MOD) % MOD;
        t[ls].a = (t[ls].a + t[p].a) % MOD;
        t[rs].s = (t[rs].s + t[p].a * t[rs].l % MOD) % MOD;
        t[rs].a = (t[rs].a + t[p].a) % MOD;
        t[p].a = 0;
    }
}

void pushup(int p)
{
    if (t[p].v == 0)
    {
        t[p].s = (t[ls].s + t[rs].s) % MOD;
        t[p].l = (t[ls].l + t[rs].l) % MOD;
        t[p].t = (t[ls].t + t[rs].t) % MOD;
    }
}

void build(int p, int l, int r)
{
    if (l == r)
    {
        t[p] = {a[l], 1, 0, 1, 0, 0};
        return;
    }
    int mid = (l + r) >> 1;
    build(ls, l, mid);
    build(rs, mid + 1, r);
    pushup(p);
}

void add(int p, int l, int r, int ql, int qr, ll v)
{
    if (t[p].v)
    {
        return;
    }
    if (ql <= l && r <= qr)
    {
        t[p].s = (t[p].s + t[p].l * v % MOD) % MOD;
        t[p].a = (t[p].a + v) % MOD;
        return;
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

void mul(int p, int l, int r, int ql, int qr, ll v)
{
    if (t[p].v)
    {
        return;
    }
    if (ql <= l && r <= qr)
    {
        t[p].s = t[p].s * v % MOD;
        t[p].m = t[p].m * v % MOD;
        t[p].a = t[p].a * v % MOD;
        return;
    }
    pushdown(p);
    int mid = (l + r) >> 1;
    if (mid >= ql)
    {
        mul(ls, l, mid, ql, qr, v);
    }
    if (mid < qr)
    {
        mul(rs, mid + 1, r, ql, qr, v);
    }
    pushup(p);
}

void lck(int p, int l, int r, int ql, int qr)
{
    if (ql <= l && r <= qr)
    {
        if (!t[p].v && l != r)
        {
            pushdown(p);
        }
        t[p].v++;
        t[p].l = 0;
        t[p].t = (t[p].t + t[p].s) % MOD;
        t[p].s = 0;
        return;
    }
    pushdown(p);
    int mid = (l + r) >> 1;
    if (mid >= ql)
    {
        lck(ls, l, mid, ql, qr);
    }
    if (mid < qr)
    {
        lck(rs, mid + 1, r, ql, qr);
    }
    pushup(p);
}

void ulc(int p, int l, int r, int ql, int qr)
{
    if (ql <= l && r <= qr)
    {
        t[p].v--;
        if (t[p].v == 0)
        {
            t[p].a = 0;
            t[p].m = 1;
            if (l == r)
            {
                swap(t[p].s, t[p].t);
                t[p].l = 1;
            }
            else
            {
                pushup(p);
            }
        }
        return;
    }
    pushdown(p);
    int mid = (l + r) >> 1;
    if (mid >= ql)
    {
        ulc(ls, l, mid, ql, qr);
    }
    if (mid < qr)
    {
        ulc(rs, mid + 1, r, ql, qr);
    }
    pushup(p);
}

ll sum(int p, int l, int r, int ql, int qr)
{
    if (ql <= l && r <= qr)
    {
        return (t[p].s + t[p].t) % MOD;
    }
    pushdown(p);
    int mid = (l + r) >> 1;
    ll res = 0;
    if (mid >= ql)
    {
        res = (res + sum(ls, l, mid, ql, qr)) % MOD;
    }
    if (mid < qr)
    {
        res = (res + sum(rs, mid + 1, r, ql, qr)) % MOD;
    }
    return res;
}

vector<pll> q[MAXN];

int main()
{
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    build(1, 1, n);
    for (int i = 1; i <= m; i++)
    {
        int op, l, r;
        ll x;
        cin >> op >> l >> r;
        if (op == 1)
        {
            cin >> x;
            add(1, 1, n, l, r, x);
        }
        else if (op == 2)
        {
            cin >> x;
            mul(1, 1, n, l, r, x);
        }
        else if (op == 3)
        {
            cin >> x;
            lck(1, 1, n, l, r);
            q[i + x].push_back(pll{l, r});
        }
        else
        {
            cout << sum(1, 1, n, l, r) << endl;
        }
        for (auto [l, r] : q[i])
        {
            ulc(1, 1, n, l, r);
        }
    }
    return 0;
}

```
