首先考虑一开始的游戏，容易发现若定义 $f_u$ 表示 $u$ 子树内的最大高度（就是 SG 函数），则局面 SG 值为 $S=\bigoplus_i[a_i\bmod 2=1]f_i$。因此如果考虑后手增加棋子的操作，即相当于 $\max_i f_i<S$ 则先手胜（因为此时无法异或上一个 $f_i$ 来使得 $S'=0$）。

发现 $S$ 会随根的变化而变化，首先容易换根 dp 预处理出对于所有 $u$ **以其为根**时初始的 $S_u$。以 $u$ 为根的 $\max_i f_i$ 其实就是从 $u$ 出发的最远长度，记为 $mx_u$。

此时考虑将一个位置 $u$ 取反，对所有 $S_u$ 的影响。取出从 $u$ 出发最长路径上（就是 $mx_u$ 对应路径）对应的邻点 $v$，并假设删除边 $(u,v)$。此时对于 $u$ 所在连通块内的 $S$ 异或上 $mx_u$（即以其为根时 $u$ 的最长距离），而对于 $v$ 所在连通块内的 $S$ 异或上 $u$ 在其连通块内的最长距离（就是次长距离 $se_u$）。拍到 dfn 序上就是 $O(1)$ 次区间修改，需要单点查询 $S_u$，容易维护。此时 $u$ 为根时先手胜的条件为 $mx_u<S_u$。

考虑如何求 $u$ 所有邻点的答案之和。首先对于 $u$ 和 $fa_u$ 单独计算，问题变为求 $\displaystyle\sum_{v\in son(u)}[mx_v<S_v]$。考虑长链剖分（其实就是求 $f$ 时做的事），注意到在一次操作中，一个轻儿子异或上的值与其父亲**几乎**一致（有一种特殊情况在下段）。因此将 $S_u$ 拆成初值 $S'_u$ 和异或值 $F_u$，即 $S_u=S'_u\oplus F_u$，对于 $u$ 为轻儿子时应当有 $F_u=F_{fa_u}$。此时原式变为 $\displaystyle\sum_{v\in son(u)}[mx_v<S'_v\oplus F_u]=\sum_{v\in son(u)}[(mx_u+1)<S'_v\oplus F_u]$ 其中 $S'_v$ 为定值。对于每个点，对其所有轻儿子开一棵 01Trie 即可维护。

