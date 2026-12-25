对于判断两个序列不考虑顺序的情况下是否相同，我们可以利用哈希，参考 [P16590](https://www.luogu.com.cn/problem/P16590)。  
哈希函数可以用下面这个：
$$
hash = \sum cnt_i\times base^i \bmod 2^{64}
$$
这个哈希有两个优点：
1. 可差分。
2. 可以快速求出插入一个数后的 $hash$ 值，加上 $base^i$ 即可。

这题二分是显然的，对于一个二分区间 $[l,r]$，我们可以求出两条路径在只考虑 $[l,mid]$ 时的 $hash$ 值是否相同。

放到树上，我们可以求出每个节点到根节点路径的 $hash$ 值，则路径 $u$ 到 $v$ 的 $hash$ 值就是 $hash_u+hash_v-hash_{lca_{u,v}} - hash_{fa_{lca_{u,v}}}$。

思考如何快速求出每个点的 $hash$，我们考虑插入一个点上的数时有哪些点的 $hash$ 会变，显然是它的子树。于是我们可以求 $dfn$，利用子树的 $dfn$ 连续的性质，用树状数组维护 $hash$，区间加单点查即可。

最后由于到插入点的复杂度较高，考虑整体二分，总复杂度 $O((n+q)\log^2 n)$。

最后附上代码：

```cpp
// ^_~ Accepted  
// All-Kill Automaton   RP++  
// [AC] WA CE RE TLE MLE...  
  
#include <bits/stdc++.h>  
using namespace std;  
using ll = long long;  
using ull = unsigned long long;  
  
const int N = 2e5 + 10;  
  
int n;  
vector<int> adj[N];  
int c[N];  
vector<int> t[N];  
  
int q;    
struct Node {  
    int u1, v1, u2, v2;  
    int lca1, lca2;  
} qu[N];  
  
vector<int> qv;  
  
namespace Solver {  
    const ull base = 1e9 + 7;  
  
    int res[N];  
  
    ull b[N];  
  
    void init() {  
        b[0] = 1;  
        for (int i = 1; i < N; i++) {  
            b[i] = b[i - 1] * base;  
        }  
    }  
  
    int dfn[N], h[N], dfn_cnt;  
    int fa[N], dep[N];  
  
    void dfs(int p, int f) {  
        fa[p] = f;  
        dep[p] = dep[f] + 1;  
        dfn[p] = ++dfn_cnt;  
        h[p] = dfn[p];  
        for (int v: adj[p]) {  
            if (v == f) {  
                continue;  
            }  
            dfs(v, p);  
            h[p] = max(h[p], h[v]);  
        }  
    }  
  
    namespace Bitree {  
        ull tr[N];  
  
        int lowbit(int x) {  
            return x & -x;  
        }  
  
        void add(int pos, ull val) {  
            while (pos <= n) {  
                tr[pos] += val;  
                pos += lowbit(pos);  
            }  
        }  
  
        void add(int l, int r, ull val) {  
            add(l, val), add(r + 1, -val);  
        }  
  
        ull query(int pos) {  
            ull res = 0;  
            while (pos) {  
                res += tr[pos];  
                pos -= lowbit(pos);  
            }  
            return res;  
        }  
  
        void clear(int pos) {  
            while (pos <= n) {  
                tr[pos] = 0;  
                pos += lowbit(pos);  
            }  
        }  
  
        void clear(int l, int r) {  
            clear(l), clear(r + 1);  
        }  
    }  
  
    namespace LCA {  
        const int Log = 20;  
  
        int st[N][Log];  
  
        void init() {  
            for (int i = 1; i <= n; i++) {  
                st[i][0] = fa[i];  
            }  
            for (int j = 1; j < Log; j++) {  
                for (int i = 1; i <= n; i++) {  
                    st[i][j] = st[st[i][j - 1]][j - 1];  
                }  
            }  
        }  
  
        int LCA(int u, int v) {  
            if (dep[u] > dep[v]) {  
                swap(u, v);  
            }  
            int d = dep[v] - dep[u];  
            for (int a = 0; d; d >>= 1, a++) {  
                if (d & 1) {  
                    v = st[v][a];  
                }  
            }  
            if (u == v) {  
                return u;  
            }  
            for (int i = Log - 1; i >= 0; i--) {  
                if (st[u][i] != st[v][i]) {  
                    u = st[u][i], v = st[v][i];  
                }  
            }  
            return st[u][0];  
        }  
    }  
  
    void solve(int l, int r, vector<int> &u) {  
        int mid = (l + r) >> 1;  
        for (int i = l; i <= mid; i++) {  
            for (int j: t[i]) {  
                Bitree::add(dfn[j], h[j], b[i - l]);  
            }  
        }  
        vector<int> ql, qr;  
        for (int j: u) {  
            Node i = qu[j];  
            ull hash1 = Bitree::query(dfn[i.u1]) + Bitree::query(dfn[i.v1])  
                        - (Bitree::query(dfn[fa[i.lca1]]) + Bitree::query(dfn[i.lca1]));  
            ull hash2 = Bitree::query(dfn[i.u2]) + Bitree::query(dfn[i.v2])  
                        - (Bitree::query(dfn[fa[i.lca2]]) + Bitree::query(dfn[i.lca2]));  
            if (hash1 == hash2) {  
                if (l == r) {  
                    res[j] = l;  
                } else {  
                    qr.push_back(j);  
                }  
            } else {  
                if (l == r) {  
                    res[j] = l - 1;  
                } else {  
                    ql.push_back(j);  
                }  
            }  
        }  
        for (int i = l; i <= mid; i++) {  
            for (int j: t[i]) {  
                Bitree::clear(dfn[j], h[j]);  
            }  
        }  
        if (l != r) {  
            solve(l, mid, ql);  
            solve(mid + 1, r, qr);  
        }  
    }  
  
    void solve() {  
        dfs(1, 0);  
        LCA::init();  
        for (int i = 1; i <= q; i++) {  
            qu[i].lca1 = LCA::LCA(qu[i].u1, qu[i].v1);  
            qu[i].lca2 = LCA::LCA(qu[i].u2, qu[i].v2);  
        }  
        solve(0, n, qv);  
        for (int i = 1; i <= q; i++) {  
            cout << res[i] << '\n';  
        }  
    }  
}  
  
int main() {  
    ios_base::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
  
    cin >> n;  
    for (int i = 1; i < n; i++) {  
        int u, v;  
        cin >> u >> v;  
        adj[u].push_back(v);  
        adj[v].push_back(u);  
    }  
    for (int i = 1; i <= n; i++) {  
        cin >> c[i];  
        t[c[i]].push_back(i);  
    }  
    cin >> q;  
    qv.resize(q);  
    for (int i = 1; i <= q; i++) {  
        cin >> qu[i].u1 >> qu[i].v1 >> qu[i].u2 >> qu[i].v2;  
        qv[i - 1] = i;  
    }  
  
    Solver::init();  
    Solver::solve();  
  
    return 0;  
}
```
