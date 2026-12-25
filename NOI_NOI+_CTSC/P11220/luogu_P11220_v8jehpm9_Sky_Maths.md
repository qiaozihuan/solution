本文证明可能较为冗长，当做抛砖引玉，希望有更简单的证法。

考虑有 4 种操作，发现 1 和 2，3 和 4 互为相反操作。

想到转换成图上问题，就可以解决这道题。

建图方式：若 $x$ 和 $y$ 可以相互转化，则在 $x, y$ 之间连边。

**发现完美序列和得到的图上的一条不经过重复点的路径（简单路径）等价。** 

那么对于 $(x, y)$，任意连接 $x, y$ 的简单路径都是一个完美序列 $b$。

令所有 $b$ 都要经过的点为“关键点”，可能经过的点为“可能点”。有一个点双圆方树的基础结论，若建出点双圆方树，则关键点就是 $x, y$ 上的圆点，而“可能点”就是与 $(x, y)$ 上的方点相邻的非圆点。

对于一个 $z$，$(x, y, z)$ 是一个“好的”三元组（即存在 $c$）等价于在图上存在一条以 $z$ 为起点的简单路径 $c = z,\dots, t$，使 $t$ 是 $c$ 中唯一关键点且不经过“可能点”。

证明：
1. 若没有关键点和可能点，显然不行。
2. 若只有一个可能点，可以不经过。
3. 同时存在一个关键点和可能点，或两个处于不同点双内的可能点，则一定存在一个 $b$ 同时经过这两个点，多余的只要选两个即可
4. 若有两个可能点，且不能选出一条路径不经过任何被选的点，则选取两条除关键点外不相交的路径，设为 $p_1,p_2$，经过的可能点为 $u_1, u_2$，因为 $u_1\to u_2$ 中有一条完全由可能点构成的路径（$c$ 走过的），那么可以从 $x$ 沿 $p_1$ 走到 $u_1$，从 $u_1$ 沿 $c$ 走到 $u_2$，再从 $u_2$ 沿 $p_2$ 走到 $y$，这是一条经过了至少两个可能点的简单路径。

那么在圆方树上考虑对于一对 $(x, y)$ 不会对哪些 $z$ 产生贡献，即和 $(x, y)$ 的最近公共点在方点上的。

可以想到对于每个方点，对于其每个 $subtree(v)$，整体减去其作为最近相同点的方案数（即在其余的子树中任选两个属于不同子树的点作为 $(x, y)$ 的方案数），可以简单算，具体就是在除 $v$ 子树外任选两个的方案减去选到同一个子树的方案。

时间复杂度 $\mathcal O(n\log n)$，瓶颈在建边，应该可以做到 $\mathcal O(n)$。

## 代码
```cpp
const int N = 3e5 + 9;

int n, w, tp, dfc, scc;
int dfn[N], low[N], sta[N], sz[N * 2], fa[N * 2];
LL sum[N * 2], ans[N * 2];
vector <int> G[N], T[N * 2];

void adde(int u, int v) { G[u].EB(v), G[v].EB(u);}

void tarjan(int u) {
    low[u] = dfn[u] = ++dfc;
    sta[++tp] = u;
    for (int v : G[u]) {
        if (!dfn[v]) {
            tarjan(v);
            cmin(low[u], low[v]);
            if (low[v] == dfn[u]) {
                ++scc;
                for (int x = 0; x != v; --tp) {
                    x = sta[tp];
                    T[scc].EB(x);
                    T[x].EB(scc);
                }
                T[scc].EB(u), T[u].EB(scc);
            }
        } else {
            cmin(low[u], dfn[v]);
        }
    }
}

void add(int u, int v, LL var) {
    // u->v 的 v 子树加
    // printf("    u = %d, v = %d, var = %lld\n", u, v, var);

    if (fa[u] == v) sum[0] += var, sum[u] -= var;
    else sum[v] += var;
}

void dfs1(int u, int lst = -1) {
    fa[u] = lst;
    for (int v : T[u]) if (v != lst) {
        // printf("    %d -> %d\n", u, v);

        dfs1(v, u);
        sz[u] += sz[v];
    }
}

vector <int> vec;

void dfs2(int u, int lst = -1) {
    for (int v : T[u]) if (v != lst) {
        dfs2(v, u);
    }

    if (u <= n) return ;

    vector <int> ().swap(vec);
    for (int v : T[u]) if (v != lst) {
        vec.EB(sz[v]);
    }
    vec.EB(n + 1 - sz[u]);

    // printf("    u = %d, sz = ", u); for (int v : vec) printf("%d, ", v); printf("\n");

    LL sum = 0;
    for (int s : vec) sum = sum + 1ll * s * (s - 1);

    for (int v : T[u]) if (v != lst) {
        add(u, v, 1ll * (n + 1 - sz[v]) * (n + 1 - sz[v] - 1) - sum + 1ll * sz[v] * (sz[v] - 1));
    }
    add(u, lst, 1ll * sz[u] * (sz[u] - 1) - sum + 1ll * (n + 1 - sz[u]) * (n + 1 - sz[u] - 1));
}

void dfs3(int u, int lst = -1) {
    for (int v : T[u]) if (v != lst) {
        sum[v] += sum[u];
        dfs3(v, u);
    }
}

void skymaths() {
    read(n, w);
    rep (i, 1, n) {
        adde(i / 3, i);
    }
    rep (x, 0, w) {
        if (x % 3 == 0) continue;
        int _ = x % 3; int ret = x / 3;
        // while (_ <= ret) _ *= 3;
        // 注意不能这么写，因为这样有可能 ret 最高位为 1 但是 _ = 2/lh
        while (ret) ret /= 3, _ *= 3;
        int y = x / 3 + _;
        if (y <= n) {
            adde(x, y);
        }
    }

    dfc = 0, scc = n;
    tarjan(0);

    rep (i, 0, n) sz[i] = 1;
    dfs1(0);
    dfs2(0);
    dfs3(0);

    rep (z, 0, n) {
        ans[z] = 1ll * (n + 1) * n - sum[z];
    }

    rep (z, 0, n) {
        write(ans[z]);
    }
}
```
