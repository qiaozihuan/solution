> 给定两棵节点数为 $n$ 的无根树 $T_1,T_2$。求点集 $S$ 的数目，满足 $T_1$ 上 $S$ 是连通块，$T_2$ 上 $S$ 是树链。
>
> 多测，$T=3$，$n \le 10^5$，5 秒，500 MB。

百度之星场上做了 1h 淀粉质，遗憾离场。

显然可以枚举树链端点 $(u,v)$，判定 $u \to v$ 上的点在 $T_1$ 上是否连通。树上连通块的经典刻画是点减边容斥。

:::::info[点减边容斥]

用于统计**树上**连通块数目。注意到 $k$ 个点的树上连通块必有 $k-1$ 条边。给定点集 $S$，则连通块数目可以写作
$$
|S|-\sum_{(u,v) \in E} [u \in S \land v \in S]
$$
左侧是 $S$ 的点数，右侧是 $S$ 内部的边数。

:::::

不妨考察 $T_2$ 是链的部分分。对右端点 $r$ 扫描线，对每个 $l$ 维护 $[l,r]$ 在 $T_1$ 上的点减边信息 $f_l$。扫描到 $r$ 时：

- 加点 $r$：全局点数 $+1$。
- 加边 $(r,u)$：在 $T_1$ 上枚举 $r$ 的邻居 $u$，令 $f_1 \sim f_u$ 的边数 $+1$。
- 答案加上全局 $=1$ 的位置数。

可以用线段树维护 $f$，支持区间 $\pm 1$，维护全局 $\min$ 以及全局 $\min$ 数目。

我们将扫描线过程上树。枚举 $v=1,2,\cdots,n$ 将 $T_2$ 的树根换为 $v$，对每个 $u$ 维护 $u \to v$ 在 $T_1$ 上的点减边信息 $f_u$。在 $T_2$ 上用 DFS 枚举 $v$，设树根从 $w$ 换为 $v$，讨论点边数目的变化：

- 加点 $v$：对 $u \notin \text{subtree}_w (v)$ 的 $f_u$ 点数 $+1$。
- 加边 $(v,y)$：在 $T_1$ 上枚举 $v$ 的邻居 $y$。
  - 若 $y \in \text{subtree}_w(v)$，在 $w$ 侧不会加边，忽略操作。
  - 若 $y = w$，对 $u \notin \text{subtree}_w (v)$ 的 $f_u$ 边数 $+1$。
  - 否则，对 $u \in \text{subtree}_w(y)$ 的 $f_u$ 边数 $+1$。
- 删点 $w$：对 $u \in \text{subtree}_w (v)$ 的 $f_u$ 点数 $-1$。
- 删边 $(w,x)$：在 $T_1$ 上枚举 $w$ 的邻居 $x$。
  - 若 $x \notin \text{subtree}_w(v)$，在 $v$ 侧不会断边，忽略操作。
  - 若 $x = v$，对 $u \in \text{subtree}_w(v)$ 的 $f_u$ 边数 $-1$。
  - 否则，对 $u \in \text{subtree}_v(x)$ 的 $f_u$ 边数 $-1$。

其中 $\text{subtree}_r(u)$ 表示 $T_2$ 上以 $r$ 为根的 $u$ 子树。换根意义下的子树 DFS 序至多 $2$ 段，仍然可以用线段树维护 $f$。

:::::info[换根意义下的子树 DFS 序]
设原树根为 $r_0$，在 $r_0$ 意义下求 DFS 序后，当前树根换为 $r$，讨论 $x$ 子树的 DFS 序：

