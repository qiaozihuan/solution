upd.2026.11.20 翻题目反馈发现被 hack 了（拜谢 MoCaRabbit），速修。

题意略，竞选最猎解。

首先我们考虑一个引理：设 $D_i$ 为原图中点 $1$ 至 $i$ 的最短距离，则存在一种加边方案使得最终最短距离恰为 $d_i$（$1 \le i \le n$）的充要条件是：

1. $d_1 = 0$；且对于 $i > 1$，$d_i > 0$。

2. $0 \le d_i \le D_i$；

3. 对原图中的每条边 $(u, v)$，有 $|d_u - d_v| \le 1$。

:::info[证明]

###### 必要性（若存在加边方案，则条件成立）

- 加边不会增加距离，所以 $d_i \le D_i$；

- $d_1 = 0$ 显然，且其他点到 $1$ 的距离至少为 $1$。

- 对于原图中的边 $(u, v)$，它依旧存在于新图中，因此新图中从 $u$ 到 $v$ 的最短路径长度为 $1$，故 $d_v \le d_u + 1$ 且 $d_u \le d_v + 1$，即 $|d_u - d_v| \le 1$。

###### 充分性（若条件满足，则能构造加边方案）

- 我们构造一个新图 $G'$，包含原图所有边并额外添加一些边。那么对于每个点 $i$（$d_i > 0$），在 $d$ 值等于 $d_i - 1$ 的点中任选一点 $p$，并添加边 $(p, i)$。接下来我们证明为什么这样的点 $p$ 一定存在：

  > 取原图中一条从 $1$ 到 $i$ 的路径 $v_0 = 1, v_1, \dots, v_k = i$。根据条件 3，每一步 $|d_{v_j} - d_{v_{j - 1}}| \le 1$，且 $d_{v_0} = 0$，$d_{v_k} = d_i$。因此沿着路径，$d$ 值必然从 $0$ 逐步变化到 $d_i$，每一步最多增加 1，所以必然存在某个 $j$ 使得 $d_{v_j} = d_i - 1$。

- 接着反过来考虑从 $1$ 到任意点 $i$ 的路径：我们从 $i$ 出发，通过添加的边 $(p, i)$ 跳到 $p$，而 $d_p = d_i - 1$，再跳向 $d$ 值更小的点，最终到达 $1$。这条路径长度恰为 $d_i$（因为每个 $i$ 都有对应的 $p$，故每跳一步 $d$ 值减少 1）。因此新图中 $1$ 到 $i$ 的距离不超过 $d_i$。

- 另一方面，任意一条边都满足 $|d_u - d_v| \le 1$（原边由条件保证，新加边可选择 $d_p = d_i - 1$ 的边使得差值恰为 1），因此沿任意路径 $d$ 值从 0 变化到 $d_i$ 至少需要 $d_i$ 步，所以距离不小于 $d_i$。

综上，距离恰为 $d_i$。

:::

故原问题等价于在约束条件下最小化 $\sum (A_i - d_i) ^ 2$。

不过这样还是有点难搞，此题的数据范围提示我们正解疑似乱搞，于是我们自然想到网络流这一块，那么考虑将 $d_i$ 拆解为 0/1 变量来做。

对于每个点 $i$（$i \ge 2$），令 $L_i = D_i$（上限）。考虑定义变量：

$$

y_{i, k} = 

\begin{cases}

1 & d_i \ge k \\

0 & \text{otherwise}

\end{cases}

k = 1, 2, \dots, L_i.

$$

可得：

$$d_i = \sum \limits _ {k = 1} ^ {L_i} y_{i, k}, \text{且} y_{i, 1} \ge y_{i, 2} \ge \dots \ge y_{i, L_i}.$$

我们将原图边约束 $|d_u - d_v| \le 1$ 转化为：

$$d_u \le d_v + 1 \land d_v \le d_u + 1.$$

然后以 $d_u \le d_v + 1$ 为例证明以下两命题等价：

$$d_u \le d_v + 1 \tag{A}$$

$$\forall k \ge 2, \; y_{u, k} \le y_{v, k - 1} \tag{B}$$

:::info[证明]

###### 证 $(\text{A}) \implies (\text{B})$

若 $d_u \le d_v + 1$，则对于任意 $k \ge 2$，若 $y_{u, k} = 1$，即 $d_u \ge k$，那么：

