做法和省选 D2T1 推箱子很像，甚至感觉比那个题还简单。

把一个路径拆成向上的 $u \to lca$，**负速度向上**的 $v \to lca$ 的两段两种路径。

+ 对于向上的路径，若从 $x$ 向上能和 $u$ 碰面，要求 $dep_x - dep_u = w_u$。分离变量得 $dep_x = dep_u + w_u$。
+ 对于负速度向上的路径，设到达 $x$ （即整段跑步路程结束）的时间为 $t_x$，它对 $u$ 处的检测有贡献，那么就有 $dep_x - dep_u = t_x - w_u$，分离变量得 $dep_x - t_x = dep_u - t_u$。

那么我们在树上扫描线（其实就是树上差分），用桶维护 $w_u - dep_u$，$w_u + dep_u$ 状物。由于只有子树内的贡献才合法，因此用一个经典方法：在搜子树前先给答案加上负的桶内贡献，这样就能抵消掉不合法（即子树外）的贡献。

注意处理在 $\operatorname{lca}(u, v)$ 处算重的情况。

```c++
// h 和 buc 维护的是向上的路径 (u->lca)
// g 和 buc2 维护的是负速度向上的路径 (v->lca)

void dfs(int u) {
    if (w[u] + dep[u] <= n) ans[u] -= buc[w[u] + dep[u]];
    ans[u] -= buc2[w[u] - dep[u] + n]; // 为了防止越界，buc2 下标统一加上 n 并开两倍空间
    
    for (int v : adj[u]) {
        if (v == fa[u]) continue;
        dfs(v);
    }
    
    buc[dep[u]] += hadd[u];
    if (w[u] + dep[u] <= n) ans[u] += buc[w[u] + dep[u]];
    for (int v : gadd[u]) {
        buc2[v - dep[u] + n]++;
    }
    ans[u] += buc2[w[u] - dep[u] + n];
    
    for (int v : hdel[u]) {
        buc[v]--;
    }
    for (int v : gdel[u]) {
        buc2[v]--;
    }
}   

void solve() {
    cin >> n >> Q;
    F (i, 1, n - 1) {
        int u, v; cin >> u >> v;
        adj[u].pb(v); adj[v].pb(u);
    }
    LCA::dfs(1);
    LCA::init();
    F (i, 1, n) {
        cin >> w[i];
    }
    vla<pii> q(Q + 1);
    #define u first
    #define v second
    F (i, 1, Q) {
        cin >> q[i].u >> q[i].v;
        int anc = lca(q[i].u, q[i].v);
        int Dis = dep[q[i].u] + dep[q[i].v] - 2 * dep[anc];
        if (anc == q[i].u) {
            gadd[q[i].v].pb(Dis);
            gdel[anc].pb(Dis - dep[q[i].v] + n);
        } else if (anc == q[i].v) {
            hadd[q[i].u]++;
            hdel[anc].pb(dep[q[i].u]);
        } else {
            hadd[q[i].u]++;
            hdel[anc].pb(dep[q[i].u]);

            gadd[q[i].v].pb(Dis);
            gdel[anc].pb(Dis - dep[q[i].v] + n);
            
            if (dep[q[i].u] - dep[anc] == w[anc]) { // 处理算重
                ans[anc]--;
            }
        }   
    }
    dfs(1);
    F (i, 1, n) {
        cout << ans[i] << " \n"[i == n];
    }
}   
```
