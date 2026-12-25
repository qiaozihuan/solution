交换完全是幌子。

考虑没有交换。显然点对的匹配是无交的，因为假设匹配 $(u_1, v_1), (u_2, v_2)$ 两对点，且 $u_1 \leadsto v_1$ 的路径与 $u_2 \leadsto v_2$ 有交，那么调整为 $(u_1, u_2), (v_1, v_2)$ 或 $(u_1, v_2), (v_1, u_2)$ 匹配一定更优。

于是一个子树 $u$ 内最多一个点会和子树外的点匹配，即 $u \leftarrow fa_u$ 的边最多贡献一次，即当且仅当 $u$ 子树内 $1$ 的个数为奇数时会贡献一次。

根据这个设计 dp 即可。

考虑交换，肯定是交换一对 $(0, 1)$，于是相当于任选一个 $1$ 变成 $0$，一个 $0$ 变成 $1$，记状态里就行。考虑 $\sum c_i$ 是奇数的情况，即有一个 $1$ 可以不管，即可以额外地让一个 $1$ 变成 $0$。

于是 $f_{u, i = 0/1/2, j=0/1}$ 表示 $u$ 子树内有 $i$ 个 $1$ 变成 $0$，有 $j$ 个 $0$ 变成 $1$ 的最小代价。

转移考虑 $u$ 的子节点 $v$，记 $(u, v)$ 这条边的贡献，那么加上子树 $v$ 的状态是 $k, l$，只需要看 $sz_v - k + l$ 是否为奇数即可，其中 $sz_v$ 是 $v$ 子树内原本 $1$ 的个数。

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
// typedef __int128 i128;
typedef pair<int, int> pii;
const int N = 1e6 + 10, mod = 998244353;
const ll inf = 1ll << 60;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    #ifdef ONLINE_JUDGE
        return ;
    #endif
    cout << arg << ' ';
    dbg(args...);
}   
int n, col[N], sz[N];
ll f[N][3][2], g[N][3][2]; 
vector<pii>e[N];
void cmin(ll &x, ll y) { if (x > y) x = y; }
inline void dfs(int u, int fa) {
    sz[u] = col[u];
    f[u][0][0] = 0; f[u][col[u]][!col[u]] = 0;
    for (auto [v, w] : e[u]) if (v != fa) {
        dfs(v, u);
        sz[u] ^= sz[v];
        memset(g[u], 0x3f, sizeof g[u]);
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 2; j++) {
                for (int k = 0; k < 3 - i; k++) {
                    for (int l = 0; l < 2 - j; l++) {
                        cmin(g[u][i + k][j + l], f[u][i][j] + f[v][k][l] + w * ((sz[v] + k + l) & 1));
                        // + k 和 - k 对奇偶性的影响是一样的
                    }
                }
            }
        }
        memcpy(f[u], g[u], sizeof f[u]);
    }
}

int main() {
    // freopen("data.in", "r", stdin);
    // freopen("data.out", "w", stdout);
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n;
    memset(f, 0x3f, sizeof f);
    for (int i = 1; i <= n; i++) cin >> col[i];
    for (int i = 1, u, v, w; i < n; i++) {
        cin >> u >> v >> w;
        e[u].push_back({v, w}); e[v].push_back({u, w});
    }
    dfs(1, 0);
    cout << min(f[1][sz[1]][0], f[1][sz[1] + 1][1]) << '\n';
    return 0;
}
~~~
