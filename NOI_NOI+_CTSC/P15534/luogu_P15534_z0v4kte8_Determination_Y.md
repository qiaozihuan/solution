有趣题，评价是比 T3 简单。

首先有非常牛的性质：你走形如 $v_1, v_2, \dots, v_{k - 1}, v_k, v_k, v_{k - 1}, \dots, v_2, v_1$ 那么你初始是什么走回来还是什么。

证明是简单的，一个点连着经过两次相当于没经过，归纳即可。

然后把树上路径先考虑拆成两条直链，发现 LCA 被消掉了，非常不牛。

于是拆成四条：

1. $u \to 1$
2. $1 \to$ LCA
3. LCA 的父节点 $\to 1$
4. $1 \to v$

发现抵消之后就是 $u \to v$，于是这么做是正确的。

然后考虑如何维护形如 $1 \to x$ 以及 $x \to 1$ 的路径。

首先考虑 $1 \to x$：

维护一个排列 $k$ 表示从 $1$ 走到当前节点，$i$ 会变成 $k_i$。

发现走到一个节点交换 $a, b$ 相当于交换 $k$ 中值为 $a, b$ 的两个位置，再开一个数组 $p$ 记录每个值在 $k$ 中的位置即可。

然后是 $x \to 1$：

维护一个排列 $k$ 表示从当前节点走到 $1$，$i$ 会变成 $k_i$。

发现走到一个节点交换 $a, b$ 相当于交换 $k_a, k_b$。（感性理解为交换了 $a, b$ 后面的命运）

于是做完了，复杂度 $O(n\log n + q)$，瓶颈在于求 LCA，但是我不会线性，会了也不想写。

### code

```cpp
#include <bits/stdc++.h>
#define pb push_back
#define fi first
#define se second
#define REP(i,a,b)    for(int i=(a);i<=(b);i++)
#define DEP(i,a,b)    for(int i=(a);i>=(b);i--)
#define REPc(i,a,b,c) for(int i=(a);i<=(b);i+=c)
#define DEPc(i,a,b,c) for(int i=(a);i>=(b);i-=c)
#define MIN(a,b) ((a)=min((a),(b)))
#define MAX(a,b) ((a)=max((a),(b)))
#define ADD(a,b) ((a)=((a)+(b))%mod)
#define MUL(a,b) ((a)=((a)*(b))%mod)
#define ALL(a)   (a).begin(),(a).end()
#define SZ(a)    (a).size()
#define int long long
using namespace std;
typedef pair<int,int> pii;
typedef long long ll;

namespace Yyydrasil {

    const int mxN = 1e6 + 5, mxQ = 1e6 + 5;
    int n, q, a[mxN], b[mxN], u, v;
    int s[mxQ], t[mxQ], x[mxQ];
    vector<int> edge[mxN];

    int fa[mxN], dep[mxN], eular[2 * mxN], l[mxN], r[mxN], tot;
    void dfs(int u, int f) {
        fa[u] = f, dep[u] = dep[f] + 1;
        eular[++tot] = u, l[u] = r[u] = tot;
        for (auto v : edge[u]) {
            if (v != f) {
                dfs(v, u);
                eular[++tot] = u, r[u] = tot;
            }
        }
    }

    struct ST {
        int mn[22][2 * mxN], lg2[2 * mxN];
        void init() {
            REP(i, 2, tot) lg2[i] = lg2[i >> 1] + 1;
            REP(i, 1, tot) mn[0][i] = eular[i];
            REP(j, 1, 21) {
                REP(i, 1, tot) {
                    int p1 = mn[j - 1][i];
                    int p2 = mn[j - 1][min(tot, i + (1 << (j - 1)))];
                    if (dep[p1] < dep[p2]) mn[j][i] = p1;
                    else mn[j][i] = p2;
                }
            }
        }
        int lca(int u, int v) {
            if (l[u] > l[v]) swap(u, v);
            u = l[u], v = r[v];
            int len = lg2[v - u + 1];
            int p1 = mn[len][u];
            int p2 = mn[len][v - (1 << len) + 1];
            if (dep[p1] < dep[p2]) return p1;
            else return p2;
        }
    } st;

    vector<pii> node[mxN];
    int k[mxN], p[mxN];
    void dfs_up(int u) {
        swap(k[a[u]], k[b[u]]);
        swap(p[k[a[u]]], p[k[b[u]]]);
        for (auto qry : node[u]) x[qry.fi] = k[qry.se];
        for (auto v : edge[u]) if (v != fa[u]) dfs_up(v);
        swap(p[k[a[u]]], p[k[b[u]]]);
        swap(k[a[u]], k[b[u]]);
    }

    void dfs_dn(int u) {
        swap(k[a[u]], k[b[u]]);
        swap(p[k[a[u]]], p[k[b[u]]]);
        for (auto qry : node[u]) x[qry.fi] = p[qry.se];
        for (auto v : edge[u]) if (v != fa[u]) dfs_dn(v);
        swap(p[k[a[u]]], p[k[b[u]]]);
        swap(k[a[u]], k[b[u]]);
    }

    void main() {
        cin >> n >> q;
        REP(i, 1, n) cin >> a[i];
        REP(i, 1, n) cin >> b[i];
        REP(i, 1, n - 1) {
            cin >> u >> v;
            edge[u].pb(v);
            edge[v].pb(u);
        }
        dfs(1, 0), st.init();
        REP(i, 1, q) cin >> s[i] >> t[i] >> x[i];
        REP(i, 1, n) k[i] = i, p[i] = i, node[i].clear(); REP(i, 1, q) node[s[i]]                  .pb({i, x[i]}); dfs_up(1);
        REP(i, 1, n) k[i] = i, p[i] = i, node[i].clear(); REP(i, 1, q) node[st.lca(s[i], t[i])]    .pb({i, x[i]}); dfs_dn(1);
        REP(i, 1, n) k[i] = i, p[i] = i, node[i].clear(); REP(i, 1, q) node[fa[st.lca(s[i], t[i])]].pb({i, x[i]}); dfs_up(1);
        REP(i, 1, n) k[i] = i, p[i] = i, node[i].clear(); REP(i, 1, q) node[t[i]]                  .pb({i, x[i]}); dfs_dn(1);
        REP(i, 1, q) cout << x[i] << '\n';
    }
}

signed main() {
    // freopen(".in", "r", stdin) ? void() : void();
    // freopen(".out", "w", stdout) ? void() : void();
    cin.tie(0) -> sync_with_stdio(false);
    int _T = 1;
    // cin >> _T;
    while (_T--) Yyydrasil::main();
    return 0;
}
```
