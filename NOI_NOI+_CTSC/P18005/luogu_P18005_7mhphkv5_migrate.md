平面图好玩。

::::info[性质 $1$]
平面图中一定存在一个度数不超过 $5$ 的点。

考虑反证，当每个点的度数至少为 $6$ 时，有 $\sum \text{deg}\ge 6n$，又因为 $\sum\text{deg}=2m$，故 $2m\ge6n$，即 $m\ge3n$。根据平面图经典结论，$m\le3n-6$，矛盾。
::::

::::info[性质 $2$]
本题的答案不超过 $5$。

设平面图的面数为 $f$，平面图的最小环长为 $k$，与第 $i$ 个面相邻的边数为 $l_i$。显然有 $\sum l\ge fk$，根据欧拉定理，$f=m-n+2$，即 $\sum l\ge (m-n+2)k$。又因为每条边最多对 $\sum l$ 造成两次贡献，故 $\sum l\le 2m$，结合上一个式子有 $(m-n+2)k\le 2m$，解得 $k\le \frac{2m}{m-n+2}$。

在本题中，最小度数为 $3$，故 $\sum \text{deg}\ge 3n$，又因为 $\sum \text{deg}=2m$，故 $2m\ge3n$，即 $m\ge\frac{3}{2}n$。

设 $f(x)=\frac{2x}{x-n+2}$，对 $f$ 求导得 $f'(x)=-\frac{2n-4}{(x-n+2)^2}$。由 $n\ge4$ 得 $f'(x)<0$，即原函数在实数域单调递减，故 $k\le\frac{2m}{m-n+2}\le\frac{6n}{n+4}<6$。由于 $k$ 是整数，故 $k$ 的最大值为 $5$。
::::

根据性质 $2$，我们只需要判断是否存在三元环以及四元环。用一般图的方式判定只能做到 $O(m^{1.5})$，考虑如何优化。性质 $1$ 启示我们可以考虑将枚举次数缩小到 $O(1)$。

考虑依次删掉度数不超过 $5$ 的点，根据性质 $1$，我们总能找到这些点，这个可以用拓扑排序完成。以删除的顺序定向，我们可以得到一个最大出度不超过 $5$ 的有向图，因为这个图存在拓扑序，所以它一定是一个 DAG。

因为我们将无向图转化为了有向图，所以必然会多很多分讨。考虑枚举最先删除的点，对于三元环，我们枚举最先删除的点指向的两个点，若这两个点有边，则原图一定存在三元环。由于该图是个 DAG，所以不会出现 $i\rightarrow j\rightarrow k\rightarrow i$ 的情况。

对于四元环，分为 $i\rightarrow j\rightarrow l,i\rightarrow k\rightarrow l$、$i\rightarrow l,i\rightarrow j\rightarrow k\rightarrow l$、$i\rightarrow k,j\rightarrow k,i\rightarrow l,j\rightarrow l$ 三种情况。对于前两种情况可以枚举与 $i$ 直接相连的 $j,l$ 和与 $j$ 相连的 $k$，并判断 $k$ 和 $l$ 是否有连边。对于第三种情况，可以发现 $k,l$ 恰好同时是 $i,j$ 指向的点，对于这种情况，存在所有的 $(k,l)$ 对并判断是否有重复即可。

于是做完了，时间复杂度 $O(n\log n)$，用桶排可以做到严格线性，带一个 $625$ 的超大常数。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

using i32 = int32_t;
using i64 = int64_t;
using ui32 = uint32_t;
using ui64 = uint64_t;

namespace strdp {
    const int N = 1e5;
    int n, m, out[N + 5], tim[N + 5];
    vector<int> g[N + 5], g2[N + 5];
    bool vis[N + 5];
    bool check(int x, int y) {
        if (tim[x] > tim[y]) swap(x, y);
        for (int i : g2[x]) {
            if (i == y) return 1;
        }
        return 0;
    }
    void main() {
        cin >> n >> m;
        for (int i = 1; i <= n; i++) {
            int x, y;
            cin >> x >> y;
        }
        vector<pair<int, int>> e;
        for (int i = 1; i <= m; i++) {
            int u, v;
            cin >> u >> v;
            g[u].push_back(v);
            g[v].push_back(u);
            ++out[u], ++out[v];
            e.push_back({u, v});
        }
        queue<int> q;
        for (int i = 1; i <= n; i++) {
            if (out[i] <= 5) q.push(i);
        }
        int c = 0;
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            if (vis[u] || out[u] > 5) continue;
            vis[u] = 1;
            tim[u] = ++c;
            for (int v : g[u]) {
                if (vis[v]) continue;
                out[v]--;
                if (out[v] <= 5) q.push(v);
            }
        }
        for (const auto &[u, v] : e) {
            if (tim[u] < tim[v]) g2[u].push_back(v);
            else g2[v].push_back(u);
        }
        for (int i = 1; i <= n; i++) {
            for (int j : g2[i]) {
                for (int k : g2[i]) {
                    if (j <= k) continue;
                    if (check(j, k)) {
                        cout << 3 << "\n";
                        return;
                    }
                }
            }
        }
        for (int i = 1; i <= n; i++) {
            for (int j : g2[i]) {
                for (int k : g2[i]) {
                    if (j == k) continue;
                    for (int l : g2[k]) {
                        if (l == i || l == j || l == k) continue;
                        if (check(l, j)) {
                            cout << 4 << "\n";
                            return;
                        }
                    }
                }
            }
        }
        map<pair<int, int>, int> t;
        for (int i = 1; i <= n; i++) {
            for (int j : g2[i]) {
                for (int k : g2[i]) {
                    if (j <= k) continue;
                    t[pair<int, int>({j, k})]++;
                    if (t[pair<int, int>({j, k})] >= 2) {
                        cout << 4 << "\n";
                        return;
                    }
                }
            }
        }
        cout << 5 << "\n";
    }
}

i32 main() {

    int t = 1;
    // cin >> t;

    while (t--) strdp::main();
    return 0;
}
```
::::
