可以发现，之后进行的操作会将之前的操作覆盖，不好处理。假设时光倒流：一个位置一旦被覆盖后，就不会再改变了。最后倒序输出操作序列就是答案了。

$1 \le x_i, y_i \le 2$。显然有 $x_i = y_i = 2$ 的操作要先于 $x_i = y_i = 1$ 的。下面考虑 $x_i \not= y_i$ 的操作。

假设有操作 $(a, 1, b, 2)$ 和 $(b, 1, c, 2)$，则会先操作 $(a, 1, b, 2)$，这样 $b$ 的值就固定为 $2$，更优。由此想到建图，从变为 $1$ 的点向变为 $2$ 的点连有向边。

建图之后缩点。不难发现，入度为 $0$ 的 SCC 最多有一个点的最终取值为 $1$，其余均为 $2$。注意，对于入度为 $0$ 且包含 $x_i = y_i = 2$ 的 SCC，要优先选择 $x_i = y_i = 2$ 的操作，以使得全部点的取值均为 $2$。此为最优解。

```
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef pair<int, int> pii;
const int N = 500010;

int n, m, a[N], l[N], x[N], r[N], y[N];
vector<pii> e[N];
int dfn[N], low[N], scc[N], stk[N], in[N], cnt, top, tot;
bool vis[N];
vector<int> ans;

void init() {
    for (int i = 1; i <= n; i++) {
        a[i] = 0;
        dfn[i] = 0;
        low[i] = 0;
        scc[i] = 0;
        in[i] = 0;
        vis[i] = 0;
        e[i].clear();
    }
    cnt = 0;
    top = 0;
    tot = 0;
    ans.clear();
}

void tarjan(int u) {
    dfn[u] = low[u] = ++tot;
    stk[++top] = u;

    for (pii i : e[u]) {
        int v = i.first;
        if (dfn[v] == 0) {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        } else if (scc[v] == 0) {
            low[u] = min(low[u], dfn[v]);
        }
    }

    if (dfn[u] == low[u]) {
        cnt++;
        int node;
        do {
            node = stk[top--];
            scc[node] = cnt;
        } while (u != node);
    }
}

void dfs(int u) {
    if (vis[u] == true) return;
    vis[u] = true;
    for (pii i : e[u]) {
        ans.push_back(i.second);
        dfs(i.first);
    }
}

void solve() {
    cin >> n >> m;
    init();

    for (int i = 1; i <= m; i++) {
        cin >> l[i] >> x[i] >> r[i] >> y[i];
        if (x[i] == 1 && y[i] == 2) {
            e[l[i]].push_back({r[i], i});
        } else if (x[i] == 2 && y[i] == 1) {
            swap(x[i], y[i]);
            swap(l[i], r[i]);
            e[l[i]].push_back({r[i], i});
        }
    }

    for (int i = 1; i <= n; i++) {
        if (dfn[i] == 0) tarjan(i);
    }

    for (int i = 1; i <= m; i++) {
        if (x[i] == 2 && y[i] == 2) ans.push_back(i);
    }

    for (int i = 1; i <= m; i++) {
        if (x[i] == 1 && y[i] == 2) {
            if (scc[l[i]] ^ scc[r[i]]) in[scc[r[i]]]++;
        }
    }

    for (int i = 1; i <= m; i++) {
        if (x[i] == 2 && y[i] == 2) {
            if (in[scc[l[i]]] == 0) dfs(l[i]);
            if (in[scc[r[i]]] == 0) dfs(r[i]);
        }
    }
    
    for (int i = 1; i <= n; i++) {
        if (in[scc[i]] == 0) dfs(i);
    }

    for (int i = 1; i <= m; i++) {
        if (x[i] == 1 && y[i] == 1) ans.push_back(i);
    }

    reverse(ans.begin(), ans.end());
    for (int i : ans) {
        a[l[i]] = x[i];
        a[r[i]] = y[i];
    }

    ll sum = 0;
    for (int i = 1; i <= n; i++) sum += a[i];
    
    cout << sum << "\n";
    for (int i : ans) cout << i << " ";
    cout << "\n";
    
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    while(T--) solve();

    return 0;
}

```
