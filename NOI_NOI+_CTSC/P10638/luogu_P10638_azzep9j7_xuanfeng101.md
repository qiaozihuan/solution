## 前言
吉司机线段树简单应用。
## 题解
首先，我们发现操作 $2$ 的取 $\max$ 操作是吉司机线段树的经典操作，但是这里套了一层加法，所以可以转换为**先后**两个操作，即为将 $i \in [l, r], a_i \leftarrow a_i + c$ 再 $a_i \leftarrow \max(a_i, 0)$，这样就成功把变为我们熟悉的模式，然后这题就变为一道考察**懒标记更新逻辑**的题目了。

  我们发现，我们需要维护区间加，区间赋值，区间取最大值，所以就需要有三个懒标记 $add, cover, mx$。

对于 $add$ 和 $cover$ 之间的懒标记逻辑就很经典了，也就是对于一个区间两个标记只会**同时存在一个**，当 $cover$ 标记存在时，遇到 $add$ 操作，直接加到 $cover$ 上即可；当 $add$ 存在时，遇到 $cover$ 操作，直接清空即可。

同理，多一个 $mx$ 标记时，我们可以在 $add$ 非空时直接加上 $c$，并且在 $cover$ 非空时直接**赋值** $cover$ 即可。

然后就是比较模板化的吉司机线段树，每次维护最小值 $mn$，次小值 $se$，对于取最大值操作，若 $mn \ge v$ 则直接返回，若 $se < v$ 则进行操作并返回，否则 $se \ge v$，当前区间信息无法维护，需要继续递归。

这样的做法看似暴力更新，而吉老师用势能分析法证明其复杂度上界为 $O(n\log^2n)$。

## Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 10, INF = 2e18;
int n, m, a[N];
struct Node
{
    int l, r, mn, se, cnt, add, tag, cover;
}tr[N * 4];

void pushup(Node &rt, Node &l, Node &r)
{
    if (l.mn < r.mn)
    {
        rt.mn = l.mn;
        rt.cnt = l.cnt;
        rt.se = min(l.se, r.mn);
    }
    else if (r.mn < l.mn)
    {
        rt.mn = r.mn;
        rt.cnt = r.cnt;
        rt.se = min(r.se, l.mn);
    }
    else 
    {
        rt.mn = r.mn;
        rt.cnt = r.cnt + l.cnt;
        rt.se = min(l.se, r.se);
    }
}

void pushup(int u)
{
    pushup(tr[u], tr[u << 1], tr[u << 1 | 1]);
}

void pushcover(Node &rt, int v)
{
    rt.add = 0;
    rt.mn = rt.cover = v;
    rt.cnt = rt.r - rt.l + 1;
    rt.se = INF, rt.tag = -INF;
}

void pushmx(Node &rt, int v)
{
    if (rt.mn >= v) return;
    if (rt.cover != INF) rt.cover = v;
    else rt.tag = v;
    rt.mn = v;
}

void pushadd(Node &rt, int v)
{
    if (rt.cover != INF) rt.cover += v;
    else 
    {
        rt.add += v;  
        if (rt.tag != -INF) rt.tag += v;
    }
    if (rt.se != INF) rt.se += v;
    rt.mn += v;
}

void pushdown(int u)
{
    auto &rt = tr[u], &l = tr[u << 1], &r = tr[u << 1 | 1];
    if (rt.add)
    {
        pushadd(l, rt.add), pushadd(r, rt.add);
        rt.add = 0;
    }
    if (rt.cover != INF)
    {
        pushcover(l, rt.cover), pushcover(r, rt.cover);
        rt.cover = INF;
    }
    if (rt.tag != -INF)
    {
        pushmx(l, rt.tag), pushmx(r, rt.tag);
        rt.tag = -INF;
    }
}

void build(int u, int l, int r)
{
    tr[u] = {l, r, INF, INF, 0, 0, -INF, INF};
    if (l == r)
    {
        tr[u].cnt = 1;
        tr[u].mn = a[l];
        return;
    }
    int mid = (l + r) >> 1;
    build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
    pushup(u);
}

void update_add(int u, int l, int r, int v)
{
    if (tr[u].l >= l && tr[u].r <= r) 
    {
        pushadd(tr[u], v);
        return;
    }
    pushdown(u);
    int mid = (tr[u].l + tr[u].r) >> 1;
    if (l <= mid) update_add(u << 1, l, r, v);
    if (r > mid) update_add(u << 1 | 1, l, r, v);
    pushup(u);
}

void update_cover(int u, int l, int r, int v)
{
    if (tr[u].l >= l && tr[u].r <= r)
    {
        pushcover(tr[u], v);
        return;
    }
    pushdown(u);
    int mid = (tr[u].l + tr[u].r) >> 1;
    if (l <= mid) update_cover(u << 1, l, r, v);
    if (r > mid) update_cover(u << 1 | 1, l, r, v);
    pushup(u);
}

void update_mx(int u, int l, int r)
{
    if (tr[u].mn >= 0) return;
    if (tr[u].l >= l && tr[u].r <= r && tr[u].se > 0)
    {
        pushmx(tr[u], 0);
        return;
    }
    pushdown(u);
    int mid = (tr[u].l + tr[u].r) >> 1;
    if (l <= mid) update_mx(u << 1, l, r);
    if (r > mid) update_mx(u << 1 | 1, l, r);
    pushup(u);
}

int query(int u, int l, int r)
{
    if (tr[u].mn > 0) return 0;
    if (tr[u].l >= l && tr[u].r <= r) return tr[u].cnt;
    pushdown(u);
    int mid = (tr[u].l + tr[u].r) >> 1;
    int res = 0;
    if (l <= mid) res += query(u << 1, l, r);
    if (r > mid) res += query(u << 1 | 1, l, r);
    return res; 
}

signed main()
{
    freopen("1.txt", "r", stdin);
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;    
    for (int i = 1; i <= n; i ++ ) cin >> a[i];

    build(1, 1, n);

    while (m -- )
    {
        int op, l, r, v;
        cin >> op >> l >> r;
        if (op == 3) cout << query(1, l, r) << endl;
        else 
        {
            cin >> v;
            if (op == 1) update_cover(1, l, r, v);
            else 
            {
                update_add(1, l, r, v);
                update_mx(1, l, r);
            }
        }
    }
    return 0;
}
```
