首先，我们关注到题目说了：

> 特别地，保证 $1$ 到任何一个点 $i$ 的最短路都是唯一的。

所以考虑建立**最短路树**，以 $1$ 为根节点。（补充，若最短路不唯一则建立的是最短路图）

如果把点 $i$ 到它父亲的边断了怎么办？为了到达 $i$，我们需要一条边连接 $i$ 的子树内任意一节点，和子树外任意一节点。

这样思考，似乎很难处理。我们不妨转换角度：

对于任意一条非树边 $(u,v)$，它能给哪些点做贡献呢？

显然，要求 $u,v$ 在不同子树内。于是，这个子树的根必须在 $u,v$ 的路径上（不含 LCA）。

那，对路径上的这些点的贡献是多少呢？

我们思考，假设当前节点为 $k$，本来它应该是 $1 \to k$ 的最短路，现在变成了 $1 \to u \to v \to k$ 了。

树上问题，我们常用的手段是**把路径转化为到 $1$ 的路径**。

于是，$1 \to u \to v \to k=u \to v+u \to 1+v \to 1-k \to 1$。其中，$u,v$ 是当前枚举的非树边边权。

这里推荐画图辅助理解。

我们发现，$k \to 1$ 是定值，而 $u \to v,u \to 1,v \to 1$ 均只和当前的非树边 $(u,v)$ 有关。因此，我们可以对于每条非树边算出刚才的式子的值。

于是，一个节点最终答案的大小与更新它的边的最小值有直接关系。

### Solution 1
接下来，答案就很显然了：我们树链剖分，然后线段树维护区间最小值即可。时间复杂度 $O(n \log^2 n)$。

### Solution 2
Solution 1 十分的粗鲁：直接用数据结构解决了，但是双 $\log$。能不能用更简单的方法呢？

我们发现，一个点被一条边权最小的边更新之后，就不会再被更新了。于是考虑**对边按照其对应值进行从小到大排序**，每条边暴力找路径，更新答案，但是**每次更新完一个点，就把他删掉**。删掉？就是下次访问它，直接跳到它的最近没被删的祖先。这让我们想到**并查集路径压缩**。于是，这道题~~被优雅解决了~~。时间复杂度 $O(n)$ 左右。

### Code
```cpp
#include <bits/stdc++.h>
#define lowbit(x) (x & -x)
using namespace std;
typedef long long ll;
const int Inf = 2147483647, Mod = 1000000007, MOD = 998244353;
const int in3f = 1061109567, in7f = 2139062143, n3f = -1044266559, n7f = -2122219135;
//以上为模板
const int N = 100005, M = N << 2;
int n, m, gtot, head[N], fa[N], dis[N], tot, dep[N];
struct Edge {
    int u, v, c, nxt;
    bool operator<(const Edge ano) const { return dis[u] + dis[v] + c < dis[ano.u] + dis[ano.v] + ano.c; }
} g[M], es[M];
void Add(int u, int v, int c) {
    g[++gtot] = { u, v, c, head[u] };
    head[u] = gtot;
}
struct Node {
    int u, d;
    bool operator<(const Node ano) const { return d > ano.d; }
};
void Dijkstra() {
    memset(dis, 0x3f, sizeof dis);
    dis[1] = 0;
    priority_queue<Node> pq;
    pq.push({ 1, 0 });
    while (!pq.empty()) {
        int u = pq.top().u, d = pq.top().d;
        pq.pop();
        if (d > dis[u])
            continue;
        dep[u] = dep[fa[u]] + 1;
        for (int i = head[u]; i; i = g[i].nxt) {
            int v = g[i].v;
            if (dis[v] > dis[u] + g[i].c) {
                dis[v] = dis[u] + g[i].c;
                pq.push({ v, dis[v] });
                fa[v] = u;
            }
        }
    }
}
int pa[N];
void Dset_init() {
    for (int i = 0; i < N; i++) pa[i] = i;
}
int Get_pa(int x) { return x == pa[x] ? x : (pa[x] = Get_pa(pa[x])); }
int ans[N];
signed main() {
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
        int u, v, c;
        cin >> u >> v >> c;
        Add(u, v, c);
        Add(v, u, c);
    }//建图
    Dijkstra();//找出最短路树上每个点的父亲
    for (int i = 1; i <= gtot; i++) {
        if (g[i].u == fa[g[i].v] || g[i].v == fa[g[i].u] || g[i].u > g[i].v)
            continue;
        es[++tot] = g[i];
    }//找出非树边
    sort(es + 1, es + tot + 1);//按照其代数式值排序
    Dset_init();//并查集初始化
    memset(ans, -1, sizeof ans);//坑人的就是这个
    for (int i = 1; i <= tot; i++) {
        int u = Get_pa(es[i].u), v = Get_pa(es[i].v);//找到两个节点，开始向上跳
        while (u != v) {
            if (dep[u] < dep[v])
                swap(u, v);//跳深度更深的那个
            ans[u] = dis[es[i].u] + dis[es[i].v] + es[i].c - dis[u];//更新答案
            pa[u] = fa[u];
            u = Get_pa(u);//删点
        }
    }
    for (int i = 2; i <= n; i++) cout << ans[i] << "\n";//输出，Accepted!
    return 0;
}
```
