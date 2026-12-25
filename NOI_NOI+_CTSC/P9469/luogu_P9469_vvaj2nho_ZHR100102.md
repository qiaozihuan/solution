考虑 $K = 0$ 的做法，此时直接用并查集维护每个内向树的根，判掉导致不合法的环，把所有其余树根有连向任意一个树根节点即可。

再拓展至 $K\ne 0$ 的做法，此时如果尝试直接贪心地合并内向树，是有后效性的，所以要么得支持撤销，要么得记录每个有向树对应的所有可能的根集合，这是不好维护的，至少我只能想到 $O(n^2)$ 的做法，而且还很难写。

于是考虑从图论的视角去刻画这个问题，发现如果一个节点 $u$ 可以作为根，那么我们建立反图后从 $u$ 开始 DFS，就一定可以在遍历所有点的同时找到这颗有向树。关于 DFS 的实现细节方面，在程序 DFS 到节点 $i$ 时，先遍历 $i$ 的必经边，然后 **暴力枚举未访问的出边**，就能做到均摊复杂度 $O(N+M+K)$。原因在于每个节点最多最为一次“未访问的出边”，且禁止边最多只有 $O(K)$ 条，我们暴力的时候最多只会遍历到 $O(K)$ 次。而未访问的出边可以使用双向链表或者 DSU 维护，禁止边可以利用哈希表或者 `map` 进行存储。

但是，我们要如何找到这样的一个根呢？如果直接暴力，是只能做到 $O(n^2)$ 的。考虑一个性质：如果从 $u$ 开始 DFS 有向图 $G = (V, E)$，假设它遍历到的点集为 $S$，当 $S\ne V$ 时，对于任意的 $v\in S$，$v$ 都不可能成为内向树的根。原因在于 $u$ 遍历到 $v$ 时，$v$ 已经走到它能抵达的所有点 $S'$ 了，因为 $S'\subseteq S$，所以以 $v$ 为根必然不可能遍历整张图的的 $|V|$ 个点。

因此可以任选一个点 $u$ 开始 DFS，并把遍历到的点集 $S$ 从 $V$ 中剥离，即令 $V\gets V \setminus S$。接下来再对 $V$ 任选一个点进行 DFS，如此循环往复，最终必然能找到一个点 $s$，它成功遍历了剩下的 $V$ 中所有点。

令 $H$ 表示最终剩下的点集 $V$，显然 $s$ 可以遍历到 $H$ 中的所有点。而根据前文的结论，如果存在这样的一个根 $r$ 可以遍历整张图，那么必然有 $r\in H$。所以我们从 $s$ 开始遍历，一定可以先遍历到 $r$，然后再从 $r$ 遍历到整张图上。因此，如果存在一个合法解 $r$，那么 $s$ 也一定是合法解。我们把点集恢复原样后，再重新从 $s$ 开始 DFS 一遍，check 一下是否有解即可。

时间复杂度 $O(N+M+K)$。



```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 3e5 + 10;
int n, m, k, unroot[N], uncnt, curm;
map<pi, bool> ban;
bitset<N> vis, ilgroot;

struct DSU {
    int fa[N];
    void init() {
        for(int i = 0; i <= n + 1; i++) {
            fa[i] = i;
        }
    }
    int findf(int x) {
        if(fa[x] != x) fa[x] = findf(fa[x]);
        return fa[x];
    }
    void combine(int x, int y) {
        int fx = findf(x), fy = findf(y);
        fa[fx] = fy;
    }
} dsu1, dsu2;

vector<int> g[N];
vector<pi> ans;

void dfs(int u) {
    vis[u] = 1;
    dsu1.combine(u, u + 1);
    for(auto v : g[u]) {
        if(vis[v]) continue;
        if(ban[{u, v}]) {
            cout << "NO\n";
            exit(0);
        }
        curm++;
        ans.push_back({v, u});
        dfs(v);
    }
    int cur = dsu1.findf(1);
    while(cur != n + 1) {
        if(ban[{u, cur}] || vis[cur] || ilgroot[cur])  {
            cur = cur + 1;
            cur = dsu1.findf(cur);
            continue;
        }
        ans.push_back({cur, u});
        dfs(cur);
        cur = dsu1.findf(cur);
    }
}

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m >> k;
    dsu1.init();
    dsu2.init();
    for(int i = 1; i <= m; i++) {
        int u, v;
        cin >> u >> v;
        u++; v++;
        if(dsu2.findf(v) == dsu2.findf(u)) {
            cout << "NO\n";
            return 0;
        }
        dsu2.combine(u, v);
        unroot[++uncnt] = u;
        ilgroot[u] = 1;
        g[v].push_back(u);
    }
    for(int i = 1; i <= k; i++) {
        int u, v;
        cin >> u >> v;
        u++; v++;
        ban[{v, u}] = 1;
    }
    for(int i = 1; i <= uncnt; i++) {
        int u = unroot[i];
        dsu1.combine(u, u + 1);
    }
    int lstroot = 1;
    for(int i = 1; i <= n; i++) {
        if(!vis[i] && !ilgroot[i]) {
            dfs(i);
            lstroot = i;
        }
    }

    ans.clear();
    curm = 0;
    dsu1.init();
    for(int i = 1; i <= uncnt; i++) {
        int u = unroot[i];
        dsu1.combine(u, u + 1);
    }
    vis.reset();
    dfs(lstroot);
    if(ans.size() != n - 1 || curm != m) {
        cout << "NO\n";
        return 0;
    }
    for(auto egs : ans) {
        cout << egs.fi - 1 << " " << egs.se - 1 << "\n";
    }
    return 0;
}
```
