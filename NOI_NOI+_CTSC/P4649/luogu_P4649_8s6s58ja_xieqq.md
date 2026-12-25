简要题意：给定一个树和非树边，每个点的度数不超过 10，要求删除非树边的边权最小，使得图中不存在偶环。

**Sub1：30pts** 树上的结构是一条链。

首先，我们不难发现，删除的操作在树和图上特别不好处理，正难则反，我们将题目转化为加入任意的非树边，使得图中不存在偶环，加入的边权最大，设这个最大值为 $M$，则最后的答案为 $\sum_{i = 1}^{i \le m}W_i - M$。

那么就可以愉快的设计状态了，设 $dp_i$ 表示处理完前 $i$ 个节点，收集的边权的最大值，那么对于一个在链上靠后的节点 $v$，假设要一个节点 $u$ 和它连边，那么首先要满足它们之间存在这一条边，其次这两个点的距离是偶数才可以保证连接之后不会出现偶环，所以根据上述条件，可以写出如下转移：如果选择连边 $dp_v = \max(dp_i + W_{u, v})$ 其中满足 $i \le u$ 且 $\operatorname{dis}(u, v)$ $mod$ $2$ $= 0$ 转移即可，如果不选择连边直接将 dp 数组继承。

**Sub2: 100pts**

树上相对于链上，最麻烦的就是兄弟节点的干扰，有了处理链的经验后，我们可以等价的认为一个树就是一个点后面连着多条链，你要在满足题意的情况下选出的链的和最大。

但是这个情况非常的多，要考虑的非常复杂，没有什么好的方向入手，不妨先分析性质再考虑设计状态。

**性质 1** 若图中不存在偶环，一定不会有相交的奇环。

**证明：**假设两个奇环的长度分别为 $x$，$y$，相交的部分为 $z$，那么两个奇环合成的环的长度就是 $x + y - 2z$，根据小学数学我们知道这个式子肯定是一个偶数，那么会出现偶环，证毕。

这个性质给了我们一个启发，假设一个子树内有两个点连接向了别的子树，那么会形成两个环一定有交，所以会出现偶环，所以一个子树内部最多选择连接向外部一条边，那么这个就可以给我们启发。

注意到我们还有一个条件没有使用，每个点的度数最多为 10，那么往下连了多少条边对应多少子树，子树还只能向外部选择一条边，不就是状压吗。

于是设计状态 $dp_{u, S}$ 表示以 $u$ 为根的子树，集合 $S$ 已经被占用、暂时不把贡献算进来的儿子集合。

然后对于每一个非树边，考虑进行转移：

1.不选：设两个端点为 $u, v$，则我们要放在两个点的 $lca$ 处来考虑有 $dp_{lca, S} = \sum_{v \notin S} dp_{v, 0}$

2.选：此时要考虑的比较多，先要找出这一条边在第几个子树中，设为 $x, y$，首先这两个子树的贡献和边权肯定要加上，其次对于要选的两个子树的在 $lca$ 向下的编号为 $u, v$，还有贡献没有处理，因为在 $x$ 到 $lca$，还有很多子树没有考虑，这个东西我们设为 $f_i$ 表示任意一个节点 $i$ 往上走到 $lca$ 的过程中，每一层除了走向 $i$ 的儿子之外，其他子树的贡献，就有第二个转移：

$dp_{lca, S} = \max(dp_{lca, S \cup {u, v}} + dp_{x, 0} + dp_{y, 0} + w_{x, y} + f_x + f_y)$。

接下来只用考虑 $f_i$ 怎么处理了，因为是从 $lca$ 到 $u$ 的一条路径，假设在上述的路径上，即将从 $a$ 走到 $b$，假设这一条边的编号为 $id$，那么在以 $a$ 为根的子树中，肯定只有 $id$ 这一条边被处理那么就可以转移 $f_v = f_u + dp_{u, id}$ 注意是从上往下，那么这道题的转移就清晰了。

$\begin{cases}
dp_{lca, S} = \sum_{v \notin S} dp_{v, 0} \\
dp_{lca, S} = max(dp_{lca, S \cup {u, v}} + dp_{x, 0} + dp_{y, 0} + w_{x, y} + f_x + f_y) \\
f_v = f_u + dp_{u, id}
\end{cases}$

最后答案 $\sum_{i = 1}^{i \le m} W_i - dp_{1, 0}$。

细节：状态要按照每个数的 $\operatorname{popcount}(x)$ 转移。

