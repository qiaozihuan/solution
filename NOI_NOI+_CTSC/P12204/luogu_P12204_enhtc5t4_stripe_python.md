> 给出一个 $n$ 个点 $m$ 条边的有向图 $G=(V,E)$，保证不存在有向奇环。找到集合 $S \subseteq V$ 使得
>
> - $\forall u,v \in S, (u,v) \notin E$。
> - $\forall v \notin S, \exists u \in S, (u,v) \in E$。
>
> 输出构造或报告无解。
>
> $n,m \le 5 \times 10^5$，3 秒，512 MB。

考虑 $G$ 是 DAG 怎么做。显然，零入度点 $v$ 一定在 $S$ 中。这样，$v$ 的后继 $u$ 就不能是 $S$ 中的点。

因此我们跑拓扑排序，每轮将零入度点加入 $S$，并将其后继标记即可。

回到原问题，仍然考虑先跑拓扑排序删掉外围的点，这样会剩下若干 SCC。

题目保证了该 SCC 无向化后是二分图。考虑取零入度 SCC 的一组黑白染色，仍然标记 $S$ 中点的后继，归纳构造即可，复杂度 $O(nm)$。

考虑优化。注意到删去一个零入度点可能会导致 SCC 被分裂，而一组黑白染色劈成两半仍然合法。故直接对删点后的图黑白染色即可。

实现方式就是先 SCC 缩点，对着缩点以后的图拓扑排序。每遍历到一个 SCC，就在其内部用拓扑排序删掉零入度点，剩下的点取黑白染色，然后更新这个 SCC 向外的支配关系。

复杂度 $O(n+m)$，注意代码细节。

```cpp line-numbers
const int N = 5e5 + 5; 
int n, m, col[N];
vector<int> e[N], re[N];

int dn, cnt, dfn[N], low[N], ins[N], bel[N];
stack<int> st;
vector<int> scc[N];
void tarjan(int u) {
    dfn[u] = low[u] = ++dn, st.emplace(u), ins[u] = true;
    for (int v : e[u]) {
        if (!dfn[v]) tarjan(v), chkmin(low[u], low[v]);
        else if (ins[v]) chkmin(low[u], dfn[v]);
    }
    if (dfn[u] != low[u]) return;
    int x; cnt++;
    do {
        x = st.top(), st.pop(), ins[x] = false;
        bel[x] = cnt, scc[cnt].emplace_back(x);
    } while (x != u);
} 

int deg[N];
void work(int id) {
    for (int u : scc[id]) deg[u] = 0;
    for (int u : scc[id]) {
        if (col[u] != -1) continue;
        for (int v : e[u]) 
            if (bel[v] == id && col[v] == -1) deg[v]++;
    }
    queue<int> q;
    for (int u : scc[id]) 
        if (col[u] == -1 && deg[u] == 0) q.emplace(u), col[u] = 1;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : e[u]) {
            if (bel[v] != id || col[v] != -1) continue;
            if (col[u] == 1) col[v] = 0, q.emplace(v);
            else if (--deg[v] == 0) col[v] = 1, q.emplace(v); 
        }
    }
    function<void(int)> dfs = [&](int u) -> void {
        for (int v : e[u]) {
            if (col[v] != -1 || bel[v] != id) continue;
            col[v] = col[u] ^ 1, dfs(v);
        }
        for (int v : re[u]) {
            if (col[v] != -1 || bel[v] != id) continue;
            col[v] = col[u] ^ 1, dfs(v);
        }
    };
    for (int u : scc[id]) if (col[u] == -1) col[u] = 1, dfs(u); 
    for (int u : scc[id]) {
        if (col[u] != 1) continue;
        for (int v : e[u]) if (bel[v] != id) col[v] = 0;
    }
}

void _main() {
    cin >> n >> m;
    for (int i = 1, u, v; i <= m; i++) {
        cin >> v >> u;
        e[u].emplace_back(v), re[v].emplace_back(u);
    } 
    for (int i = 1; i <= n; i++) if (!dfn[i]) tarjan(i);
    fill(col + 1, col + n + 1, -1);
    for (int i = cnt; i >= 1; i--) work(i);
    cout << count(col + 1, col + n + 1, 1) << '\n';
    for (int i = 1; i <= n; i++) if (col[i] == 1) cout << i << ' ';
}
```