不过上面说的是“几乎”一致，当修改 $u$ 时，**若 $u$ 是其父亲的轻儿子，且 $u$ 的最长路径的邻点为其父亲**，$F_u\neq F_{fa_u}$。不过只有这一个点有问题，只需要在 $fa_u$ 的 01Trie 上修改一下即可（相当于直接修改其初始值 $S'_u$）。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;
int n, m;
bool a[N];
vector<int> G[N];
namespace Trie {
    const int N = 3e7 + 10;
    int ch[N][2], siz[N], tot, root[N];
    void _modify(int &p, int x, int v) {
        if (!p) p = ++tot;
        siz[p] += v;
        int u = p;
        for (int i = 30; i >= 0; i--) {
            bool c = x >> i & 1;
            if (!ch[u][c]) ch[u][c] = ++tot;
            u = ch[u][c], siz[u] += v;
        }
    }
    int _query(int p, int dep, int x, int y) {
        if (!p) return 0;
        if (dep < 0) return siz[p];
        bool bx = x >> dep & 1, by = y >> dep & 1;
        if (bx == 0) return (by == 0 ? _query(ch[p][0], dep - 1, x, y) + siz[ch[p][1]] : _query(ch[p][1], dep - 1, x, y));
        else return (by == 0 ? _query(ch[p][1], dep - 1, x, y) + siz[ch[p][0]] : _query(ch[p][0], dep - 1, x, y));
    }
    void insert(int id, int v) { _modify(root[id], v, 1); }
    void erase(int id, int v) { _modify(root[id], v, -1); }
    // y <= (x ^ val)
    int query(int id, int x, int y) { return _query(root[id], 30, x, y); }
}  // namespace Trie
namespace SegTree {
    int val[N << 2];
    int _query(int p, int l, int r, int x, int y) {
        if (x <= l && r <= y) return val[p];
        int mid = (l + r) >> 1, res = 0;
        if (x <= mid) res ^= _query(p << 1, l, mid, x, y);
        if (mid < y) res ^= _query(p << 1 | 1, mid + 1, r, x, y);
        return res;
    }
    void _modify(int p, int l, int r, int x, int v) {
        if (l == r) return val[p] ^= v, void();
        int mid = (l + r) >> 1;
        if (x <= mid) _modify(p << 1, l, mid, x, v);
        else _modify(p << 1 | 1, mid + 1, r, x, v);
        val[p] = val[p << 1] ^ val[p << 1 | 1];
    }
    void modify(int l, int r, int v) {
        if (l > r) return;
        _modify(1, 1, n, l, v);
        if (r < n) _modify(1, 1, n, r + 1, v);
    }
    int query(int x) { return _query(1, 1, n, 1, x); }
}  // namespace SegTree
int fa[N], mx[N], se[N], hson[N], siz[N], dfn[N], to[N], S[N], T[N];
void dfs0(int u, int _f) {
    static int _d = 0;
    dfn[u] = ++_d, fa[u] = _f, siz[u] = 1;
    for (auto v : G[u]) {
        if (v == _f) continue;
        dfs0(v, u);
        siz[u] += siz[v];
        if (hson[u] == 0 || mx[hson[u]] < mx[v]) hson[u] = v;
        if (mx[u] < mx[v] + 1) se[u] = mx[u], mx[u] = mx[v] + 1;
        else se[u] = max(se[u], mx[v] + 1);
    }
    to[u] = hson[u];
    if (a[u]) S[1] ^= mx[u];
}
void dfs1(int u) {
    for (auto v : G[u]) {
        if (v == fa[u]) continue;
        int w = (v == to[u] ? se[u] : mx[u]);
        if (mx[v] < w + 1) se[v] = mx[v], mx[v] = w + 1, to[v] = u;
        else se[v] = max(se[v], w + 1);
        S[v] = S[u];
        S[v] ^= ((a[u] && to[u] == v) ? mx[u] ^ se[u] : 0);
        S[v] ^= ((a[v] && to[v] == u) ? mx[v] ^ se[v] : 0);
        dfs1(v);
    }
}
void updst(int u, int vi, int vo) {
    SegTree::modify(dfn[u], dfn[u] + siz[u] - 1, vi);
    SegTree::modify(1, dfn[u] - 1, vo), SegTree::modify(dfn[u] + siz[u], n, vo);
}
void upd(int u) {
    if (to[u] == fa[u]) {
        if (hson[fa[u]] != u) {
            Trie::erase(fa[u], T[u]);
            T[u] ^= mx[u] ^ se[u];
            Trie::insert(fa[u], T[u]);
        }
        updst(u, mx[u], se[u]);
    } else {
        updst(to[u], se[u], mx[u]);
    }
}
bool check(int u) { return u ? mx[u] < (S[u] ^ SegTree::query(dfn[u])) : 0; }
int qry(int u) { return Trie::query(u, SegTree::query(dfn[u]), mx[u] + 2) + check(u) + check(fa[u]) + check(hson[u]); }
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int cid;
    cin >> cid >> n >> m;
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        G[u].push_back(v), G[v].push_back(u);
    }
    for (int i = 1, x; i <= n; i++) cin >> x, a[i] = x & 1;
    dfs0(1, 0), dfs1(1);
    for (int u = 1; u <= n; u++) {
        T[u] = S[u];
        // cerr << S[u] << " \n"[u == n];
        for (auto v : G[u]) {
            if (v == fa[u] || v == hson[u]) continue;
            Trie::insert(u, S[v]);
        }
    }
    for (int i = 1, x, y; i <= m; i++) {
        cin >> x >> y;
        upd(x);
        cout << qry(y) << '\n';
    }
    return 0;
}
```
