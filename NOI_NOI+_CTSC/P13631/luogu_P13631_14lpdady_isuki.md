注意到由于 $0\le t<m$, $\lfloor\frac{a_i+t}{m}\rfloor$ 至多变化一次，因此不妨按顺序枚举对应变化的 $t$，此时若开一颗线段树维护有连续做题的天数的最大值，只需对线段树操作 $\mathcal{O}\left(n\right)$ 次。

综上，时空复杂度均为 $\mathcal{O}\left(\sum n\log\frac{\max{a_i}}{m}\right)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long i64;

int read()
{
    int res = 0, f = 0, ch = getchar();
    for (; !isdigit(ch); ch = getchar())
        f = (ch == '-');
    for (; isdigit(ch); ch = getchar())
        res = (res << 3) + (res << 1) + (ch & 15);
    return f ? -res : res;
}

const int N = 2e5 + 5, S = N * 40;

int n, m, a[N];

struct node
{
    int ans, llen, rlen;
    bool flg;
    node operator+(const node& rhs)
    {
        return (node) {
            max({ ans, rhs.ans, rlen + rhs.llen }),
            llen + (flg) * rhs.llen,
            rhs.rlen + (rhs.flg) * rlen,
            flg && rhs.flg
        };
    }
} T[S];

int ls[S], rs[S], rt, tot;

map<int, int> day;

map<int, vector<int>> zone;

void update(int& u, int l, int r, int x, int v)
{
    if (!u)
        u = ++tot, ls[u] = rs[u] = 0, T[u] = (node) { 0, 0, 0, 0 };
    if (l == r)
    {
        if (day[x] += v)
            T[u] = (node) { 1, 1, 1, 1 };
        else
            T[u] = (node) { 0, 0, 0, 0 };
        return;
    }
    int mid = l + r >> 1;
    if (x <= mid)
        update(ls[u], l, mid, x, v);
    else if (mid < x)
        update(rs[u], mid + 1, r, x, v);
    T[u] = T[ls[u]] + T[rs[u]];
}

int main()
{
    int tt = read();
    while (tt--)
    {
        n = read(), m = read();
    
        rt = tot = 0, day.clear(), zone.clear();

        zone[0] = vector<int>();

        for (int i = 1; i <= n; ++i)
        {
            a[i] = read();
            zone[(a[i] / m + 1) * m - a[i]].push_back(i);
            a[i] /= m;
        }
        for (int i = 1; i <= n; ++i)
            update(rt, 0, 1e9, a[i], 1);
        int ans1 = 0, ans2 = 0;
        for (auto it : zone)
        {
            for (auto jt : it.second)
            {
                update(rt, 0, 1e9, a[jt], -1);
                update(rt, 0, 1e9, a[jt] + 1, 1);
            }
            if (T[rt].ans > ans1)
                ans1 = T[rt].ans, ans2 = it.first;
        }
        printf("%d %d\n", ans1, ans2);
    }
    return 0;
}
```
