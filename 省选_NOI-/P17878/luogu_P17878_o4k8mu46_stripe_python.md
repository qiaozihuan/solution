> 给定一棵节点数为 $n$ 的无根树，点带权 $w_i$。你需要选定 $k \ge 0$ 并割去 $2k$ 条边，形成 $2k+1$ 个连通块。
>
> 定义连通块的权值为块内所有点的权值和。最大化 $2k+1$ 个连通块权值的中位数并输出。
>
> 多测，$\sum n \le 3 \times 10^5$，3.5 秒，1024 MB。

中位数最优化问题，考虑二分答案 $x$。将 $\ge x$ 的权值视作 $+1$ 分，$<x$ 的权值视作 $-1$ 分，合法当且仅当总分 $\ge 1$。

树形 DP 状态 $(a,b)$ 表示，确定部分得分为 $a$，待定连通块权值和为 $b$。

同类决策优先最大化 $a$，在此基础上最大化 $b$。证明考虑若 $a_1>a_2$ 则 $(a_1,b_1)$ 比 $(a_2,b_2)$ 领先 $2$ 分，替换 $b$ 后最多补回 $2$ 分，故 $a$ 最大不劣。

令 $f_{0/1,u}=(a_u,b_u)$ 为仅考虑 $u$ 子树，删边数目的奇偶性为 $0/1$，已割断的分数为 $a_u$，包含 $u$ 的连通块权值和为 $b_u$。合并 $v \in \text{son}(u)$ 转移：

- 保留 $u \to v$ 边，状态 $(a_u+a_v,b_u+b_v)$。
- 断开 $u \to v$ 边，状态 $\left(a_u+a_v+(-1)^{[b_v <x]},b_u\right)$。

DP 初值为 $f_{0,u}=(0,w_u),f_{1,u}=(-\infty,-\infty)$。取 $(a,b)=f_{0,\text{root}}$，最大得分就是 $a+(-1)^{[b < x]}$。

复杂度 $O(n \log V)$。

```cpp line-numbers
const int N = 1e5 + 5;
const i64 inf = 1e18;
int n; i64 a[N];
vector<int> e[N];
using node = pair<i64, i64>;

node f[2][N];
bool check(i64 x) {
    auto dfs = [&](auto&& dfs, int u, int fa) -> void {
        f[0][u] = {0, a[u]}, f[1][u] = {-inf, -inf};
        for (int v : e[u]) if (v != fa) {
            dfs(dfs, v, u);
            auto f0 = f[0][u], f1 = f[1][u];
            f[0][u] = f[1][u] = {-inf, -inf};
            for (int s : {0, 1}) {
                auto [a1, b1] = s ? f1 : f0;
                for (int t : {0, 1}) {
                    auto [a2, b2] = f[t][v];
                    chkmax(f[s^t][u], {a1 + a2, b1 + b2});
                    chkmax(f[s^t^1][u], {a1 + a2 + (b2 >= x ? 1 : -1), b1});
                }
            }
        }
    };
    dfs(dfs, 1, -1);
    auto [a, b] = f[0][1];
    return a + (b >= x ? 1 : -1) >= 1;
} 

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) e[i].clear();
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1, u, v; i < n; i++) 
        cin >> u >> v, e[u].pb(v), e[v].pb(u);
    i64 l = -inf, r = inf, res = -1;
    while (l <= r) {
        i64 mid = (l + r) >> 1;
        if (check(mid)) res = mid, l = mid+1;
        else r = mid-1;
    } 
    cout << res << '\n';
}
```
