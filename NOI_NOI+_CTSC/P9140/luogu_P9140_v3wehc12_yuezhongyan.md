# 思路

注意到本题 $V$ 远大于 $v$，这启示我们思考背包的本质：我们在初学背包的时候，或许都想到过一种显然错误的贪心策略：每次选性价比最高的物品（即 $\frac{c_i}{v_i}$ 最大）。这个贪心的错误性在于背包中可能有缝隙填不满而导致结果不优。受此启发，我们可以在背包的过程中先贪心的选性价比最高的物品，然后使用 dp 填满缝隙。

为方便表述，我们设性价比最高的物品为 $k$。

类似完全背包，考虑设 $f_i$ 表示 $i \equiv V \pmod{v_k}$ 下最大的 $c - \lfloor \frac{V}{v_k} \rfloor \times c_k$。

状态转移：$f_i = \max(f_i,f_{(i+v_j)\bmod {v_k}}+\lfloor \frac{i+v_j}{v_k} \rfloor \times c_k)$。

注意到这个 dp 有后效性，可以类似同余最短路的方式解决。

满足：$f_i \ge f_{i+v_j\pmod {v_k}}+\lfloor \frac{i+v_j}{v_k} \rfloor * c_k$，则由 $i$ 向 $(i+v_j)\bmod {v_k}$ 连一条边权为 $\lfloor \frac{i+v_j}{v_k} \rfloor \times c_k$ 的边。跑最长路。

一个小细节：注意到本题可能有正权边，不能使用 Dijkstra，在有性质的图上很难卡掉 spfa，所以 spfa 快的飞起。

# code

```cpp
#include <bits/stdc++.h>
#define inf 1e18
#define int long long
using namespace std;
typedef pair<int, int> pii;
const int N = 55, M = 1e5 + 5;
int n, q, k, v[N], c[N], dist[M], st[M], V;
int h[M], e[M * N << 1], ne[M * N << 1], w[M * N << 1], idx;
queue<int> Q;
void add(int a, int b, int c) {
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx ++ ;
}
signed main(void) {
    memset(h, -1, sizeof h);
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n >> q;
    k = 1;
    for (int i = 1; i <= n; i ++ ) {
        cin >> v[i] >> c[i];
        if (c[i] * v[k] > c[k] * v[i]) k = i;
    }
    for (int i = 0; i < v[k]; i ++ )
        for (int j = 1; j <= n; j ++ ) {
            if (j == k) continue;
            add(i, (i + v[j]) % v[k], c[j] - (i + v[j]) / v[k] * c[k]);
        }
    for (int i = 0; i < v[k]; i ++ ) dist[i] = -inf;
    dist[0] = 0; st[0] = 0;
    Q.push(0);
    while (Q.size()) {
        int t = Q.front(); Q.pop();
        st[t] = 0;
        for (int i = h[t]; ~i; i = ne[i]) {
            int j = e[i];
            if (dist[j] < dist[t] + w[i]) {
                dist[j] = dist[t] + w[i];
                if (!st[j]) Q.push(j), st[j] = 1;
            }
        }
    }
    while (q -- ) {
        cin >> V;
        if (dist[V % v[k]] <= -inf / 2) cout << -1 << '\n';
        else cout << 1ll * V / v[k] * c[k] + dist[V % v[k]] << '\n';
    }
    return 0;
}
```
