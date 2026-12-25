## [P4745 [CERC2017] Gambling Guide](https://www.luogu.com.cn/problem/P4745)

> 给出一张 $n$ 个点 $m$ 条边的无向图。你需要从起点 $1$ 走到终点 $n$。当你位于节点 $u$ 时，你可以支付 $1$ 的代价并获得一次前往邻接点 $v$ 的机会，你可以选择放弃机会。你需要使最终到达终点的概率为 $1$，并最小化期望代价。输出期望值，精度要求 $10^{-6}$。
>
> $n,m \le 3\times 10^5$，3 秒，500 MB。

记 $f_u$ 为从节点 $u$ 出发到达终点的最小期望代价，$d_u$ 为节点 $u$ 的步数，$N(u)$ 为节点 $u$ 邻接点构成的集合。显然 $f_n=0$。

当我们位于节点 $u$ 且获得了去往 $v$ 的机会时，需要决策是否接受这个机会。为此，钦定一个非空集合 $S \subseteq N(u)$，当 $v \in S$ 时我们接受，否则不接受。

此时 $P(v \in S)=\frac{|S|}{d_u}$，因此在节点 $u$ 处的期望代价为 $\frac{d_u}{|S|}$。且获得 $S$ 中任意节点的概率是相同的，因此有

$$
f_u=\frac{d_u}{|S|}+\frac{1}{|S|}\sum_{v \in S} f_v=\frac{d_u+\sum_{v \in S} f_v}{|S|}
$$

从上面的式子可以看出，为了让 $f_u$ 最小，我们应当按 $f_v$ 升序将 $v$ 加入 $S$ 中。只要 $v$ 的加入可以使得 $f_u$ 最小就保留。

这一过程非常类似 Dijkstra。最优化 DP 在有环图上的转移顺序正是最短路。因此给出如下流程：

- 用一个优先队列维护 $(u,f_u)$ 二元组，初始加入 $(n,0)$；
- 每次取出堆顶节点 $u$，用 $f_u$ 去更新 $f_v$；
- 对于节点 $v$，尝试将 $u$ 加入集合 $S$，若这一操作使得 $f_v$ 更小，则保留并将 $(v,f_v)$ 入堆。

当 $u$ 出队时，所有小于 $f_u$ 的 $f_v$ 已经用来松弛过 $f_u$，故 $f_u$ 一定取到了最优。这样就不会存在重复入队答案更优的可能性，故上述算法是正确的。

注意为了防止浮点误差，不能像普通 dij 那样懒惰删除，否则会 [70pts](https://www.luogu.com.cn/record/275748590)。需要显式用一个数组判重。

复杂度 $O(m \log n)$。

:::::info[代码]
```cpp line-numbers
const int N = 3e5 + 5;
const double inf = 1e18;
int n, m, cnt[N], vis[N];
vector<int> e[N];
double f[N], sum[N];
struct node {
    int u; double d;
    node(int x = 0, double y = 0) : u(x), d(y) {}
    bool operator< (const node& a) const {return d > a.d;}
};
priority_queue<node> q;

void _main() {
    cin >> n >> m;
    for (int i = 1, u, v; i <= m; i++) {
        cin >> u >> v;
        e[u].emplace_back(v), e[v].emplace_back(u);
    }
    fill(f + 1, f + n + 1, inf), f[n] = 0;
    q.emplace(n, 0);
    while (!q.empty()) {
        auto [u, d] = q.top(); q.pop();
        if (vis[u]) continue;
        vis[u] = true;
        for (int v : e[u]) {
            if (vis[v]) continue;
            double nd = (sum[v] + f[u] + e[v].size()) / (cnt[v] + 1);
            if (nd < f[v]) f[v] = nd, sum[v] += f[u], cnt[v]++, q.emplace(v, f[v]);
        }
    }
    cout << fixed << setprecision(12) << f[1];
}
```
:::::
