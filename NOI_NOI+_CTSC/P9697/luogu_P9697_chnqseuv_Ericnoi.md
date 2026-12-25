# P9697 题解

## 分析

对于这种可覆盖的操作，有一个常用的 trick：让时光倒流，于是等价于一个数被赋值后永不变动。这样通常会容易处理一些。

我们注意到 $1 \leq x_i, y_i \leq 2$，这显然是整道题的突破口。顺着这个思路不难发现：对于 $x_i = y_i = 1$ 的操作，肯定最后进行；对于 $x_i = y_i = 2$ 的操作，肯定最先进行；而对于 $x_i \neq y_i$ 的操作，则是我们处理的重点。

设想两个操作 $(x, 1, y, 2)$ 和 $(y, 1, z, 2)$，那么在第一个操作完成的前提下，进行第二个操作显然是最优的。遇见这种二元关系很难让人不想到建图。以操作为节点建图是行不通的，我们还是以元素为节点建图：对于一个操作 $(x, 1, y, 2)$，我们建一条有向边 $u \rightarrow v$。这样，在一条路径上，后面的节点显然达到了最优状态。我们可以选择开始节点。如果有“源点”（所在强连通分量入度为 $0$ 的点）已经被赋值为 $2$，那么可以无脑从它开始，否则只能随便选一个源点开始了。

## 代码实现

结算时使用 dfs 搜索图即可。

Code:

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(x, l, r) for(int x = (l) ; x <= (r) ; x++)
using namespace std;
const int N = 5e5 + 5;
const int M = 5e5 + 5;
int n, m, now, l[N], r[N], x[N], y[N], res[N];
int tot, dfn[N], low[N], st[N], top, scc[N], in[N];
bool two[N], vis[N], instk[N];
struct edge {
    int to, id;
};
vector<edge> a[N];
vector<int> ans, tmp;
void tarjan(int u) {
    dfn[u] = low[u] = ++now; st[++top] = u; instk[u] = 1;
    for(edge e : a[u]) {
        int v = e.to;
        if(!dfn[v]) tarjan(v), low[u] = min(low[u], low[v]);
        else if(instk[v]) low[u] = min(low[u], dfn[v]);
    }
    if(low[u] == dfn[u]) {
        int x; tot++; do x = st[top--], scc[x] = tot, instk[x] = 0; while(x != u);
    }
}
void dfs(int u) {
    vis[u] = 1;
    for(edge e : a[u]) {
        int v = e.to, id = e.id;
        ans.push_back(id);
        if(!vis[v]) dfs(v);
    }
}
void solve() {
    cin >> n >> m;
    now = tot = top = 0;
    ans.clear(), tmp.clear();
    rep(i, 1, n) res[i] = dfn[i] = low[i] = two[i] = vis[i] = instk[i] = in[i] = 0, a[i].clear();
    rep(i, 1, m) {
        cin >> l[i] >> x[i] >> r[i] >> y[i];
        if(x[i] == y[i] && x[i] == 2) two[l[i]] = two[r[i]] = 1, ans.push_back(i);
        else if(x[i] == y[i] && x[i] == 1) tmp.push_back(i);
        else (x[i] > y[i] ? swap(l[i], r[i]), swap(x[i], y[i]) : void()), a[l[i]].push_back({r[i], i});
    }
    rep(i, 1, n) if(!dfn[i]) tarjan(i);
    rep(u, 1, n) for(edge e : a[u]) {int v = e.to; if(scc[u] != scc[v]) in[scc[v]]++;}
    rep(u, 1, n) if(!in[scc[u]] && !vis[u] && two[u]) dfs(u);
    rep(u, 1, n) if(!in[scc[u]] && !vis[u]) dfs(u);
    for(int i : tmp) ans.push_back(i);
    reverse(ans.begin(), ans.end());
    for(int i : ans) res[l[i]] = x[i], res[r[i]] = y[i];
    cout << accumulate(res + 1, res + n + 1, 0ll) << '\n';
    for(int i : ans) cout << i << ' ';
    cout << '\n';
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    int t; cin >> t;
    while(t--) solve();
    return 0;
}
```
