~~有一点思维难度但不多~~

首先次大值模最大值可以取到次大值，然后因为 $x\bmod y\le \min(x,y)$，所以其他情况都不可能超过次大，所以答案就是链上的严格次大值，树剖套线段树可以轻松维护。

然后第二问直接维护一个 multiset，删掉第一问两个数求严格次大即可。

~~为了防止暴毙我合并直接暴力排序了~~

时间复杂度 $O(n\log^2n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 4e5 + 5;
int n, q, head[N], to[N], nxt[N], etot, a[N];
multiset<int> s;
inline void link(int u, int v)
{
    to[etot] = v;
    nxt[etot] = head[u];
    head[u] = etot++;
}
struct node
{
    int a[2];
    inline node(int x = 0, int y = 0) { a[0] = x, a[1] = y; }
    inline node operator+(const node &t) const
    {
        int val[4] = {a[0], a[1], t.a[0], t.a[1]};
        node res;
        sort(val, val + 4, greater<int>());
        for (int i = 0; i < 4; i++)
            if (!i || val[i] != val[i - 1])
            {
                if (!res.a[0])
                    res.a[0] = val[i];
                else
                {
                    res.a[1] = val[i];
                    break;
                }
            }
        return res;
    }
};
struct SegTree
{
    node f[N];
    inline int ls(int p) { return p << 1; }
    inline int rs(int p) { return p << 1 | 1; }
    inline void push_up(int p) { f[p] = f[ls(p)] + f[rs(p)]; }
    inline void update(int p, int l, int r, int x, int k)
    {
        if (l == r)
        {
            f[p].a[0] += k;
            return;
        }
        int mid = l + r >> 1;
        if (x <= mid)
            update(ls(p), l, mid, x, k);
        else
            update(rs(p), mid + 1, r, x, k);
        push_up(p);
    }
    inline node query(int p, int l, int r, int qx, int qy)
    {
        if (l > r)
            exit(0);
        if (qx <= l && r <= qy)
            return f[p];
        int mid = l + r >> 1;
        node res;
        if (qx <= mid)
            res = res + query(ls(p), l, mid, qx, qy);
        if (mid < qy)
            res = res + query(rs(p), mid + 1, r, qx, qy);
        return res;
    }
} seg;
struct HLD
{
    int sz[N], son[N], id[N], cnt, top[N], up[N], dep[N];
    inline void dfs1(int x, int fa)
    {
        sz[x] = 1, dep[x] = dep[up[x] = fa] + 1;
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa)
            {
                dfs1(to[i], x), sz[x] += sz[to[i]];
                if (sz[to[i]] > sz[son[x]])
                    son[x] = to[i];
            }
    }
    inline void dfs2(int x, int fa, int tp)
    {
        id[x] = ++cnt, top[x] = tp;
        if (son[x])
            dfs2(son[x], x, tp);
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa && to[i] != son[x])
                dfs2(to[i], x, to[i]);
    }
    inline void update(int x, int k) { seg.update(1, 1, n, id[x], k); }
    inline node query(int x, int y)
    {
        node res;
        while (top[x] != top[y])
        {
            if (dep[top[x]] < dep[top[y]])
                swap(x, y);
            res = res + seg.query(1, 1, n, id[top[x]], id[x]);
            x = up[top[x]];
        }
        if (dep[x] > dep[y])
            swap(x, y);
        res = res + seg.query(1, 1, n, id[x], id[y]);
        return res;
    }
} hld;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    memset(head, -1, sizeof(head));
    cin >> n;
    for (int i = 1, u, v; i < n; i++)
        cin >> u >> v, link(u, v), link(v, u);
    hld.dfs1(1, 0), hld.dfs2(1, 0, 1);
    for (int i = 1, x; i <= n; i++)
        cin >> x, hld.update(i, x), s.insert(x), a[i] = x;
    cin >> q;
    while (q--)
    {
        int op, x, y;
        cin >> op >> x >> y;
        if (!op)
            hld.update(x, y), s.erase(s.find(a[x])), s.insert(a[x] += y);
        else
        {
            node res = hld.query(x, y);
            if (res.a[1])
            {
                s.erase(s.find(res.a[0])), s.erase(s.find(res.a[1]));
                cout << res.a[1] << ' ' << *--s.lower_bound(*s.rbegin()) << '\n';
                s.insert(res.a[0]), s.insert(res.a[1]);
            }
            else
                cout << "-1\n";
        }
    }
    return 0;
}
```
