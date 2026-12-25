输入 $u,v$ 还不要求强制在线……这不是扩展 Tarjan 算法吗？

:::info[扩展 Tarjan 算法简介]
我们发现普通 Tarjan 是用并查集维护每个点的祖先，然后等两个点都访问过了回答并查集祖先询问。

然后我们发现可以在其中夹带私货，使用带权并查集维护一些好玩的东西，比如 $u-v$ 路径长度，就可以拆成 $u-LCA(u,v)$ 的路径长度，加上 $v-LCA(u,v)$ 的路径长度。

那么我们维护每个点到并查集根的路径长度，用上路径压缩，就能轻松得到答案。
:::

首先转化为 min-plus 矩阵乘法还是非常容易的。

用横坐标 $0,1$ 表示进入的时候不在或在船上，纵坐标为出去的时候，则每条边的边矩阵为：

$$
\begin{bmatrix}
a & L+a\pm z\\
a & a\pm z
\end{bmatrix}
$$

其中加还是减由顺逆流方向决定。算的时候直接 min-plus 矩阵乘法即可。

本题中，我们使用带权并查集维护两个信息，分别为每个点向上到并查集根这条路径的矩阵，和并查集根向下到每个点的矩阵。

然后合并、查询的时候只需要做矩阵乘法就行。思路非常简单。

该算法时间复杂度 $O(2^3\cdot\alpha(n)\cdot (n+q))$，反阿克曼可忽略，空间复杂度 $O(n+q)$。目前经过 C++98 神秘卡常后以 863ms 轻松排名最优解（截止 2026/6/30，至少比第二名快 1.5s）。

看漂亮的代码会比较直观，以下是未卡常的代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

constexpr int MAXN = 200005;
constexpr ll INF = 1e12;

struct Mat {
    ll a[2][2];
    Mat() { // min-plus 单位矩阵
        a[0][0] = a[1][1] = 0;
        a[0][1] = a[1][0] = INF;
    }
};

Mat mul(const Mat &A, const Mat &B) { // 矩乘板子
    Mat C;
    for (int i = 0; i < 2; i++)
        for (int j = 0; j < 2; j++) 
            C.a[i][j] = min(A.a[i][0] + B.a[0][j], A.a[i][1] + B.a[1][j]);
    return C;
}

int N, L, Q;
struct Edge {
    int to, a, z;
    bool down; // 从当前点到 to 是否顺流
};
vector<Edge> adj[MAXN];

int qu[MAXN], qv[MAXN];
struct Query { int from, to, id; };
vector<Query> queries_at[MAXN];
vector<pair<int,int>> qry[MAXN];

int fa[MAXN];
Mat up[MAXN], down[MAXN];
bool vis[MAXN];
ll ans[MAXN];

Mat make_mat(int a, int z, bool down_stream) { // 边的转移矩阵
    const int boat = down_stream ? a - z : a + z;
    Mat m;
    m.a[0][0] = a;
    m.a[0][1] = L + boat;
    m.a[1][0] = a;
    m.a[1][1] = boat;
    return m;
}

int find(int x) { // 并查集
    if (fa[x] == x) return x;
    const int root = find(fa[x]);
    // 合并的时候做一次矩阵乘，维护到并查集根的答案
    up[x] = mul(up[x], up[fa[x]]); // 从这个点向上
    down[x] = mul(down[fa[x]], down[x]); // 从父亲向下
    fa[x] = root;
    return root;
}

void dfs(int u, int p) { // 扩展 Tarjan
    vis[u] = true;
    
    for (auto [v, id] : qry[u]) {
        if (vis[v]) {
            const int lca = find(v);
            if (qu[id] == u && qv[id] == v) // 暂存询问，因为我们还不能知道矩阵
                queries_at[lca].push_back({u, v, id});
            else
                queries_at[lca].push_back({v, u, id});
        }
    }

    for (auto &e : adj[u]) {
        const int v = e.to;
        if (v == p) continue;
        dfs(v, u);
        fa[v] = u;
        up[v] = make_mat(e.a, e.z, !e.down);
        down[v] = make_mat(e.a, e.z, e.down);
    }

    for (auto &q : queries_at[u]) {
        const int from = q.from, to = q.to, id = q.id;
        find(from); find(to); // 先合并一下
        Mat res = mul(up[from], down[to]); // 先向上再向下
        ans[id] = min(res.a[0][0], res.a[0][1]); // 最终可以在陆地上也可以在水上
    }
}

int main() {
    scanf("%d %d %d", &N, &L, &Q);
    for (int i = 1; i < N; i++) {
        int x, y, a, z, type;
        scanf("%d %d %d %d %d", &x, &y, &a, &z, &type);
        bool x_to_y = (type == 1);
        adj[x].push_back({y, a, z, x_to_y});
        adj[y].push_back({x, a, z, !x_to_y});
    }
    for (int i = 0; i < Q; i++) {
        scanf("%d %d", &qu[i], &qv[i]);
        qry[qu[i]].push_back({qv[i], i});
        qry[qv[i]].push_back({qu[i], i});
    }

    for (int i = 1; i <= N; i++) fa[i] = i;

    dfs(1, 0);

    for (int i = 0; i < Q; i++)
        printf("%lld\n", ans[i]);

    return 0;
}
```

:::info[GenAI 贡献]
代码经过了 DeepSeek-V4 的优化。核心思路均由本人提供。
:::