$$d_v + 1 \ge d_u \ge k \implies d_v \ge k - 1.$$

所以 $y_{v, k - 1} = 1$，因此 $y_{u, k} \le y_{v, k - 1}$ 成立（$y_{u, k} = 0$ 时显然成立不提）。

###### 证 $(\text{B}) \implies (\text{A})$

运用反证法：假设 $(\text{B})$ 成立但 $(\text{A})$ 不成立，即 $d_u > d_v + 1$。

令 $k = d_v + 2$，则有：

- $k \ge 2$（因为 $d_v \ge 0$）；

- $d_u \ge d_v + 2 = k$，所以 $y_{u, k} = 1$；

- 但由 $(\text{B})$ 得 $y_{v, k - 1} \ge y_{u, k}$，即 $y_{v, k - 1} = 1$，故 $d_v \ge k - 1 = d_v + 1$。这显然矛盾，因而此时 $(\text{A})$ 必然成立。

:::

同理我们得到另一约束等价于 $y_{v, k} \le y_{u, k - 1}$。

接下来定义 $f_i (x) = (A_i - x) ^ 2$，那么 $\min \sum f_i (d_i)$ 即是答案。我们先将所有 $d_i$ 设为 0，得到基准代价：

$$\text{base} = \sum \limits _ {i = 1} ^ n A_i ^ 2.$$

当 $d_i$ 从 $k - 1$ 增加到 $k$ 时（即 $y_{i, k}$ 由 0 变为 1），代价增加：

$$\Delta_{i, k} = f_i (k) - f_i (k - 1) = (A_i - k) ^ 2 - (A_i - (k - 1)) ^ 2 = 2k - 2A_i - 1.$$

于是总代价为：

$$\text{base} + \sum \limits _ {i = 2} ^ n \sum \limits _ {k = 1} ^ {L_i} \Delta_{i, k} \cdot y_{i, k}.$$

我们要最小化这个表达式。

然后我们就可以进行网络流的建模啦！

我们为每个变量 $y_{i, k}$ 创建一个节点，那么源汇点 $S$ 和 $T$ 就分别对应着其取值的 0 和 1，这就是一个割模型。一个 $S$-$T$ 割将节点划分为两个集合：$X$（含 $S$）和 $V \setminus X$（含 $T$），其代价即为所有从 $X$ 指向 $V \setminus X$ 的边的容量之和。

这样，一个割就唯一确定了一组变量赋值，而割的容量就是这组赋值对应的代价（加上常数）。

而我们要将原问题的目标函数 $\text{base} + \sum \Delta \cdot y$ 表达为某个常数 + 割的容量；因此对于每个变量 $y$，我们希望割的容量中与 $y$ 相关的部分恰等于 $\Delta \cdot y$。

- $\Delta > 0$：我们需要当 $y = 1$ 时贡献 $\Delta$，$y = 0$ 时贡献 0，于是从 $S$ 向此节点连边，容量为 $\Delta$。

- $\Delta < 0$：此时 $\Delta \cdot y < 0$，意味着 $y = 1$ 会减少总代价，而割的容量不能为负，所以我们不能直接使用边来实现负贡献。

  处理方法是先将所有负增量的绝对值之和记为常数 $\text{sp}$，然后对于每个负增量，我们让其对应的边贡献 $- \Delta \cdot (1 - y)$ 而非 $\Delta \cdot y$，因为这等于 $- \Delta + \Delta \cdot y$，也就是说最终我们将割的容量减去 $\text{sp}$ 即可得到真正的 $\sum \Delta \cdot y$。

  因为 $y$ 取反了，我们只需将此节点向 $T$ 连一条容量为 $- \Delta$ 的边即可。

将割容量记为 $\text{cut}$，那么 $\text{cut} -  \text{sp}$ 即是我们要求的 $\sum \Delta \cdot y$，故而我们可以通过跑最小割得到本题的答案。

不过我们刚刚得出的顺序约束 $y_{i, j} \ge y_{i, j + 1}$ 指出，不能出现 $y_{i, k} = 0$ 且 $y_{i, k + 1} = 1$ 的情况，也即不能割出 $(i, k + 1)$ 在 $T$ 侧而 $(i, k)$ 在 $S$ 侧的情况，因此我们添加一条 $(i, k + 1) \overset{\inf} \rightarrow (i, k)$ 边来禁止这种割。

