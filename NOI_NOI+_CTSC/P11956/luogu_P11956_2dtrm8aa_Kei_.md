完全不知道怎么用一个 BIT 解决这道题，太困难了。

于是我们考虑点分树。

首先我们希望最大生成树的每个树边尽可能大，对于每个点，我们都希望将其连向离它最远的点，而最远的点一定可以是树的直径的两个端点之一。

然后你发现直接连上去一定可以构成一棵树，由于每个点做出的都是最优决策，因此得到的一定是一棵最大生成树。

设 $D$ 表示直径长度，$x,y$ 为直径的两个端点，$dist(u,v)$ 表示 $u$ 到 $v$ 的路径上的边数，目前有效点数为 $m$，那么答案为：

$$\sum_{i=1}^m \max(dist(i,x) , dist(i,y)) - D$$

这里要减去 $D$ 是因为 $dist(x,y)$ 和 $dist(y,x)$ 算重了。

静态的就可以随便做了，那动态的咋办？

首先我们要求出加点后的直径，这个用直径合并的经典结论就行，见 P2056 。

然后我们注意到每个点到离它最远的端点必定经过直径的中心，于是可以把中心看做中转站，先求出所有点到中心的距离和，然后再拿点数乘上直径的一半算出剩下的距离和。

这里需要对直径长度按奇数和偶数分类讨论。

:::info[偶数]{open}
此时中心只有一个点，记该点为 $x$，那么答案为：

$$\sum_{i=1}^m dist(i,x)+\frac{D}{2}m-D$$
:::
:::info[奇数]{open}
此时中心有两个点，记该点为 $x,y$，如果在固定根下 $x$ 的深度比 $y$ 大，设子树 $x$ 内有效点数为 $s$，那么答案为：

$$\sum_{i=1}^m dist(i,y)+\lceil\frac{D}{2}\rceil m-D-s$$

因为这里钦定中转站为 $y$，子树 $x$ 内的所有点的距离会多算 $1$，因此要减去 $s$。
:::

动态增加有效点，子树查询有效点数可以跑出 dfs 序后用树状数组维护。求直径中心可以利用两个端点与其最近公共祖先的深度转化成树上 $k$ 级祖先然后树链剖分或者倍增解决。现在难搞的是要动态维护所有有效点到某个点 $u$ 的距离和，我们考虑点分树。

对于每个重心，维护当前连通块内所有有效点到重心的距离和与点数，以及重心所有孩子分支的距离和与点数，用于容斥。

在建树的时候额外预处理当前重心是上一轮分治重心的哪个分支，方便修改与查询，修改不需要容斥，直接加就行。

而查询其实也很简单，直接从当前重心往上跳，并记录其来自哪个分支，该分支不能算贡献，要减掉该分支的距离和，同时来自该分支的点不可能经过目前重心，减去目前重心到询问点的距离与分支内点数的乘积即可。

预处理所有点到重心的距离，修改与查询的复杂度都可以做到单次 $O(\log (n+q))$，其他部分的复杂度也都是单 $\log$，总复杂度为 $O((n+q)\log (n+q))$。

