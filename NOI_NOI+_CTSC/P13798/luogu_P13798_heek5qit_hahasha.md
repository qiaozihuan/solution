令 $(t_i, p_i) \times (T_j, P_j) = t_iT_j + p_iP_j$，则题目要求对所有 $(T_j, P_j)$ 求出 $(t_i, p_i) \times (T_j, P_j)$ 最大的一组 $i$。我们还可以假定 $T_j + P_j = 1$。

可以发现在 $(t_i, p_i)$ 固定时，$(t_i, p_i) \times (T_j, P_j) \propto T_j$，相当于一个一次函数。于是将 $T_j$ 排序后就是李超线段树模板了。

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
using namespace std;

#define MAXN 500005

using ll = long long;

int n, m, idx;

struct Node
{
    ll t, p;

    bool operator==(const Node b) const
    {
        return t == b.t && p == b.p;
    }

    bool operator<(const Node b) const
    {
        return t * b.p < b.t * p;
    }

    ll operator*(const Node b) const
    {
        return t * b.t + p * b.p;
    }

} v[MAXN], w[MAXN], b[MAXN];

int t[MAXN << 2];

#define ls (p << 1)
#define rs (p << 1 | 1)

bool cmp(int i, int j, int mid)
{
    ll iv = v[i] * b[mid], jv = v[j] * b[mid];
    if (iv == jv)
    {
        return i < j;
    }
    return iv > jv;
}

void add(int p, int l, int r, int i)
{
    int &j = t[p], mid = (l + r) >> 1;
    if (cmp(i, j, mid))
    {
        swap(i, j);
    }
    if (cmp(i, j, l))
    {
        add(ls, l, mid, i);
    }
    if (cmp(i, j, r))
    {
        add(rs, mid + 1, r, i);
    }
}

int query(int p, int l, int r, int q)
{
    if (l == r)
    {
        return t[p];
    }
    int mid = (l + r) >> 1;
    int res = t[p];
    if (mid >= q)
    {
        int c = query(ls, l, mid, q);
        if (cmp(res, c, q))
        {
            return res;
        }
        else
        {
            return c;
        }
    }
    else
    {
        int c = query(rs, mid + 1, r, q);
        if (cmp(res, c, q))
        {
            return res;
        }
        else
        {
            return c;
        }
    }
}

int main()
{
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> v[i].t >> v[i].p;
    }
    for (int i = 1; i <= m; i++)
    {
        cin >> w[i].t >> w[i].p;
        ll g = gcd(w[i].t, w[i].p);
        w[i].t /= g, w[i].p /= g;
        b[i] = w[i];
    }
    sort(b + 1, b + m + 1);
    idx = unique(b + 1, b + m + 1) - b - 1;
    v[0] = {-1, -1};
    for (int i = 1; i <= n; i++)
    {
        add(1, 1, idx, i);
    }
    for (int i = 1; i <= m; i++)
    {
        cout << query(1, 1, idx, lower_bound(b + 1, b + idx + 1, w[i]) - b) << '\n';
    }
    return 0;
}
```
