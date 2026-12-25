# P3485 [POI 2009] BAJ-The Walk of Bytie-boy 题解

## 题意

有向图 $n\le400$、$m\le6\times10^4$，边带小写字母；对每个相邻点对 $(s_i,s_{i+1})$ 求最短的回文路径，输出「长度 + 字母串」，无解输出 `-1`。

## 分析

首先不难想出一个很 naive 的做法，把原图中的点对抽象成新图中的一个点，原图中点对向两边沿相同边权的边扩展得到新的点对，对应新图中的边。跑一个 BFS 多源最短路即可。

但是建边的过程是 $O(m^2)$ 的，无法通过。究其原因是因为同时拓展两边，需要一个二重枚举。但是如果我们把向两边拓展的过程拆成两步呢？也就是说，我们设出一个中间态，代表“我已经把路径的一端拼了一条边上去了，另一端待会你找个一样边权的拼上去”。

具体地讲，我们这样设计 DP 状态和转移：

取哨兵 $\star=26$
：

- $dp_{u,v,\star}$：存在一条 $u\to v$ 的回文路径（空路径也算，所以 $dp_{i,i,\star}$ 恒真）；
- $dp_{u,v,c}$：存在一条 $u\to v$ 的路径，其字母串形如 $P+c$，其中 $P$ 是一条 $u\to w$ 的回文路径，最后再接一条字母为 $c$ 的边 $w\to v$。

转移用 BFS，拓展方式是：

$$(x,y,k)\ \longrightarrow\ \begin{cases}(x,\,y',\,c), & k=\star\ \text{且存在边 } y\to y' \text{ 字母为 } c,\\[4pt] (x',\,y,\,\star), & k=c<26\ \text{且存在边 } x'\to x \text{ 字母为 } c.\end{cases}$$


初始把长度 $0$（$dp_{i,i,26}$）和长度 $1$（$dp_{u,v,w}$）的回文都压进队列作为第 $0$ 层——奇偶两种长度必须一起从小半径扩，否则会漏一半。

另外，我们不难注意到 BFS 出的路径就一定是最短路。因为每次转移字符串的长度 $+1$，相当于状态转移图的边权均为 $1$。可以化归成 BFS 多源最短路的模型理解。所以答案有最优性。

为了输出答案，我们还得在 BFS 中维护一下每个状态是由哪个状态转移而来，实现是平凡的。

DP 数组计算完毕后，输出答案时从 $(s_i,s_{i+1},26)$ 开始一路往里查询前驱状态即可。

时间复杂度 $O(nm+n^2\Sigma)$，可以通过。

## 代码

```cpp
#include <bits/stdc++.h>
// #define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define chkmax(a, b) (a = max(a, (b)))
#define chkmin(a, b) (a = min(a, (b)))
#define mid (((l) + (r)) >> 1)
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N = 4e2 + 5;
const int A = 27;
int n, m, q, pu[N][N][A], pv[N][N][A], pc[N][N][A];
bool dp[N][N][A];
struct edge {int to, w;};
vector<edge> a[N], g[N];
void solve_dp() {
    queue<array<int, 3>> q;
    loop(i, 1, n) {
        dp[i][i][26] = 1;
        q.push({i, i, 26});
    }
    loop(u, 1, n) for(auto e : a[u]) {
        int v = e.to, w = e.w;
        dp[u][v][26] = 1;
        pc[u][v][26] = w;
        q.push({u, v, 26});
    }
    while(q.size()) {
        auto now = q.front(); q.pop();
        int u = now[0], v = now[1], w = now[2];
        if(w == 26) {
            for(auto e : a[v]) {
                int v2 = e.to, c = e.w;
                if(dp[u][v2][c]) continue;
                dp[u][v2][c] = 1;
                pv[u][v2][c] = v;
                q.push({u, v2, c});
            }
        } else {
            for(auto e : g[u]) {
                int u2 = e.to, c = e.w;
                if(c != w) continue;
                if(dp[u2][v][26]) continue;
                dp[u2][v][26] = 1;
                pu[u2][v][26] = u;
                pv[u2][v][26] = pv[u][v][c];
                pc[u2][v][26] = c;
                q.push({u2, v, 26});
            }
        }
    }
}
void print(int u, int v) {
    if(!dp[u][v][26]) return cout << -1 << '\n', void();
    vector<char> vec;
    while(pu[u][v][26]) {
        vec.push_back(pc[u][v][26] + 'a');
        int nu = pu[u][v][26], nv = pv[u][v][26];
        u = nu, v = nv;
    }
    cout << 2 * vec.size() + (u != v) << ' ';
    loop(i, 0, vec.size() - 1) cout << vec[i];
    if(u != v) cout << pc[u][v][26] + 'a';
    rloop(i, vec.size() - 1, 0) cout << vec[i];
    cout << '\n';
}
void solve() {
    cin >> n >> m;
    loop(i, 1, m) {
        int u, v; char w;
        cin >> u >> v >> w;
        a[u].push_back({v, w - 'a'});
        g[v].push_back({u, w - 'a'});
    }
    solve_dp();
    vector<int> vec;
    int q; cin >> q; while(q--) {
        int x; cin >> x;
        vec.push_back(x);
    }
    loop(i, 0, vec.size() - 2) print(vec[i], vec[i + 1]);
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    // int t; cin >> t; while(t--)
    solve();
    return 0;
}
```
