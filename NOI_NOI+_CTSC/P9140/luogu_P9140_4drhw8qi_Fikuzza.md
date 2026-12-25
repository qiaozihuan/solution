### 前言
非常非常非常推荐到[我的博客](https://jccc0310.github.io/#/solutions/P9140)上查看（虽然目前 markdown 渲染有 bug）。

### 思路
核心思路：**同余最短路**。

注意到 $V$ 极大（$10^{12}$）但是 $v_i$ 较小（$10^5$），不难想到利用体积的同余性质。

对于巨大的背包容量 $V$，显然应该尽可能多地装入“性价比”最高的物品，但由于必须恰好装满 $V$，我们需要用其他物品来凑齐余数。

设第 $k$ 种物品的性价比最高，即 $\frac{c_k}{v_k}$ 最大。设最终方案选择的物品集合，总价值为 $C$。

我们将每种物品 $i$ 的贡献拆解来看。相对于“基准物品 $k$”，物品 $i$ 的“代价”是多少？那么实际价值 $C$ 与理想情况的差值是：
$$
\Delta = V \cdot \frac{c_k}{v_k} - C
$$
我们要最大化 $C$，等价于最小化这个差值 $\Delta$。

为了消除分数，我们将等式两边同乘 $v_k$：
$$
\Delta \cdot v_k = V \cdot c_k - C \cdot v_k
$$

假设方案中选择了 $x_i$ 个物品 $i$，则：
$$
V = \sum x_i v_i, \quad C = \sum x_i c_i
$$

代入上式：
$$
\Delta \cdot v_k = (\sum x_i v_i) c_k - (\sum x_i c_i) v_k = \sum x_i (v_i c_k - c_i v_k)
$$

我们定义每选取一个物品 $i$ 所带来的额外代价（边权）为：
$$
w_i = v_i c_k - c_i v_k
$$

由于 $k$ 是性价比最高的物品，即 $\frac{c_k}{v_k} \ge \frac{c_i}{v_i}$，移项可得 $v_i c_k - c_i v_k \ge 0$。因此，所有的边权 $w_i$ 都是非负的。这是一个关键性质，意味着我们可以使用 Dijkstra 算法。

我们现在的目标是：凑出体积 $V$，使得总的相对代价 $\sum w_i$ 最小。由于 $V$ 很大，我们主要使用物品 $k$ 填充，剩下的部分由其他物品构成。我们可以只考虑模 $v_k$ 的余数。

建图：
- **节点**：$0$ 到 $v_k - 1$，代表当前累计体积模 $v_k$ 的余数。
- **边**：对于每种物品 $i$（包括 $k$ 自己），从节点 $u$ 连向 $(u + v_i) \bmod v_k$，边权为 $w_i = v_i c_k - c_i v_k$。
- **距离** $\operatorname{dist}_r$：表示凑出体积 $V' \equiv r \pmod{v_k}$ 所需的最小相对代价。



运行一次 Dijkstra 后，对于每个询问 $V$：
1. 计算目标余数 $r = V \bmod v_k$。
2. 若 $\operatorname{dist}_{r} = \infty$，说明无法凑出该余数，输出 $-1$。
3. 否则，最大价值为：
$$\frac{V \cdot c_k - \operatorname{dist}_{r}}{v_k}$$

::::warning[注意]
这种做法隐含了一个假设，即算出的路径对应的实际体积 $V' \le V$。由于 $v_i$ 很小，最短路在图上绕圈的次数很少，实际 $V'$ 大约在 $v_{\max}^2 \approx 10^{10}$ 数量级，远小于 $V$，因此是合法的。
::::

::::success[AC 代码]
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const ll INF = 1e18;
int n, q, best_idx;
vector<int> v, c;
vector<ll> dist;

int find_best() {
    int best = 1;
    for (int i = 2; i <= n; i++)
        if ((ll)c[i] * v[best] > (ll)c[best] * v[i])
            best = i;
    return best;
}

void dijkstra() {
    dist.assign(v[best_idx], INF);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> pq;
    dist[0] = 0;
    pq.push({0, 0});
    while (!pq.empty()) {
        ll d = pq.top().first;
        int u = pq.top().second;
        pq.pop();
        if (d > dist[u])
            continue;
        for (int i = 1; i <= n; i++) {
            ll w = (ll)v[i] * c[best_idx] - (ll)c[i] * v[best_idx];
            int next = (u + v[i]) % v[best_idx];
            if (dist[u] + w < dist[next]) {
                dist[next] = dist[u] + w;
                pq.push({dist[next], next});
            }
        }
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);

    cin >> n >> q;
    v.resize(n + 1);
    c.resize(n + 1);
    for (int i = 1; i <= n; i++)
        cin >> v[i] >> c[i];
    best_idx = find_best();
    dijkstra();
    while (q--) {
        ll tot_v;
        cin >> tot_v;
        int r = tot_v % v[best_idx];
        if (dist[r] == INF)
            cout << -1 << '\n';
        else
            cout << (tot_v * c[best_idx] - dist[r]) / v[best_idx] << '\n';
    }
    return 0;
}
```
::::

::::info[AI 使用说明]
使用Gemini完善了 $\LaTeX$ 的公式，润色了**注意**的语言
::::
