还算有意思的一道题。

首先是 BST 的充要条件是中序遍历单调不降，然后子树的中序遍历肯定是全局连续的一段，具体地，是其最左边的叶子开始到其最右边的叶子结束这一段。然后这一段递增相当于不存在 $a_i > a_{i + 1}$，使用一个 BIT 维护即可。

对于查询，显然 $u$ 的子树为 BST 的一个必要条件是 $u$ 的后代的子树都是 BST，所以对于 $u$ 到 $1$ 的路径上所有点的子树，肯定有一个分界点 $x$ 满足 $x$ 的祖先都不是 BST，$u$ 到 $x$ 的所有点的子树都是 BST，倍增维护即可。

时间复杂度 $\mathcal{O}(n \log^2 n)$。

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
// typedef __int128 i128;
typedef pair<int, int> pii;
const int N = 2e5 + 10, mod = 998244353;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    cout << arg << ' ';
    dbg(args...);
}
namespace Loop1st {
int n, Q, a[N], b[N], l[N], r[N], dfn[N], L[N], R[N], f[20][N], idx;
struct Fenwick {
    int tr[N];
    void add(int x, int v) { while (x <= n) tr[x] += v, x += x & -x; }
    int ask(int x) { int res = 0; while (x) res += tr[x], x -= x & -x; return res; }
} BIT;
void dfs(int u) {
    L[u] = idx + 1;
    if (l[u]) {
        f[0][l[u]] = u; 
        dfs(l[u]);
    }
    dfn[u] = ++idx; b[idx] = a[u];
    if (r[u]) {
        f[0][r[u]] = u; 
        dfs(r[u]);
    }
    R[u] = idx;
}
bool check(int u) { return BIT.ask(R[u] - 1) - BIT.ask(L[u] - 1) == 0; }
int calc(int u) {
    if (!check(u)) return 0;
    int res = 1;
    for (int d = 18; ~d; d--) {
        if (f[d][u] && check(f[d][u])) res += 1 << d, u = f[d][u];
    }
    return res;
}
void main() {
    cin >> n >> Q;
    for (int i = 1; i <= n; i++) cin >> l[i] >> r[i];
    for (int i = 1; i <= n; i++) cin >> a[i];
    dfs(1);
    int ans = 0;
    for (int i = 1; i < n; i++) if (b[i] > b[i + 1]) BIT.add(i, 1);
    for (int i = 1; i <= n; i++) ans += check(i);
    for (int d = 1; d < 19; d++) {
        for (int i = 1; i <= n; i++) f[d][i] = f[d - 1][f[d - 1][i]];
    }
    while (Q--) {
        int u, v; cin >> u >> v;
        int x = dfn[u];
        ans -= calc(u);
        if (x > 1 && b[x - 1] > b[x]) BIT.add(x - 1, -1);
        if (x < n && b[x] > b[x + 1]) BIT.add(x, -1);
        b[dfn[u]] = v;
        if (x > 1 && b[x - 1] > b[x]) BIT.add(x - 1, 1);
        if (x < n && b[x] > b[x + 1]) BIT.add(x, 1);
        ans += calc(u);
        cout << ans << '\n';
    }
}

}
int main() {
    freopen("tree.in", "r", stdin);
    freopen("tree.out", "w", stdout);
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int T = 1;
    // cin >> T;
    while (T--) Loop1st::main();
    return 0;
}
~~~
