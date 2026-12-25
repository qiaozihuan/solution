题目中的这个式子：

$$
S_1 = \bigcap_{i=2}^{k+1} S_i
$$

是我们破局的关键。

我们不妨记 $d_{b_1}$ 为 $k_{min}$。

我们已知一棵子树中最小的深度不可能比根节点还小，也就是说对于一棵以 $i$ 为根节点的子树，该子树中所有结点的深度都必然 $\ge d_i$。

那么集合 $S_i$ 的最小值必然为 $d_{b_i}$。而 $k_{min} \in S_1$，则为使原式成立的一个必要条件为$k_{min} \in S_i$，其中 $ i \in [1, n + 1]$。

那么所有的 $d_{b_i}$ 都应该 $\le k_{min}$，但题面又给出约束，使得 $d_{b_i}$ 是一个单调不减的序列，这就意味着 $d_{b_i} = k_{min}$ 对于 $i \in [1, n]$ 恒成立。

那么题面就已经被我们简化许多了，我们可以枚举每一个可能的 $k_{min}$ 进行计算，接下来便是如何在 $k_{min}$ 确定的情况下计算方案数。

由于 $d_{b_i} = k_{min}$ 的恒成立，一个节点一旦被选中，那么它的子树结构就不会发生变化。可以考虑预处理出以 $i$ 为根的子树中的深度最大值，我们记其为 $m_i$。

假定 $S_1$ 中的最大值为 $k_{max}$，那么对于 $i \in [2, n]$，都应有 $m_{b_i} \ge k_{max}$。同时，也应至少存在一个 $i$，使得 $m_{b_i} = k_{min}$。

那么据此，我们就可以写出一段区间的贡献：

设 $m_i = t$ 的点有 $a$ 个，$m_i > t$ 的点有 $b$ 个（前提是 $d_i$ 互相相等），则贡献为：

$$
a \times (A_{a + b - 1}^{k - 1} - A_{b}^{k - 1})
$$

特殊地，在 $b = k - 1$ 时，此时我们不应减去 $A_{b}^{k - 1}$，因为此时选择这 $b$ 个结点后以 $1$ 为根节点的树的最大深度 $\le t$。

对上式求和即可。

:::info[代码如下]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const ll mod = 998244353, N = 1100000;
int A(int a, int b){
    if(a < b) return 0;
    ll rtv = 1;
    for(int i = a, cnt = 0; cnt < b; cnt++, i--) rtv = rtv * i % mod;
    return rtv;
}
vector<int> nodes[N], ech_max_depth[N];
int n, k, f[N], depth[N], global_max_depth, a, sum_a, here_max_depth, ans;
int dfs(int p, int fa){
    depth[p] = depth[fa] + 1;
    int max_depth = depth[p];
    for(int i : nodes[p]){
        if(i == fa) continue;
        max_depth = max(max_depth, dfs(i, p));
    }
    ech_max_depth[depth[p]].push_back(max_depth);
    global_max_depth = max(max_depth, global_max_depth);
    return max_depth;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> k;
    for(int i = 2; i <= n; i++) cin >> f[i], nodes[f[i]].push_back(i);
    dfs(1, 0);
    for(int i = 1; i <= global_max_depth; i++) sort(ech_max_depth[i].begin(), ech_max_depth[i].end()), ech_max_depth[i].push_back(0);
    for(int i = 1; i <= global_max_depth; i++){
        int max_size = ech_max_depth[i].size() - 1;
        if(max_size <= k) continue;
        sum_a = a = 0, here_max_depth = ech_max_depth[i][0];
        for(int j = 0; sum_a + k < max_size; j++){
            if(ech_max_depth[i][j] == here_max_depth) { a++; continue; }
            int b = max_size - sum_a - a;
            ans += a * ((A(a + b - 1, k - 1) - (b == k - 1 ? 0 : A(b, k - 1)) + mod) % mod) % mod;
            ans %= mod;
            sum_a += a, a = 1, here_max_depth = ech_max_depth[i][j];
        }
    }
    cout << (ans + mod) % mod;
}
``````
:::