::::success[CODE]
```cpp
#include<bits/stdc++.h>
#define in inline 
#define fir first 
#define sec second

using namespace std;
const int M = 1005;
const int MAXS = (1 << 10) + 5;
int n, m, sum;
int dp[M][MAXS], f[M], pos[M][12];
int fa[M][12], dep[M];
bool vis[M];
struct node {
    int to, w, id; 
};
struct edge {
    int a, b;
    int x, y; 
    int w;
};
vector<int> S;
vector<node> tr[M];
vector<edge> e[M];

in bool cmp(int a, int b) { return __builtin_popcount(a) > __builtin_popcount(b); }

in void dfs(int u, int f) {
    fa[u][0] = f;
    dep[u] = dep[f] + 1;
    vis[u] = 1;
    int cnt = 0;
    for(int i = 0; i < (int)tr[u].size(); i++) {
        auto &v = tr[u][i];
        if(v.to == f || vis[v.to] || v.w) continue;
        v.id = cnt;
        pos[u][cnt] = i;
        cnt++;
        for(auto &re : tr[v.to]) {
            if(re.to == u && re.w == 0) {
                re.id = v.id;
                break;
            }
        }
        dfs(v.to, u);
    }
} 

in void init() {
    for(int i = 1; i <= 11; i++) 
        for(int j = 1; j <= n; j++) 
            fa[j][i] = fa[fa[j][i - 1]][i - 1];
}

in pair<int, int> LCA(int u, int v) {
    if(dep[u] < dep[v]) swap(u, v);
    for(int i = 11; i >= 0; i--) {
        if(dep[fa[u][i]] > dep[v]) u = fa[u][i];
    }
    if(fa[u][0] == v) return {u, u};
    if(dep[u] != dep[v]) u = fa[u][0];
    for(int i = 11; i >= 0; i--) {
        if(fa[u][i] != fa[v][i]) {
            u = fa[u][i];
            v = fa[v][i];
        }
    }
    return {u, v};
}

in void cal(int u) {
    for(auto v : tr[u]) {
        if(v.to == fa[u][0] || v.w) continue;
        f[v.to] = f[u] + dp[u][1 << v.id];
        cal(v.to);
    }
}

in void dfs2(int u) {
    f[u] = 0;
    for(auto v : tr[u]) {
        if(v.to == fa[u][0] || v.w) continue;
        dfs2(v.to);
        f[v.to] = 0;
        cal(v.to);
    }
    for(int st = 0; st < (1 << 10); st++) {
        for(int i = 0; i < 10; i++) {
            if(((st >> i) & 1) == 0) {
                if(pos[u][i] == -1) continue;
                int v = tr[u][pos[u][i]].to;
                dp[u][st] += dp[v][0];
            } 
        }
    }
    for(int st : S) {
        for(auto j : e[u]) {
            if(j.x == -1 || j.y == -1) continue;
            if((st >> j.x & 1) || (st >> j.y & 1)) continue;
            if(j.x != j.y) {
                dp[u][st] = max(dp[u][st], dp[u][st | (1 << j.x) | (1 << j.y)]
                    + dp[j.a][0] + dp[j.b][0] + f[j.a] + f[j.b] + j.w);
            } else {
                int d = (dep[j.a] > dep[j.b]) ? j.a : j.b;
                dp[u][st] = max(dp[u][st], dp[u][st | (1 << j.x) | (1 << j.y)]
                    + dp[d][0] + f[j.a] + f[j.b] + j.w);
            }
        }
    }
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    memset(pos, -1, sizeof pos);
    cin >> n >> m;
    for(int i = 1; i <= m; i++) {
        int u, v, w; cin >> u >> v >> w;
        tr[u].push_back({v, w, -1});
        tr[v].push_back({u, w, -1});
        sum += w;
    }
    for(int i = 0; i < (1 << 10); i++) S.push_back(i);
    sort(S.begin(), S.end(), cmp);
    dfs(1, 0);
    init();
    set<pair<int, int>> s;
    for(int u = 1; u <= n; u++) {
        for(auto v : tr[u]) {
            if(v.w == 0) continue;
            int a = min(u, v.to), b = max(u, v.to);
            if(s.count({a, b})) continue;
            s.insert({a, b});
            auto it = LCA(u, v.to);
            int lca = fa[it.fir][0];
            int dis = dep[u] + dep[v.to] - 2 * dep[lca];
            if(dis % 2 == 1) continue;
            int x = -1, y = -1;
            if(it.fir == it.sec) {
                int child = it.fir;
                for(auto le : tr[lca]) {
                    if(le.to == child && le.w == 0) { x = y = le.id; break; }
                }
            } else {
                for(auto le : tr[lca]) {
                    if(le.to == it.fir && le.w == 0) { x = le.id; break; } 
                } 
                for(auto le : tr[lca]) {
                    if(le.to == it.sec && le.w == 0) { y = le.id; break; }
                }
            }
            e[lca].push_back({u, v.to, x, y, v.w});
        }
    }
    dfs2(1);
    cout << sum - dp[1][0] << '\n';
    return 0;
}
```
