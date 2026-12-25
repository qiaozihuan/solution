省流：暴力出奇迹

发现 $k$ 很小，直接树剖套线段树，线段树上每个点用数组维护区间前 $k$ 大值，然后再开 $n$ 个 multiset，修改显然可以拆成插入删除，直接暴力更新 multiset，然后再把它在线段树上对应的点到根的路径更新一遍。

时间复杂度 $O(qk\log^2 n\log k)$

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef multiset<int, greater<int>> MS;
const int N = 1.6e5 + 5;
int n, m, q, K, head[N], to[N], nxt[N], etot, num[N];
int a[N], b[N];
inline void link(int u, int v)
{
    to[etot] = v;
    nxt[etot] = head[u];
    head[u] = etot++;
}
MS s[N];
inline void merge(int *f, int *a, int *b)
{
    static int tmp[45];
    int tot = 0;
    for (int i = 1; i <= K; i++)
        tmp[++tot] = a[i], tmp[++tot] = b[i];
    sort(tmp + 1, tmp + 1 + tot, greater<int>());
    memcpy(f + 1, tmp + 1, sizeof(int) * K);
}
struct SegTree
{
    int f[N][25];
    inline int ls(int p) { return p << 1; }
    inline int rs(int p) { return p << 1 | 1; }
    inline void push_up(int p) { merge(f[p], f[ls(p)], f[rs(p)]); }
    inline void update(int p, int l, int r, int x)
    {
        if (l == r)
        {
            memset(f[p], 0, sizeof(f[p]));
            auto it = s[num[l]].begin();
            for (int i = 1; i <= K && it != s[num[l]].end(); i++, it++)
                f[p][i] = *it;
            return;
        }
        int mid = l + r >> 1;
        if (x <= mid)
            update(ls(p), l, mid, x);
        else
            update(rs(p), mid + 1, r, x);
        push_up(p);
    }
    inline void query(int p, int l, int r, int qx, int qy, int *g)
    {
        if (qx <= l && r <= qy)
        {
            merge(g, g, f[p]);
            return;
        }
        int mid = l + r >> 1;
        if (qx <= mid)
            query(ls(p), l, mid, qx, qy, g);
        if (mid < qy)
            query(rs(p), mid + 1, r, qx, qy, g);
    }
} seg;
struct HLD
{
    int id[N], cnt, sz[N], son[N], dep[N], top[N], up[N];
    inline void dfs1(int x, int fa)
    {
        dep[x] = dep[up[x] = fa] + 1, sz[x] = 1;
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
        num[id[x] = ++cnt] = x, top[x] = tp;
        if (son[x])
            dfs2(son[x], x, tp);
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa && to[i] != son[x])
                dfs2(to[i], x, to[i]);
    }
    inline void update(int x) { seg.update(1, 1, n, id[x]); }
    inline void query(int x, int y)
    {
        int f[25];
        memset(f, 0, sizeof(f));
        while (top[x] != top[y])
        {
            if (dep[top[x]] < dep[top[y]])
                swap(x, y);
            seg.query(1, 1, n, id[top[x]], id[x], f);
            x = up[top[x]];
        }
        if (dep[x] > dep[y])
            swap(x, y);
        seg.query(1, 1, n, id[x], id[y], f);
        if (!f[1])
        {
            cout << "-1\n";
            return;
        }
        for (int i = 1; i <= K && f[i]; i++)
            cout << f[i] << ' ';
        cout << '\n';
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
    cin >> m;
    for (int i = 1, x, k; i <= m; i++)
        cin >> k >> x, s[x].insert(k), a[i] = x, b[i] = k;
    cin >> q >> K;
    for (int i = 1; i <= n; i++)
        hld.update(i);
    while (q--)
    {
        int op, x, y;
        cin >> op >> x >> y;
        if (op == 1)
            hld.query(x, y);
        else if (op == 2)
        {
            s[a[x]].erase(s[a[x]].find(b[x])), hld.update(a[x]);
            s[y].insert(b[x]), hld.update(y), a[x] = y;
        }
        else
        {
            s[a[x]].erase(s[a[x]].find(b[x]));
            s[a[x]].insert(y), hld.update(a[x]), b[x] = y;
        }
    }
    return 0;
}
```
