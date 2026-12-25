显然不相交可以转化为子树内、外各选一条，前缀和后转化为两点的异或和，然后考虑分别怎么计算。

子树内 01Trie + 启发式合并就好了，先计算轻儿子，不在 Trie 上打标记，然后计算重儿子打标记，然后计算轻儿子打标记并计算前面子树对该子树的贡献，最后加入当前点。

子树外，考虑求出异或和最大的点对 $(x,y)$，那么对于不在 $1$ 到 $x$ 的链或 $1$ 到 $y$ 的链的根来说，该点对在子树外，答案即为最大值。剩下两条链的答案就很好求了，从 $1$ 往下 dfs，每次把该点父亲的其他儿子加入 01Trie 即可。

时间复杂度 $O(n\log n\log w)$

代码（启发式合并改标记换成 dfs 序可能好写一点）：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 6e4 + 5;
const int M = N << 5;
int n, head[N], to[N], nxt[N], val[N], fa[N], etot;
int vis[N], a[N], in[N], out[N];
inline void link(int u, int v, int w)
{
    to[etot] = v;
    val[etot] = w;
    nxt[etot] = head[u];
    head[u] = etot++;
}
struct Trie
{
    int t[M][2], id[M], sz[M], tot;
    inline void clear()
    {
        memset(t, 0, sizeof(t)), memset(sz, 0, sizeof(sz)), tot = 0;
    }
    inline void insert(int x, int pos, int w)
    {
        int p = 0;
        for (int i = 29; ~i; i--)
        {
            int c = x >> i & 1;
            if (!t[p][c])
                t[p][c] = ++tot;
            sz[p = t[p][c]] += w;
        }
        id[p] = pos;
    }
    inline pair<int, int> query(int x)
    {
        int p = 0, res = 0;
        for (int i = 29; ~i; i--)
        {
            int c = x >> i & 1;
            if (sz[t[p][c ^ 1]])
                p = t[p][c ^ 1], res |= 1 << i;
            else
                p = t[p][c];
        }
        return {res, id[p]};
    }
} tr;
inline void init(int x)
{
    for (int i = head[x]; ~i; i = nxt[i])
        if (to[i] != fa[x])
            fa[to[i]] = x, a[to[i]] = a[x] ^ val[i], init(to[i]);
}
namespace calc_in
{
    int sz[N], son[N];
    inline void dfs1(int x)
    {
        sz[x] = 1;
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x])
            {
                dfs1(to[i]), sz[x] += sz[to[i]];
                if (sz[to[i]] > sz[son[x]])
                    son[x] = to[i];
            }
    }
    inline void solve(int x, int &ans)
    {
        ans = max(ans, tr.query(a[x]).first);
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x])
                solve(to[i], ans);
    }
    inline void dye(int x)
    {
        tr.insert(a[x], x, 1);
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x])
                dye(to[i]);
    }
    inline void undo(int x)
    {
        tr.insert(a[x], x, -1);
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x])
                undo(to[i]);
    }
    inline void dfs2(int x)
    {
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x] && to[i] != son[x])
                dfs2(to[i]), undo(to[i]), in[x] = max(in[x], in[to[i]]);
        if (son[x])
            dfs2(son[x]), in[x] = in[son[x]];
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x] && to[i] != son[x])
                solve(to[i], in[x]), dye(to[i]);
        in[x] = max(in[x], tr.query(a[x]).first), tr.insert(a[x], x, 1);
    }
    inline void main()
    {
        tr.clear();
        dfs1(1), dfs2(1);
    }
}
namespace calc_out
{
    inline void dye(int x, int &ans)
    {
        ans = max(ans, tr.query(a[x]).first), tr.insert(a[x], x, 1);
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa[x])
                dye(to[i], ans);
    }
    inline void dfs(int x)
    {
        out[x] = max(out[fa[x]], tr.query(a[fa[x]]).first), tr.insert(a[fa[x]], fa[x], 1);
        for (int i = head[fa[x]]; ~i; i = nxt[i])
            if (!vis[to[i]] && to[i] != fa[fa[x]])
                dye(to[i], out[x]);
        for (int i = head[x]; ~i; i = nxt[i])
            if (vis[to[i]] && to[i] != fa[x])
                dfs(to[i]);
    }
    inline void solve(int x)
    {
        tr.clear();
        memset(vis, 0, sizeof(vis));
        for (int p = x; p > 1; p = fa[p])
            vis[p] = 1;
        for (int i = head[1]; ~i; i = nxt[i])
            if (vis[to[i]])
                dfs(to[i]);
    }
    inline void main()
    {
        tr.clear();
        memset(out, -1, sizeof(out));
        int mx = 0, p1, p2;
        for (int i = 1; i <= n; i++)
        {
            auto t = tr.query(a[i]);
            if (t.first >= mx)
                mx = t.first, p1 = t.second, p2 = i;
            tr.insert(a[i], i, 1);
        }
        out[1] = 0, solve(p1), solve(p2);
        for (int i = 1; i <= n; i++)
            if (out[i] == -1)
                out[i] = mx;
    }
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    memset(head, -1, sizeof(head));
    cin >> n;
    for (int i = 1, u, v, w; i < n; i++)
        cin >> u >> v >> w, link(u, v, w), link(v, u, w);
    init(1), calc_in::main(), calc_out::main();
    int ans = 0;
    for (int i = 2; i <= n; i++)
        ans = max(ans, in[i] + out[i]);
    cout << ans << '\n';
    return 0;
}
```
