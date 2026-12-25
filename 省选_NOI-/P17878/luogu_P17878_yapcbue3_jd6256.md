## Solution
使用了提问式的格式。
::::info[hint 1 Q]
如何刻画中位数？
::::
::::info[hint 1 A]
发现中位数无法直接刻画。考虑二分答案 $ans$，将权值 $\ge ans$ 的连通块染成黑色，其余的染成白色。$ans$ 合法即要求黑色连通块数量严格大于白色连通块。
::::      

::::info[hint 2 Q]
发现还是无法直接维护。考虑刻画答案性质。有什么性质？
::::
:::::info[hint 2 A]
::::info[性质 1]
如果一个连通块连接了 $\ge 2$ 个白色连通块，则可以将它们连接起来，只可能更优。
::::
::::info[性质 2]
如果出现了两个可以同时选出来的合法子树，把它们拿出来，剩下的作为另一个连通块。得到的答案显然是合法的。
::::
:::::
::::info[hint 3 Q]
上述性质提示我们可用转移较少，可以从底向上进行树形 dp。那么，如何设计 dp 状态？
::::
:::::info[hint 3 A]
::::info[要求]
子树中黑白连通块的数量差会影响答案，必须记录。发现子树中不一定全部被选，所以子树会对父亲的连通块权值产生影响。也需要记录。
::::
::::info[做法]
维护 $dp_{u,-1/0/1}$ 表示以 $u$ 为根的子树黑白连通块之差为 $-1/0/1$，未选择节点和的最大值。若有 $\ge 2$ 个子树 $v$ 使得 $dp_{v,1}$ 存在，则一定合法。否则由性质 1，枚举下面挂了 $0/1$ 个 $dp_{1/-1}$ 进行转移。具体转移见代码。
:::::
## Code
```cpp
typedef long long ll;
#define pb push_back
#define For(i, l, r) for (auto i = (l); i <= (r); ++i)
template<typename T> inline void cmax(T& x, const T& y) { x = max(x, y); }
#define N 100500
int n, vis[N];
ll w[N], dp[N][3];
vector<int> g[N];
bool dfs(int u, int fa, ll x) {
    for (auto&v : g[u]) if (v != fa) if (dfs(v, u, x)) return 1;
    For (i, 1, 2) dp[u][i] = -2e18;
    dp[u][0] = vis[u] = 0;
    ll id = -1, p = 0, sum = w[u];
    for (auto&v : g[u]) if (v != fa && vis[v]) {
        if (~id) return 1;
        id = v; p = dp[v][2];
    } 
    for (auto&v : g[u]) if (v != fa && v != id) sum += dp[v][1];
    dp[u][1] = sum + (~id ? dp[id][1] : 0);
    if (~id) {
        if (sum + p >= x) return 1;
        vis[u] = 1, dp[u][2] = sum + p;
        cmax(dp[u][1], 0ll);
        for (auto&v : g[u]) {
            if (v == fa || v == id) continue;
            ll y = sum + p - dp[v][1] + dp[v][0];
            if (y >= x) vis[u] = 1, cmax(dp[u][2], 0ll);
            cmax(dp[u][1], y);
        }
        sum += dp[id][1];
    }
    if (sum >= x) vis[u] = 1, cmax(dp[u][2], 0ll);
    cmax(dp[u][1], sum);
    for (auto&v : g[u]) {
        if (v == fa) continue;
        ll y = sum - dp[v][1] + dp[v][0];
        if (y >= x) cmax(dp[u][1], 0ll);
        cmax(dp[u][0], y);
    }
    return 0;
}
void solve() {
    cin >> n;
    For (i, 1, n) cin >> w[i];
    For (i, 1, n) g[i].clear();
    For (i, 2, n) {
        int u, v; cin >> u >> v;
        g[u].pb(v); g[v].pb(u);
    }
    ll ans = -1e18;
    for (ll l = -1e18, r = 1e18; l <= r; ) {
        ll mid = (l + r) / 2;
        auto check = [&](ll x) -> bool {
            if (dfs(1, 0, x)) return 1;
            return vis[1] && dp[1][2] >= 0;
        };
        if (check(mid)) ans = mid, l = mid + 1;
        else r = mid - 1;
    }
    cout << ans << '\n';
}
```
