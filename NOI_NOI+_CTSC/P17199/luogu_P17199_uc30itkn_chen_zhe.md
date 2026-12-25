本题可以转化为一个只有 $O(N)$ 个点、$O(N)$ 条边的最小割问题。用 Dinic 求解，总时间复杂度为 $O(N^3)$，并且可以直接从最小割还原雇用名单。

**用前缀奇偶性表示雇用方案。**

第 $d$ 天夜间工作的员工，恰好来自第 $d$ 天和第 $d+1$ 天白天工作的两批员工。因此，只要保证每一天白天雇用的人数为偶数，所有夜间的人数也一定为偶数。约定第 $0$ 天和第 $T+1$ 天白天没有员工，就能统一处理最前、最后两个夜间。

将同一天的应聘者按熟练度从小到大排列，设编号依次为 $i_1,i_2,\ldots,i_k$。令 $p_j$ 表示前 $j$ 人中被雇用人数的奇偶性，偶数为 $0$，奇数为 $1$。其中 $p_0=p_k=0$，只有 $p_1,\ldots,p_{k-1}$ 是待决定的变量。第 $i_j$ 人被雇用，当且仅当 $p_{j-1}\ne p_j$。所以，任意一组内部状态都唯一对应一个人数为偶数的雇用方案，反之也成立。所有天合计最多只有 $N$ 个变量。

接下来，将目标取相反数，改为最小化“基本工资 $+$ 夜间补贴 $-$ 生产利润”。我们会把它写成两类费用：某个状态为 $1$ 时产生的费用，以及两个状态不同时产生的非负费用。

**先处理基本工资和白天利润。**

对于第 $i_j$ 人，基本工资为 $C_{i_j}|p_j-p_{j-1}|$。生产利润也能用同样的两个状态表示：

| 前一状态 $p_{j-1}$ | 当前状态 $p_j$ | 是否雇用 | 对生产利润的贡献 |
| --- | --- | --- | --- |
| $0$ | $0$ | 否 | $0$ |
| $1$ | $1$ | 否 | $0$ |
| $0$ | $1$ | 是，作为一组中熟练度较小的人 | $-B_{i_j}$ |
| $1$ | $0$ | 是，作为一组中熟练度较大的人 | $+B_{i_j}$ |

因此，生产利润的相反数为 $B_{i_j}(p_j-p_{j-1})$。将同一天所有人的这一项相加，因为首尾状态为 $0$，每个内部状态 $p_j$ 的系数就是 $B_{i_j}-B_{i_{j+1}}$。记所有变量的线性系数为 $h_u$，便得到若干项 $h_up_u$，其中 $h_u$ 允许为负数。

**夜间补贴可以拆成相邻熟练度之间的费用。**

考虑某个夜间，把该夜的所有应聘者按熟练度排序。对于两个相邻的熟练度 $a<b$，设熟练度不超过 $a$ 的已雇用人数为 $q$。如果 $q$ 为奇数，就有一组员工的两人分别位于这段空隙两侧，因而这段长度 $b-a$ 要计入夜间补贴；如果 $q$ 为偶数，就没有配对跨过这段空隙。这是因为员工总是按顺序两两配对：前缀人数为奇数，恰好表示还有一人需要与后面的人配对。将所有空隙的贡献相加，就得到了每组熟练度之差的总和。即使某个划分位置对应的应聘者没有被雇用，也只是把一段长度拆开，不影响总费用。

第 $d$ 天夜间的员工来自白天的第 $d$、$d+1$ 天。扫描到某个熟练度时，设这两天各自的前缀奇偶状态为 $u,v$，那么该夜的前缀奇偶性就是 $u\oplus v$。因此，在状态不变、长度为 $w$ 的一段熟练度区间上，夜间费用恰好是 $w|u-v|$。

对每个夜间，用双指针合并两天按熟练度排序的应聘者列表。遇到下一个应聘者前，两个状态保持不变，为它们加入权重等于熟练度差的费用；随后将所属那一天的状态切换到该应聘者之后的前缀状态。每一天扫描开始前、结束后的状态都是固定的 $0$。每名应聘者只出现在两个夜间的合并中，所以全部夜间合计只会产生 $O(N)$ 项费用，无需为每一天枚举所有熟练度。

**将这些费用转化为最小割。**

目前，总费用已经写成

$$
E=\sum_u h_up_u+\sum_{(u,v)}w_{u,v}|p_u-p_v|,
\qquad w_{u,v}\ge 0.
$$

建立源点 $S$ 和汇点 $Z$，约定源点一侧的变量取 $0$，汇点一侧的变量取 $1$。所有固定为 $0$ 的首尾状态直接使用源点表示。

- 对于 $w|p_u-p_v|$，在 $u,v$ 之间连两条方向相反、容量均为 $w$ 的边。两点在同一侧时没有割边；在不同侧时恰好有一条从源点侧指向汇点侧的边被割，费用为 $w$。
- 对于 $h_up_u$，若 $h_u\ge 0$，连边 $S\to u$，容量为 $h_u$，恰好在 $p_u=1$ 时付费。
- 若 $h_u<0$，将它改写为 $h_u+(-h_u)(1-p_u)$。把 $h_u$ 加入常数 $\mathrm{base}$，再连边 $u\to Z$，容量为 $-h_u$。这条边恰好在 $p_u=0$ 时被割。

由上述逐项对应可知，每种状态赋值的原费用都等于 $\mathrm{base}$ 加上对应割的容量。因此，最小割给出了所有合法雇用方案中的最小费用；所求最大净收益就是 $-(\mathrm{base}+\mathrm{mincut})$。

