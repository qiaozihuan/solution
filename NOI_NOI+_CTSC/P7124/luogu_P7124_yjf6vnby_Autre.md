Top Cluster 分治板题。

断开一条边得到的子树，可以通过这样取得的所有簇做无交并得到：

从这条边对应的簇在 top tree 上得到的叶子节点开始向父亲跳，如果遇到一个 compress 节点且从左儿子来，取右儿子对应的簇；如果遇到一个 rake 节点且从右儿子来，结束这个过程。

考察一个链对应的 top tree（compress tree），按照每个叶子在先序遍历中的先后依此统计答案并加入集合即可。

考察一个菊花图对应的 top tree（rake tree），类似线段树分治维护区间补信息一样，将一个儿子的簇内所有点加入集合后递归处理另一个子树。

一棵 top tree 是若干 compress tree 和 rake tree 的融合。对于一棵 top tree 子树 $T$，我们着眼于子树内包含这个子树根的极大 compress tree 连通块 $S$，看子树内哪些节点 $u$ 满足，以 $u$ 为根的子树与 $S$ 中的所有点的边簇儿子有交。不难发现这些点即为从 $T$ 的根开始往 compress 点的儿子、rake 点的左儿子走走到。

所以第一轮 dfs $S$ 中的所有节点和它们的儿子，如果该点是边簇，统计答案并加入集合；如果该点是 rake 点，不断将右儿子的簇中的所有点加入集合，并向左儿子走，直到第一个非 rake 点 $x$，此时 $x$ 子树外的所有点，每个点在不在集合中的状态都是正确的，递归处理即可。做完这轮后 $T$ 内所有点都在集合中，且在操作栈的栈顶，我们将这部分删掉。

第二轮我们处理其它节点。像线段树分治一样加入一侧儿子的簇内的所有点，并递归另一侧儿子。注意原来递归处理过的点（包括根的 compress 点极大连通块中点的非 compress 点儿子一直往左儿子走到达的第一个非 rake 点）不应在这部分处理。

```cpp
#include<iostream>
#include<vector>
#include<queue>

const int N = 1e5, T = N*2;
std::vector<int>g[N];
int s[N], sn[N], o[N], p[N], t[N], w[T], ls[T], rs[T], tp[T], tt;
void pr(int u) { long long mx = -1; s[u] = 1;
    for (int v : g[u]) pr(v), s[u] += s[v],
        mx = std::max(mx, 1ll*s[v]<<32|v);
    sn[u] = (int)mx;
}
int nw(int u, int v) { return w[v] = 1, tp[v] = -1, v; }
int mg(int u, int v, int t=0) {
    ls[tt] = u, rs[tt] = v;
    w[tt] = w[u] + w[v], tp[tt] = t;
    return tt++;
}
struct cmp{bool operator()(int i, int j){return w[i]>w[j];}};
int dc(int l, int r) {
    if (r - l == 1) return o[l];
    for (int i=r, k=p[l]+p[r]>>1; --i>l;)
        if (p[i]<=k) return mg(dc(l, i), dc(i, r));
    return mg(o[l], dc(l+1, r));
}
int bd(int c) { int ct = 0;
    if (!~sn[c]) return -1;
    std::priority_queue<int, std::vector<int>, cmp>q;
    for (int u=c, x, y; ~sn[u]; u=sn[u]) {
        for (int v : g[u]) if (v != sn[u])
            x = nw(u, v), y = bd(v), q.push(~y?mg(x, y):x);
        for (; q.size() > 1; q.push(mg(x, y, 1)))
            x = q.top(), q.pop(), y = q.top(), q.pop();
        if (t[u] = nw(u, sn[u]), q.size())
            t[u] = mg(t[u], q.top(), 1), q.pop();
    }
    for (; ~sn[c]; c=sn[c], ct++)
        p[ct+1] = p[ct] + w[o[ct]=t[c]];
    return dc(0, ct);
}
void inline clr(int s) { while (s--) printf("-"); }
void sv(int u) {
    if (!~tp[u]) return void(printf("=%d", u+1));
    auto dfs1 = [&](auto dfs, int u)->void {
        if (!~tp[u]) printf("+%d", u+1);
        else dfs(dfs, ls[u]), dfs(dfs, rs[u]);
    };
    auto dfs2 = [&](auto dfs, int u)->void {
        if (tp[u] != 1) sv(u), dfs1(dfs1, u);
        else dfs1(dfs1, rs[u]), dfs(dfs, ls[u]);
    };
    auto dfs3 = [&](auto dfs, int u)->void {
        if (!~tp[u]) printf("=%d+%d", u+1, u+1);
        else if (tp[u]) dfs2(dfs2, u);
        else dfs(dfs, ls[u]), dfs(dfs, rs[u]);
    };
    auto dfs4 = [&](auto dfs, int u, bool f=0) {
        if (tp[u] != 1) return f ? void() : sv(u);
        dfs1(dfs1, rs[u]), dfs(dfs, ls[u], f), clr(w[rs[u]]);
        dfs1(dfs1, ls[u]), dfs(dfs, rs[u]), clr(w[ls[u]]);
    };
    auto dfs5 = [&](auto dfs, int u) {
        if (tp[u]) return dfs4(dfs4, u, 1);
        dfs1(dfs1, rs[u]), dfs(dfs, ls[u]), clr(w[rs[u]]);
        dfs1(dfs1, ls[u]), dfs(dfs, rs[u]), clr(w[ls[u]]);
    };
    dfs3(dfs3, u), clr(w[u]), dfs5(dfs5, u);
}
int main() {
    for (int i=0; i<N; i++) g[i].reserve(10);
    for (int n; std::cin >> n; puts("!")) {
        for (int i=1, f; i<n; i++)
            std::cin >> f, g[f-1].push_back(i);
        printf("=1+1"), tt = n, pr(0), sv(bd(0));
        for (int i=0; i<n; i++) g[i].clear();
    }
}
```