:::success[参考代码]{open}
```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
//#define int long long
#define in(a) a = read()
#define PII pair<int , int>
using namespace std;
typedef long long ll;
const int N = 4e5 + 5 , mod = 998244353 , inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f;
inline int read() {
    int x = 0 , ch = getchar() , f = 0;
    while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();
    while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
    return f ? -x : x;
}
struct Edge{
    int n , v;
} edge[N << 1];
int head[N] , eid;
void eadd(int u , int v) {
    edge[++ eid].n = head[u] , edge[head[u] = eid].v = v;
}
struct Arc {
    int u , v;
}e[N] , Q[N];
int n , q;
int top[N] , sz[N] , wc[N] , dep[N] , fa[N] , dfn[N] , ed[N] , dfm[N] , vt;
void dfs1(int u , int Fa) { 
    sz[u] = 1 , dep[u] = dep[Fa] + 1 , fa[u] = Fa;
    for(int i = head[u] ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(v == Fa) continue;
        dfs1(v , u);
        sz[u] += sz[v];
        if(sz[wc[u]] < sz[v]) wc[u] = v;
    }
}
void dfs2(int u , int Top) {
    top[u] = Top , dfn[u] = ++ vt , dfm[vt] = u;
    if(wc[u]) dfs2(wc[u] , Top);
    for(int i = head[u] ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(v == fa[u] || v == wc[u]) continue;
        dfs2(v , v);
    }
    ed[u] = vt;
}
int LCA(int u , int v) {
    while(top[u] != top[v]) {
        if(dep[top[u]] < dep[top[v]]) swap(u , v);
        u = fa[top[u]];
    }
    return dep[u] < dep[v] ? u : v;
}
int dist(int u , int v) {
    return dep[u] + dep[v] - 2 * dep[LCA(u , v)];
}
int find(int u , int k) { 
    while(dfn[u] - dfn[top[u]] + 1 <= k) {
        k -= dfn[u] - dfn[top[u]] + 1;
        u = fa[top[u]];
    }
    return dfm[dfn[u] - k];
}
struct node {
    int u , v , len;
}g[N];
node merge(node x , node y) { 
    node tmp;
    if(x.len < y.len) tmp = y;
    else tmp = x;
    if(dist(x.u , y.u) > tmp.len) tmp = {x.u , y.u , dist(x.u , y.u)};
    if(dist(x.u , y.v) > tmp.len) tmp = {x.u , y.v , dist(x.u , y.v)};
    if(dist(x.v , y.u) > tmp.len) tmp = {x.v , y.u , dist(x.v , y.u)};
    if(dist(x.v , y.v) > tmp.len) tmp = {x.v , y.v , dist(x.v , y.v)};
    return tmp;
}
int f[N];
int find(int u) {
    return f[u] == u ? u : f[u] = find(f[u]);
}
ll BIT[N] , vis[N]; 
void add(int i , ll v) { 
    for(; i <= n + q ; i += i & -i) BIT[i] += v;
}
ll sum(int i) {
    ll h = 0;
    for(; i ; i -= i & -i) h += BIT[i];
    return h;
}
struct data { 
    int dis[N] = {};
    void dfs(int u , int Fa) {
        for(int i = head[u] ; i ; i = edge[i].n) {
            int v = edge[i].v;
            if(v == Fa || vis[v]) continue;
            dis[v] = dis[u] + 1;
            dfs(v , u);
        }
    }
}t[20];
ll h[N];
vector<ll>dp[N] , dp2[N];
int cnt[N];
void dfs(int u , int Fa) {
    sz[u] = 1;
    for(int i = head[u] ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(vis[v] || v == Fa) continue;
        dfs(v , u);
        sz[u] += sz[v];
    }
}
void dfs3(int u , int Fa , int rt , int &gen , int &minx) {
    int now = sz[rt] - sz[u];
    for(int i = head[u] ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(vis[v] || v == Fa) continue;
        dfs3(v , u , rt , gen , minx);
        now = max(now , sz[v]);
    }
    if(now < minx) minx = now , gen = u;
}
int Fa[N] , id[N];
int build(int u , int d) { 
    int minx = inf;
    dfs(u , 0) , dfs3(u , 0 , u , u , minx);
    vis[u] = d;
    t[d].dfs(u , 0);
    for(int i = head[u] , x = 0 ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(vis[v]) continue;
        dp[u].emplace_back(0) , dp2[u].emplace_back(0);
        v = build(v , d + 1);
        Fa[v] = u , id[v] = x , x ++;
    }
    return u;
}
void update(int u) {
    int x , v = u;
    h[u] += t[vis[u]].dis[v];
    cnt[u] ++;
    x = id[u] , u = Fa[u];
    while(u) {
        h[u] += t[vis[u]].dis[v];
        cnt[u] ++;
        dp[u][x] += t[vis[u]].dis[v];
        dp2[u][x] ++;
        x = id[u] , u = Fa[u];
    }
}
ll query(int u) {
    int x , v = u;
    ll ans = h[u] + cnt[u] * t[vis[u]].dis[v];
    x = id[u] , u = Fa[u];
    while(u) {
        ans += h[u] + 1ll * cnt[u] * t[vis[u]].dis[v];
        ans -= dp[u][x] + dp2[u][x] * t[vis[u]].dis[v];
        x = id[u] , u = Fa[u];
    }
    return ans;
}
ll solve(int i) {
    int u = find(1) , v;
    int l = g[u].len;
    v = g[u].v , u = g[u].u;
    int lca = LCA(u , v) , x , y;
    ll ans = -l;
    if(l & 1) {
        int k = l >> 1;
        if(dep[u] - dep[lca] > k) {
            x = find(u , k) , y = find(u , k + 1);
        } else if(dep[u] - dep[lca] == k) {
            x = find(u , k) , y = find(v , k);
        } else {
            x = find(v , k) , y = find(v , k + 1);
        }
        if(dep[x] < dep[y]) swap(x , y);
        int now = sum(ed[x]) - sum(dfn[x] - 1);
        ans += query(y) - now + 1ll * (n + i) * (k + 1);
    } else {
        int k = l >> 1;
        if(dep[u] - dep[lca] >= k) {
            x = find(u , k);
        } else {
            x = find(v , k);
        }
        ans += query(x) + 1ll * (n + i) * k;
    }
    return ans;
}
signed main() {
    //cin_fast;
    in(n) , in(q);
    for(int i = 1 ; i < n ; i ++) {
        int u , v;
        in(u) , in(v);
        eadd(u , v) , eadd(v , u);
        e[i] = {u , v};
    }
    for(int i = 1 ; i <= q ; i ++) {
        int u;
        in(u);
        eadd(u , n + i) , eadd(n + i , u);
        Q[i] = {u , n + i};
    }
    dfs1(1 , 0) , dfs2(1 , 1) , build(1 , 1);
    for(int i = 1 ; i <= n + q ; i ++) {
        f[i] = i , g[i] = {i , i , 0};
    }
    for(int i = 1 ; i < n ; i ++) {
        int u = find(e[i].u) , v = find(e[i].v);
        g[v] = merge(g[u] , g[v]);
        f[u] = v;
    }
    for(int i = 1 ; i <= n ; i ++) {
        update(i) , add(dfn[i] , 1);
    }
    cout << solve(0) << '\n';
    for(int i = 1 ; i <= q ; i ++) {
        int u = find(Q[i].u) , v = find(Q[i].v);
        g[u] = merge(g[u] , g[v]);
        f[v] = u , v = Q[i].v;
        update(v) , add(dfn[v] , 1);
        cout << solve(i) << '\n';
    }
    return 0;
}
```

:::