最大流结束后，在残量网络中从源点可达的变量取 $0$，其他变量取 $1$。再扫描每一天的应聘者，当相邻两个前缀状态不同时，输出对应应聘者的编号。由于每天的首尾状态均为 $0$，恢复出的员工人数必然为偶数。

**复杂度分析。**

每天排序合计需要 $O(N\log N)$ 时间。变量个数、基本工资边数和线性费用边数均为 $O(N)$；所有相邻天的合并总长度为 $O(N+T)=O(N)$，所以整个网络有 $O(N)$ 个点和边。

Dinic 的一般时间复杂度为 $O(V^2E)$，代入后得到总时间复杂度 **$O(N^3)$**，空间复杂度 **$O(N)$**。本题 $N\le 500$，网络规模很小。代码使用 `long long` 保存容量和答案。

**参考代码（GNU C++17）。**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

struct Dinic {
    struct Edge {
        int to, rev;
        ll cap;
    };
    int s, t;
    vector<vector<Edge>> g;
    vector<int> dep, cur;

    Dinic(int n, int s, int t) : s(s), t(t), g(n), dep(n), cur(n) {}

    void add(int u, int v, ll cap, ll back = 0) {
        if (u == v || (cap == 0 && back == 0)) return;
        int a = (int)g[u].size(), b = (int)g[v].size();
        g[u].push_back({v, b, cap});
        g[v].push_back({u, a, back});
    }

    // 两个状态不同时支付 w；源点表示固定状态 0。
    void penalty(int u, int v, ll w) {
        add(u, v, w, w);
    }

    bool bfs() {
        fill(dep.begin(), dep.end(), -1);
        queue<int> q;
        q.push(s);
        dep[s] = 0;
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (const auto &e : g[u]) {
                if (e.cap > 0 && dep[e.to] == -1) {
                    dep[e.to] = dep[u] + 1;
                    q.push(e.to);
                }
            }
        }
        return dep[t] != -1;
    }

    ll dfs(int u, ll lim) {
        if (u == t) return lim;
        for (int &i = cur[u]; i < (int)g[u].size(); ++i) {
            Edge &e = g[u][i];
            if (e.cap == 0 || dep[e.to] != dep[u] + 1) continue;
            ll f = dfs(e.to, min(lim, e.cap));
            if (f) {
                e.cap -= f;
                g[e.to][e.rev].cap += f;
                return f;
            }
        }
        return 0;
    }

    ll flow() {
        ll ans = 0;
        while (bfs()) {
            fill(cur.begin(), cur.end(), 0);
            while (ll f = dfs(s, (1LL << 60))) ans += f;
        }
        // 最后一次 BFS 的 dep 同时给出残量网络中源点可达的点。
        return ans;
    }
};

struct Person {
    int a, b, c, d;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, T;
    cin >> n >> T;
    vector<Person> p(n + 1);
    vector<vector<int>> day(T + 2);
    for (int i = 1; i <= n; ++i) {
        cin >> p[i].a >> p[i].b >> p[i].c >> p[i].d;
        day[p[i].d].push_back(i);
    }
    for (int d = 1; d <= T; ++d) {
        sort(day[d].begin(), day[d].end(), [&](int x, int y) {
            return p[x].a < p[y].a;
        });
    }

    // id[i] 表示扫描过应聘者 i 后的奇偶状态节点。
    // 每天最后一个状态必须为 0，直接使用源点编号 0。
    vector<int> id(n + 1, 0);
    int tot = 0;
    for (int d = 1; d <= T; ++d) {
        for (int j = 0; j + 1 < (int)day[d].size(); ++j) {
            id[day[d][j]] = ++tot;
        }
    }

    int s = 0, t = tot + 1;
    Dinic din(t + 1, s, t);
    vector<ll> h(t + 1, 0);

    for (int d = 1; d <= T; ++d) {
        int pre = 0;
        for (int i : day[d]) {
            int now = id[i];
            din.penalty(pre, now, p[i].c);
            // 生产利润的相反数为 B_i * (当前状态 - 前一状态)。
            h[now] += p[i].b;
            h[pre] -= p[i].b;
            pre = now;
        }
    }

    // 第 d 天夜间由白天属于 d 和 d+1 的员工共同工作。
    // 双指针合并两天的熟练度，计算相邻事件之间的奇偶费用。
    for (int d = 0; d <= T; ++d) {
        const auto &a = day[d];
        const auto &b = day[d + 1];
        int i = 0, j = 0, u = 0, v = 0, last = 0;
        while (i < (int)a.size() || j < (int)b.size()) {
            bool first = j == (int)b.size() ||
                (i < (int)a.size() && p[a[i]].a < p[b[j]].a);
            int x = first ? a[i] : b[j];
            din.penalty(u, v, p[x].a - last);
            last = p[x].a;
            if (first) {
                u = id[x];
                ++i;
            } else {
                v = id[x];
                ++j;
            }
        }
    }

    ll base = 0;
    for (int u = 1; u <= tot; ++u) {
        if (h[u] >= 0) {
            din.add(s, u, h[u]);
        } else {
            base += h[u];
            din.add(u, t, -h[u]);
        }
    }

    ll cut = din.flow();
    vector<int> state(t + 1, 0), ans;
    for (int u = 1; u <= tot; ++u) {
        state[u] = (din.dep[u] == -1);
    }
    for (int d = 1; d <= T; ++d) {
        int pre = 0;
        for (int i : day[d]) {
            int now = state[id[i]];
            if (pre != now) ans.push_back(i);
            pre = now;
        }
    }

    cout << -(base + cut) << '\n';
    cout << ans.size() << '\n';
    for (int i : ans) cout << i << ' ';
    cout << '\n';
    return 0;
}

```
