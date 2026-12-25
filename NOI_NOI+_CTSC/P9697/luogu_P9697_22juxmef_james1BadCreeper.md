由于第二次染色是无意义操作，因此考虑逆时旅人，这样变成了只有第一次会影响。

所有的 $x=y=2$ 操作优先执行，所有的 $x=y=1$ 最后执行，然后考虑剩下的填在中间。每有一个 $x+y=3$ 执行就意味着有一个数被定死为 $1$，那么 $(l,1,r,2)$ 相当于“用 $l$ 变成 $1$ 的代价换来 $r$ 变成 $2$”，这个关系可以用有向边 $l\rightarrow r$ 刻画，发现图上的一条链只有链首是 $1$。

SCC 缩点之后只有入度为 $0$ 的点涂一个 $1$ 即可。

```cpp
#include <bits/stdc++.h>
#define FN(A) fill(A + 1, A + n + 1, 0)
using namespace std; 

int n, m, arr[500005]; 
struct Node {
    int l, x, r, y; 
} a[500005]; 
vector<int> ans, gab; 
vector<pair<int, int>> G[500005];  

int dfn[500005], low[500005], num, st[500005], tot;
int cnt, col[500005], deg[500005]; 
bool ins[500005], vis[500005], tag[500005];  
void tarjan(int x) {
    dfn[x] = low[x] = ++num; ins[st[++tot] = x] = 1; 
    for (auto [y, i] : G[x]) 
        if (!dfn[y]) tarjan(y), low[x] = min(low[x], low[y]); 
        else if (ins[y]) low[x] = min(low[x], dfn[y]); 
    if (dfn[x] == low[x]) {
        ++cnt; int y; 
        do ins[y = st[tot--]] = 0, col[y] = cnt; while (x != y); 
    }
}

void dfs(int x) {
    if (vis[x]) return; vis[x] = 1; 
    for (auto [y, i] : G[x]) ans.emplace_back(i), dfs(y); 
}

void solve(void) {
    cin >> n >> m;
    ans.clear(); gab.clear(); num = tot = cnt = 0; 
    for (int i = 1; i <= n; ++i) {
        G[i].clear(); 
        dfn[i] = low[i] = st[i] = col[i] = deg[i] = ins[i] = vis[i] = tag[i] = arr[i] = 0; 
    }
    for (int i = 1; i <= m; ++i) {
        cin >> a[i].l >> a[i].x >> a[i].r >> a[i].y; 
        if (a[i].x + a[i].y == 2) gab.emplace_back(i); 
        else if (a[i].x + a[i].y == 3) {
            if (a[i].x > a[i].y) swap(a[i].l, a[i].r), swap(a[i].x, a[i].y); 
            G[a[i].l].emplace_back(a[i].r, i); 
        } else ans.emplace_back(i), tag[a[i].l] = tag[a[i].r] = 1; 
    }
    for (int i = 1; i <= n; ++i) if (!dfn[i]) tarjan(i); 
    for (int u = 1; u <= n; ++u) for (auto [v, i] : G[u]) if (col[u] != col[v]) ++deg[col[v]]; 
    for (int i = 1; i <= n; ++i) if (!deg[col[i]] && tag[i]) dfs(i); 
    for (int i = 1; i <= n; ++i) if (!deg[col[i]]) dfs(i); 
    for (int i : gab) ans.emplace_back(i); 
    reverse(ans.begin(), ans.end()); 

    for (int i : ans) arr[a[i].l] = a[i].x, arr[a[i].r] = a[i].y; 
    int ptr = 0; 
    for (int i = 1; i <= n; ++i) ptr += arr[i]; 
    cout << ptr << "\n"; 
    for (int i : ans) cout << i << " "; cout << "\n"; 
    assert(ans.size() == m); 
}

int main(void) {
    ios::sync_with_stdio(0); 
    int T; cin >> T; 
    while (T--) solve(); 
    return 0; 
}
```