而我们又已证明了 $y_{u, k} \le y_{v, k - 1}$（$2 \le k \le L_u$）和 $y_{v, k} \le y_{u, k - 1}$（$2 \le k \le L_v$）这两个蕴含关系，因此同样建边：$(u, k) \overset{\inf} \rightarrow (v, k - 1)$ 和 $(v, k) \overset{\inf} \rightarrow (u, k - 1)$。

嗯然后我们有对于 $i > 1$，$d_i \ge 1$，这等价于 $y_{i, 1} = 1$，所以节点 $(i, 1)$ 必然在 $S$ 侧，即建边 $S \overset{\inf} \rightarrow (i, 1)$。

最后直接建图跑 dinic 即可（复杂度神奇，故不分析）。

:::success[code]

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2010, M = 1000010, INF = 1e18;
int n, m, S, T, cnt = 1, h[N], cur[N], d[N], A[N];
struct edge{int to, w, nxt;}e[M];
void add(int u, int v, int w){
    e[++cnt] = {v, w, h[u]}, h[u] = cnt,
    e[++cnt] = {u, 0, h[v]}, h[v] = cnt;
}bool bfs(){
    memset(d, 0, sizeof(d));
    queue<int> q;
    q.push(S), d[S] = 1, cur[S] = h[S];
    while (!q.empty()){
        int u = q.front();q.pop();
        for (int i = h[u], v; i; i = e[i].nxt)
            if (!d[v = e[i].to] && e[i].w > 0){
                d[v] = d[u] + 1, cur[v] = h[v], q.push(v);
                if (v == T)return 1;
            }
    }return 0;
}int dfs(int u, int f){
    if (u == T)return f;
    int sum = 0;
    for (int i = cur[u], v; i && f > 0; i = e[i].nxt){
        cur[u] = i, v = e[i].to;
        if (d[v] == d[u] + 1 && e[i].w > 0){
            int nf = dfs(v, min(f, e[i].w));
            if (nf)sum += nf, f -= nf,
                e[i].w -= nf, e[i ^ 1].w += nf;
        }
    }if (!sum)d[u] = 0;return sum;
}int dinic(){
    int ans = 0;
    while (bfs())ans += dfs(S, INF);
    return ans;
}signed main(){
    ios::sync_with_stdio(0), cin.tie(0);
    while (cin >> n >> m){
        vector<int> g[50];
        for (int i = 1, u, v; i <= m; i ++)
        	cin >> u >> v,
        	g[u].push_back(v), g[v].push_back(u);
        for (int i = 1; i <= n; i ++)cin >> A[i];
        vector<int> D(n + 1, -1);
        queue<int> q;D[1] = 0, q.push(1);
        while (!q.empty()){
            int u = q.front();q.pop();
            for (int v : g[u]) 
                if (D[v] == -1)D[v] = D[u] + 1, q.push(v);
        }int ncnt = 0;
        vector<vector<int> > id(n + 1, vector<int>(50, 0));
        for (int i = 2; i <= n; i ++)
            for (int k = 1; k <= D[i]; k ++)
                id[i][k] = ++ ncnt;
        S = 0, T = ncnt + 1, cnt = 1, memset(h, 0, sizeof(h));
        auto sq = [&](int x){return x * x;};int base = 0, sp = 0;
        for (int i = 1; i <= n; i ++)base += sq(A[i]);
        for (int i = 2; i <= n; i ++)
            for (int k = 1; k <= D[i]; k ++){
                int delta = sq(A[i] - k) - sq(A[i] - (k - 1));
                if (delta > 0)add(id[i][k], T, delta);
                else if (delta < 0)add(S, id[i][k], -delta), sp -= delta;
                if (k < D[i])add(id[i][k + 1], id[i][k], INF);
                if (k == 1)add(S, id[i][1], INF);
            }
        for (int u = 1; u <= n; u ++){
            for (int v : g[u]){
                if (u > v)continue;
                for (int k = 2; k <= D[u]; k ++)
                    if (k - 1 <= D[v])add(id[u][k], id[v][k - 1], INF);
                for (int k = 2; k <= D[v]; k ++)
                    if (k - 1 <= D[u])add(id[v][k], id[u][k - 1], INF);
            }
        }cout << base - sp + dinic() << '\n';
    }return 0;
}
```

:::
