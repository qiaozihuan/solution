其实就是从起点经过序列上的位置走到终点，一开始想的是点带权（经过一个点统计一次权值），但这样比如 $i,j,k$ 颜色都相同就需要连 $i\rightarrow j+1,j\rightarrow k+1,i\rightarrow k+1$ 三条边，还有一些别的东西不太好刻画。

然后发现边带权就没有这个事情了，设 $j$ 是下一个最近的与 $i$ 颜色相同的位置，那么连 $i\rightarrow j$，边权为 $0$ 即可（注意序列中的最后一个要连回第一个），不需要两两连边，这样就已经能刻画所有删除操作。否则我们连 $i\rightarrow i+1$，边权为 $a_{i+1}$。这样就是求从 $0$ 到 $n+1$ 的最短路。

事实上直到过了我也不知道什么时候会出现 $m>1$，不太会构造……

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 3e5 + 5;

int n;
int s[N], a[N], lst[N], pos[N], fi[N];
vector<pair<int, int>> G[N];
pair<long, int> d[N];
bool vis[N];

int main(void) {
    ios::sync_with_stdio(false);
    cin >> n;
    for (int i = 1; i <= n; ++i) {
        cin >> s[i];
        lst[i] = pos[s[i]];
        pos[s[i]] = i;
        if (!fi[s[i]]) fi[s[i]] = i;
    }
    for (int i = 1; i <= n; ++i) cin >> a[i];

    for (int i = 1; i <= n; ++i) {
        G[i - 1].emplace_back(i, a[i]);
        if (lst[i]) G[lst[i]].emplace_back(i, 0);
    }
    for (int i = 1; i < N; ++i)
        if (pos[i] && fi[i] != pos[i]) G[pos[i]].emplace_back(fi[i], 0);
    G[n].emplace_back(n + 1, 0);
    for (int i = 1; i <= n + 1; ++i) d[i] = make_pair(1e18, 1e9);
    
    #define pii pair<pair<long, int>, int>
    priority_queue<pii, vector<pii>, greater<pii>> Q;

    Q.emplace(d[0] = make_pair(0, 1), 0);
    while (!Q.empty()) {
        int u = Q.top().second; Q.pop();
        if (vis[u]) continue; vis[u] = true;
        for (const auto& [v, w] : G[u]) {
            pair<long, int> di = make_pair(d[u].first + w, d[u].second + (v < u));
            if (di < d[v]) Q.emplace(d[v] = di, v);
        }
    }
    cout << d[n + 1].first << ' ' << d[n + 1].second << '\n';
    return 0;
}
```
