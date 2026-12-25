神题。

下文令 $V = 10^9$ 为值域大小。暴力直接做就是 $\mathcal{O}(V\sum m)$，显然过不了。注意到 $\sum m$ 很小，考虑对值域进行根号分治来优化。若有一个阈值 $B$，具体地，由于要求最大化的是路径上边权的乘积并且存在最大带宽的限制，我们最终答案对应的路径上必存在一条边 $(u, v, w)$ 使得 $1 \to u$ 与 $v \to n$ 的路径乘积分别小于等于 $B,~\frac{V}{B}$。考虑 meet-in-the-middle 式地，对两边分别进行 DP，再枚举中间连接的边。

具体地，设 $f_{i, j}$ 表示 $1 \to i$ 是否有合法的路径乘积为 $j \leq B$，$g_{i, j}$ 表示 $i \to n$ 路径乘积为 $j \leq \frac{V}{B}$ 时为保证其合法性 $1 \to i$ 的路径乘积最大可能是多少。$f_{i, j}$ 是容易 $\mathcal{O}(\sum mB)$ 求出的。对于 $g_{i, j}$，对于一条给定的边 $(u, v, w)$，显然有 $g_{u, jw} \leftarrow \max\left(g_{u, jw}, \min\left(p_u, \lfloor\frac{g_{v, j}}{w}\rfloor\right)\right)$，可以 Dijkstra 式地转移，时间复杂度为 $\mathcal{O}(\sum \left( m \frac{V}{B} + n \frac{V}{B} \log n \right))$。对于合并，容易利用双指针做到 $\mathcal{O}(\sum m \max(B, \frac{V}{B}))$。令 $B = \sqrt{\frac{V (m + n \log n)}{m}}$，则最终时间复杂度为 $\mathcal{O}(\sum \sqrt{V m (m + n \log n)})$，可以通过。

下文给出不精细实现的代码。码风猎奇，请谅解。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

int t, n, m, b, x, y, z; int p[109], f[1000009][109], g[1000009][109];
queue < pair <int, int> > q; priority_queue < pair <int, int> > pq;
vector < pair <int, int> > edges[109], redges[109];

int main() {
    scanf("%d", &t); for(int cs = 1; cs <= t; cs++) {
        scanf("%d %d", &n, &m); b = max((int)sqrt(1000000000 * (m + n * log2(n)) / m), 1);
        for(int i = 1; i <= n; i++) scanf("%d", p + i), edges[i].clear(), redges[i].clear();
        for(int i = 1; i <= m; i++) scanf("%d %d %d", &x, &y, &z), edges[x].emplace_back(y, z), redges[y].emplace_back(x, z);
        for(int i = 1; i <= b; i++) for(int j = 1; j <= n; j++) g[i][j] = 0; g[1][1] = 1; q.emplace(1, 1);
        while(!q.empty()) {
            auto [v, x] = q.front(); q.pop();
            for(auto [i, w] : edges[x]) if((ll)v * w <= b && v * w <= p[i] && !g[v * w][i]) { g[v * w][i] = 1; q.emplace(v * w, i); }
        }
        for(int i = 1; i <= 1000000000 / b; i++) for(int j = 1; j <= n; j++) f[i][j] = 0; f[1][n] = p[n];
        for(int i = 1; i <= 1000000000 / b; i++) {
            for(int j = 1; j <= n; j++) if(f[i][j]) pq.emplace(f[i][j], j);
            while(!pq.empty()) {
                int x = pq.top().second; pq.pop();
                for(auto [j, w] : redges[x]) if((ll)i * w <= 1000000000 / b && f[i * w][j] < min(p[j], f[i][x] / w)) {
                    f[i * w][j] = min(p[j], f[i][x] / w); if(w == 1) pq.emplace(f[i * w][j], j);
                }
            }
        }
        int ans = -1; for(int i = 1, ptr = 0; i <= n; i++) for(auto [j, w] : edges[i]) {
            ptr = 1000000000 / b; for(int k = 1; k <= b; k++) if(g[k][i]) {
                while(ptr && (ll)k * w > f[ptr][j]) ptr--;
                if(!ptr) break; ans = max(ans, k * w * ptr);
            }
        }
        printf("%d\n", ans);
    }
    return 0;
}
```
