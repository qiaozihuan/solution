# 题目大意

给定一个带边权的图，求出一条 $1$ 到 $n$ 的路径，使得前 $k$ 大的边权和尽量小。

其中，$n, m \le 3 \times 10^3$。

# 题目解法

首先我们可以想到，如果我们知道了第 $k$ 大的边权是 $w$，那么可以把所有边的边权减去 $w$，然后和 $0$ 取较大者，求出一条从 $1$ 到 $n$ 的最短路，再将答案加上 $k \times w$ 即可。

这时我们就可以想到可以枚举所有边权作为第 $k$ 大的边权求答案，但是我们需要考虑如果 $w$ 不是第 $k$ 大的边权时是否存在问题。~~很显然我们可以证明这个做法是正确的~~。

大家可以先自己分讨一下 $w$ 不是第 $k$ 大的边权时的情况再打开下面的折叠框查看。

::::info[情况一]
如果 $w$ 比实际的边权大，那么我们算出来的前 $k$ 大的边权要比实际的大，所以答案会变大。
::::

::::info[情况二]
如果 $w$ 比实际的边权小，那么会将前 $k$ 大以外的边也算入答案，所以答案会变大。
::::

现在我们知道了只有枚举的边权 $w$ 是最终答案路径的第 $k$ 大时，结果才是准确的，于是我们可以枚举所有边权作为第 $k$ 大的边权求答案，然后取最小值即可。

最后时间复杂度为 $\mathcal O(m^2 \log m)$。

# 代码

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
#define lc (p << 1)
#define rc (p << 1 | 1)
#define pii pair<int, int>
#define ull unsigned int
#define push_back emplace_back
#define push emplace
#define sqrt sqrtl
#define double long double
#define rep(i, a, b) for (register int i = (a); i <= (b); ++i)
#define per(i, a, b) for (register int i = (a); i >= (b); --i)
#define rp(i, a, b) for (register int i = (a); i < (b); ++i)
#define pr(i, a, b) for (register int i = (a); i > (b); --i)
#define inl_force __attribute__((always_inline)) inline
#define fir first
#define sec second
using namespace std;
constexpr int N = 3e3 + 5;
int n, m, k, u[N], v[N], w[N], dist[N];
priority_queue<pii, vector<pii>, greater<pii>> pq;
vector<pii> G[N];
inl_force void Dijkstra(int w) {
    memset(dist, 0x3f, sizeof dist);
    pq.push(0, 1); dist[1] = 0;
    while (pq.size()) {
        register int x = pq.top().sec, d = pq.top().fir; pq.pop();
        if (d != dist[x])    continue;
        for (auto i : G[x]) {
            if (dist[i.fir] > dist[x] + max(0ll, i.sec - w)) {
                dist[i.fir] = dist[x] + max(0ll, i.sec - w);
                pq.push(dist[i.fir], i.fir);
            }
        }
    }
}
signed main() {
    #ifndef ONLINE_JUDGE
        freopen("problem.in", "r", stdin);
        freopen("problem.out", "w", stdout);
    #endif
    ios :: sync_with_stdio (false);
    cin. tie (0), cout. tie (0);
    register clock_t time = clock();
    cin >> n >> m >> k;
    rep(i, 1, m) {
        cin >> u[i] >> v[i] >> w[i];
        G[u[i]].push_back(v[i], w[i]);
        G[v[i]].push_back(u[i], w[i]);
    }
    Dijkstra(0);
    register int ans = dist[n];
    rep(i, 1, m) {
        Dijkstra(w[i]);
        ans = min(ans, dist[n] + k * w[i]);
    }
    cout << ans << '\n';
    #ifndef ONLINE_JUDGE
        cerr << "time: " << clock() - time << "ms";
    #endif
    return 0;
}
```
::::