- 若 $r=x$，则 $x$ 子树 DFS 序为 $[1,n]$。
- 若 $r \notin \text{subtree}(x)$，则 $x$ 子树 DFS 序仍为 $[\text{dfn}_x,\text{dfn}_x+\text{sz}_x)$。注意这里的 $\text{subtree}(r)$ 是在 $r_0$ 意义下定义的。
- 若 $r \in \text{subtree}(x)$，找到 $x \to r$ 路径上的第一个节点 $y$，只要取 $y$ 子树的补集，则 $x$ 子树 DFS 序为 $[1,\text{dfn}_y) \cup [\text{dfn}_y+\text{sz}_y,n]$。下图给出了这种情况的一个例子。  
  ![](https://cdn.luogu.com.cn/upload/image_hosting/9s98rkyy.png)   
  在 $r_0$ 意义下有 $\text{dep}_y=\text{dep}_x+1$，找到 $r$ 的 $\text{dep}_r-\text{dep}_x-1$ 级祖先即为 $y$，可以使用树上倍增优化。
:::::

分析 DFS 过程的复杂度。设当前位于节点 $w$，我们枚举 $v \in \text{son}(w)$ 并在 $T_1$ 上枚举 $w$ 的邻居 $x$，需要 $\text{deg}_2(w) \times \text{deg}_1(w)$ 的代价，造两个菊花就卡成 $O(n^2)$ 了。

注意到 $x$ 有效的条件是 $u \in \text{subtree}_v(x)$，至多只会对单个 $v$ 生效。考虑预处理枚举 $T_1$ 的树边 $(x,w)$，在 $T_2$ 上求出 $x$ 通过哪个 $v$ 连到 $w$，提前将 $x$ 挂到对应儿子 $v$ 上。求 $v$ 是 $T_2$ 上的 LA 问题。

DFS 访问时 $v$ 再枚举 $x$，这样 $x$ 的总访问次数是 $O(n)$ 的。对于 $(v,y)$ 直接枚举的复杂度就是对的。

注意实现细节，每条 $\ge 2$ 的链会在端点处算两次，而单点只会算一次，最终答案要去重。代码不算好写。

总复杂度 $O(n \log n)$。

```cpp line-numbers
const int N = 1e5 + 5;
int n, dn, sz[N], dep[N], dfn[N], pa[18][N];
vector<int> e1[N], e2[N];
vector<int> xv[N];

void dfs1(int u, int fa) {
    sz[u] = 1, dfn[u] = ++dn, pa[0][u] = fa;
    for (int v : e2[u]) {
        if (v == fa) continue;
        dep[v] = dep[u] + 1, dfs1(v, u), sz[u] += sz[v];
    }
}
int la(int u, int k) {
    for (int i = lg(n); i >= 0; i--)
        if (k >> i & 1) u = pa[i][u];
    return u;
}

struct segtree {
    #define ls (rt << 1)
    #define rs (rt << 1 | 1)
    int val[4*N], cnt[4*N], tag[4*N];
    void pushup(int rt) {
        val[rt] = min(val[ls], val[rs]), cnt[rt] = 0;
        if (val[rt] == val[ls]) cnt[rt] += cnt[ls];
        if (val[rt] == val[rs]) cnt[rt] += cnt[rs];
    }
    void apply(int rt, int c) {val[rt] += c, tag[rt] += c;}
    void pushdown(int rt) {
        if (tag[rt] == 0) return;
        apply(ls, tag[rt]), apply(rs, tag[rt]), tag[rt] = 0;
    }
    void build(int l = 1, int r = n, int rt = 1) {
        tag[rt] = 0;
        if (l == r) return val[rt] = 0, cnt[rt] = 1, void();
        int mid = (l + r) >> 1;
        build(l, mid, ls), build(mid + 1, r, rs), pushup(rt);
    }
    void update(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
        if (tl > tr) return;
        if (tl <= l && r <= tr) return apply(rt, c), void();
        int mid = (l + r) >> 1; pushdown(rt);
        if (tl <= mid) update(tl, tr, c, l, mid, ls);
        if (tr > mid) update(tl, tr, c, mid + 1, r, rs);
        pushup(rt);
    }
} T;

vector<pair<int, int>> subtree(int r, int x) {
    if (r == x) return {{1, n}};
    if (dfn[r] < dfn[x] || dfn[r] >= dfn[x] + sz[x]) 
        return {{dfn[x], dfn[x] + sz[x] - 1}};
    int y = la(r, dep[r] - dep[x] - 1);
    return {{1, dfn[y] - 1}, {dfn[y] + sz[y], n}};
}
void addin(int r, int x, int c) {
    for (auto [lo, hi] : subtree(r, x)) T.update(lo, hi, c);
} 
void addout(int r, int x, int c) {
    // U \ subtree_r(x) += c
    if (r == x) return;
    if (dfn[r] < dfn[x] || dfn[r] >= dfn[x] + sz[x]) {
        T.update(1, dfn[x] - 1, c);
        T.update(dfn[x] + sz[x], n, c);
    } else {
        int y = la(r, dep[r] - dep[x] - 1);
        T.update(dfn[y], dfn[y] + sz[y] - 1, c);
    }
} 

i64 ans;
void dfs2(int u, int fa) {
    auto change = [](int w, int v, int op) -> void {
        addout(w, v, +op), addin(w, v, -op);
        for (int y : e1[v]) {
            if (dfn[v] <= dfn[y] && dfn[y] < dfn[v] + sz[v]) continue; 
            if (y == w) addout(w, v, -op);
            else addin(w, y, -op);
        }
        for (int x : xv[v]) {
            if (x == v) addin(w, v, +op);
            else addin(v, x, +op);
        }
    };
    if (T.val[1] == 1) ans += T.cnt[1];
    for (int v : e2[u]) if (v != fa)
        change(u, v, 1), dfs2(v, u), change(u, v, -1);
} 

void _main() {
    cin >> n; T.build();
    for (int i = 1; i <= n; i++) e1[i].clear(), e2[i].clear(), xv[i].clear();
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e1[u].emplace_back(v), e1[v].emplace_back(u);
    }
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e2[u].emplace_back(v), e2[v].emplace_back(u);
    }
    dn = 0, dep[1] = 0, dfs1(1, 0);
    for (int i = 1; (1 << i) <= n; i++)
        for (int j = 1; j <= n; j++)
            pa[i][j] = pa[i - 1][pa[i - 1][j]];
    for (int i = 1; i <= n; i++) T.update(dfn[i], dfn[i] + sz[i] - 1, 1);
    for (int v = 1; v <= n; v++) for (int y : e1[v]) 
        if (dfn[v] < dfn[y] && dfn[y] < dfn[v] + sz[v]) 
            T.update(dfn[y], dfn[y] + sz[y] - 1, -1);
    for (int x = 1; x <= n; x++) for (int w : e1[x]) {
        if (dfn[x] < dfn[w] || dfn[x] >= dfn[w] + sz[w]) continue;
        int v = la(x, dep[x] - dep[w] - 1);
        xv[v].emplace_back(x);
    }
    ans = n, dfs2(1, -1);
    cout << ans / 2 << '\n';
} 
```
