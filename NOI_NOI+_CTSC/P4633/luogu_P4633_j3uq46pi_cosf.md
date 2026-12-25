来一个码量比较大的做法。

首先注意到两个多边形若有包含关系，则其面积一定有大小关系，所以我们可以按照多边形面积排个序。

我们可以用树套树维护每一个点被包含的层数，当处理一个多边形时，我们随便选多边形中的一个点数它的层数即可，然后给多边形的每个点都加上 $1$。这样就是 $O((\sum k) \log^2 (\sum k))$ 的了。

跑得也比较快，就是有点难写。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 40005
#define MAXM 200005

using ll = long long;

int n;

struct Point
{
    ll x, y;
    ll operator*(Point b)
    {
        return x * b.y - b.x * y;
    }
};

vector<Point> e[MAXN];
int k[MAXN];
ll sz[MAXN];

int p[MAXN], dep[MAXN];

int b[MAXM], idx = 0;

struct SGT
{
    struct Tree
    {
        int t;
        int ls, rs;
    } t[MAXM << 5];
    int idx = 0, rt[MAXM << 2];

    void add(int &p, int l, int r, int ql, int qr, int v)
    {
        if (!p)
        {
            p = ++idx;
        }
        if (ql <= l && r <= qr)
        {
            t[p].t += v;
            return;
        }
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            add(t[p].ls, l, mid, ql, qr, v);
        }
        if (mid < qr)
        {
            add(t[p].rs, mid + 1, r, ql, qr, v);
        }
    }

    int query(int p, int l, int r, int q)
    {
        if (!p || l == r)
        {
            return t[p].t;
        }
        int mid = (l + r) >> 1;
        if (mid >= q)
        {
            return t[p].t + query(t[p].ls, l, mid, q);
        }
        else
        {
            return t[p].t + query(t[p].rs, mid + 1, r, q);
        }
    }

#define ls (p << 1)
#define rs (p << 1 | 1)

    void add(int p, int l, int r, int ql, int qr, int al, int ar, int v)
    {
        if (ql <= l && r <= qr)
        {
            return add(rt[p], 1, ::idx, al, ar, v);
        }
        int mid = (l + r) >> 1;
        if (mid >= ql)
        {
            add(ls, l, mid, ql, qr, al, ar, v);
        }
        if (mid < qr)
        {
            add(rs, mid + 1, r, ql, qr, al, ar, v);
        }
    }

    int query(int p, int l, int r, int q, int a)
    {
        if (l == r)
        {
            return query(rt[p], 1, ::idx, a);
        }
        int res = query(rt[p], 1, ::idx, a), mid = (l + r) >> 1;
        if (mid >= q)
        {
            return res + query(ls, l, mid, q, a);
        }
        else
        {
            return res + query(rs, mid + 1, r, q, a);
        }
    }
} t;

int main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        cin >> k[i];
        vector<ll> tmp(k[i]);
        for (int j = 0; j < k[i]; j++)
        {
            cin >> tmp[j];
            b[++idx] = tmp[j];
        }
        for (int j = 0; j < k[i]; j++)
        {
            if (j % 2)
            {
                e[i].push_back({tmp[(j + 1) % k[i]], tmp[j]});
            }
            else
            {
                e[i].push_back({tmp[j], tmp[j + 1]});
            }
        }
        p[i] = i;
    }
    sort(b + 1, b + idx + 1);
    idx = unique(b + 1, b + idx + 1) - b - 1;
    for (int i = 1; i <= n; i++)
    {
        for (int j = 0; j < k[i]; j++)
        {
            e[i][j].x = lower_bound(b + 1, b + idx + 1, e[i][j].x) - b;
            e[i][j].y = lower_bound(b + 1, b + idx + 1, e[i][j].y) - b;
        }
        for (int j = 0; j < k[i]; j++)
        {
            sz[i] += e[i][j] * e[i][(j + 1) % k[i]];
        }
    }
    sort(p + 1, p + n + 1, [](int a, int b)
         { return sz[a] > sz[b]; });
    int res = 0;
    for (int i = 1; i <= n; i++)
    {
        dep[i] = t.query(1, 1, idx, e[i][0].x, e[i][0].y) + 1;
        res = max(res, dep[i]);
        for (int j = 0; j < k[i]; j++)
        {
            Point l = e[i][j], r = e[i][(j + 1) % k[i]];
            if (l.x > r.x) // add
            {
                t.add(1, 1, idx, r.x, l.x, 1, l.y, 1);
            }
            else if (l.x < r.x)
            {
                t.add(1, 1, idx, l.x, r.x, 1, l.y, -1);
            }
        }
    }
    cout << res << endl;
    return 0;
}

```
