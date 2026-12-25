注意到高度为 $h$ 的完美二叉树恰有 $2^{h + 1} - 1$ 个结点，因此 $h \le \lfloor \log_2(N + 1) \rfloor - 1 \le 15$。

进一步注意到，任意无根完美二叉树的根均唯一：当 $h = 0$ 时为唯一结点，当 $h \ge 1$ 时为唯一度数为 $2$ 的结点，因此可以直接按各连通块的根进行计数而不重复。

考虑以 $1$ 为根进行树形 DP。对于结点 $u$ 与其父亲 $fa$ 之间的边，仅有三种状态：被删除、$u$ 作为 $fa$ 在所在完美二叉树中的孩子、或 $fa$ 作为 $u$ 在所在完美二叉树中的孩子。

于是设 $f_u$ 表示删去 $(u, fa)$ 后 $u$ 子树内的合法方案数，$g_{u, h}$ 表示 $u$ 向 $fa$ 提供一棵高度为 $h$ 的完整完美二叉树的方案数，$d_{u, h}$ 表示 $u$ 所在连通块的根在 $u$ 子树内且需要 $fa$ 提供一棵高度为 $h$ 的完整完美二叉树的方案数。

转移时，枚举 $u$ 的每个儿子 $v$ 并对每个高度 $k$ 做背包合并：维护已合并儿子中选 $0$、$1$、$2$ 个 $g_{v, k}$ 以及是否已选 $1$ 个 $d_{v, k + 1}$ 的方案数，即可在 $O(\deg(u) \log N)$ 时间内更新 $g_{u, k + 1}$、$d_{u, k}$ 与 $f_u$。

最终答案即为 $f_1$。

时间复杂度 $O(N \log N)$，空间复杂度 $O(N \log N)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

const int N = 100005;
const int H = 16;
const int P = 1000000007;

int n;
vector<int> e[N];
int f[N], g[N][H + 1], d[N][H + 1];
int sg1[H], sg2[H], sc1[H], scg1[H], scg2[H];

void dfs(int u, int fa) {
    for (int v : e[u]) {
        if (v == fa) {
            continue;
        }
        dfs(v, u);
    }

    int s0 = 1, sd0 = 0;
    for (int k = 0; k < H; k++) {
        sg1[k] = sg2[k] = sc1[k] = scg1[k] = scg2[k] = 0;
    }

    for (int v : e[u]) {
        if (v == fa) {
            continue;
        }
        int fv = f[v];
        sd0 = (sd0 * fv + s0 * d[v][0]) % P;

        for (int k = 0; k < H; k++) {
            int gv = g[v][k], dv = d[v][k + 1];
            scg2[k] = (scg2[k] * fv + scg1[k] * gv + sg2[k] * dv) % P;
            scg1[k] = (scg1[k] * fv + sc1[k] * gv + sg1[k] * dv) % P;
            sc1[k] = (sc1[k] * fv + s0 * dv) % P;
            sg2[k] = (sg2[k] * fv + sg1[k] * gv) % P;
            sg1[k] = (sg1[k] * fv + s0 * gv) % P;
        }

        s0 = s0 * fv % P;
    }

    g[u][0] = s0;
    f[u] = (s0 + sd0) % P;
    for (int k = 0; k < H; k++) {
        g[u][k + 1] = sg2[k];
        d[u][k] = (sg1[k] + scg1[k]) % P;
        f[u] = (f[u] + g[u][k + 1] + scg2[k]) % P;
    }
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        e[i].clear();
    }

    for (int i = 1; i < n; i++) {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }

    dfs(1, 0);
    cout << f[1] << '\n';
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    int t;
    cin >> t;
    while (t--) {
        solve();
    }

    return 0;
}

```
