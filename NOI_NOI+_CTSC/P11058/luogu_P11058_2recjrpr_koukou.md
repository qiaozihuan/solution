这篇题解默认你掌握了二分图和网络流基础（对于本题，网络流不是唯一做法，但是这篇题解用到了），不会的可以先去学一下。

套路的，将这个合并的过程转化成一颗二叉树。每个香蕉是一个叶子节点，设它的深度为 $d_i$，则它会参与 $d_i$ 次合并，最终大小为

$$
\frac{a_i}{k_i^{d_i}}
$$

所以目标是构造一棵二叉树，最大化

$$
\sum_{i=1}^n\frac{a_i}{k_i^{d_i}}
$$

考虑合并的过程，最优的情况都是每次只合并一个香蕉到当前堆上面去，我们可以证明任意树都能调整成这个形状。

假设某个结点的两个儿子都是非叶子，局部结构为（则这两个节点为图中的 $2$ 和 $3$）

:::info[点击展开]
![](https://cdn.luogu.com.cn/upload/image_hosting/msmpd576.png)
:::

对于一棵子树 $X$，记：

$G_X$：从深度 $2$ 提升到深度 $1$ 所增加的贡献。\
$L_X$：从深度 $2$ 下沉到深度 $3$ 所损失的贡献。

对其中任意一根香蕉，有

$$
\frac{a}{k}-\frac{a}{k^2}
$$

是提升一层的收益，而

$$
\frac{a}{k^2}-\frac{a}{k^3}
$$

是下沉一层的损失。

由于 $k\ge 2$，逐项都有

$$
L_X\le \frac{G_X}{2}
$$

不妨重新排列四棵子树，使得

$$
G_A\ge G_B\ge G_C\ge G_D
$$

此时答案变化为

$$
G_A-L_C-L_D\ge G_A-\frac{G_C+G_D}{2}\ge 0
$$

所以这种调整不会让答案变差。

不断调整，最终一定可以得到一条链。

于是可以跑一个二分图最大权匹配，左部点是深度，右部点是香蕉，要求匹配的权值最大。

但是这个东西显然会炸掉。

~~于是这个时候就要找评分标准的问题啦！~~

我们不需要处理所有深度，因为这里是有个指数的，而评分标准的精度没有那么高。

凑个整，取深度为 $50$，因为 $k_i\ge 2$，其贡献不超过

$$
\frac{a_i}{2^{50}}
$$

所有深层香蕉的贡献总和不超过

$$
\frac{n\cdot 10^5}{2^{50}}\le\frac{10^{10}}{2^{50}}<8.89\times10^{-6}<10^{-5}
$$

因此只需要处理深度 $\le 49$ 的部分了。

我们估计出了深度的上界，考虑也估计出候选香蕉数量个上界。

显然的，对于相同的 $k$，若两根香蕉满足 $a_x>a_y$，那么无论放在哪个相同深度，$x$ 都优于 $y$。

因此每种 $k$ 只保留 $a$ 最大的 $49$ 根。

一共只有

$$
9\times49=441
$$

个候选。

现在可以跑二分图最大权匹配了，因为我的匈牙利太菜了，所以选择把边权取反跑一边费用流。

代码细节一堆自己看吧。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ld;
const int K = 15;
const ld inf = 1e18;
const ld eps = 1e-18;
const int D = 50 + 5;
const int N = 1e5 + 5;
const int M = 5e2 + 5;
const int V = 1e3 + 5;
const int E = 5e4 + 5;
bool used[N], vis[V];
ld dis[V], mincost, pw[K][D];
int head[V], cur[V], nodecnt = 1;
int vec[K][N], sz[K], ans[N], anscnt, bacnt;
int n, m, tot, s, t, a[N], k[N], id[M], dep[M], match[M];
struct banana
{
    int dep, id;
}ba[M];
struct edge
{
    int to, nxt;
    ld val, cost;
}node[E];
void addedge(int u, int v, ld w, ld c)
{
    node[++nodecnt] = {v, head[u], w, c};
    head[u] = nodecnt;
    node[++nodecnt] = {u, head[v], 0, -c};
    head[v] = nodecnt;
    return;
}
bool spfa()
{
    fill(dis + 1, dis + t + 1, inf);
    memset(vis, 0, sizeof(vis));
    queue<int> q;
    q.push(s);
    dis[s] = 0, vis[s] = 1;
    while(!q.empty())
    {
        int u = q.front(); 
        q.pop();
        vis[u] = 0;
        for(int i = head[u]; i; i = node[i].nxt)
        {
            int v = node[i].to;
            if(node[i].val > eps && dis[v] > dis[u] + node[i].cost + eps)
            {
                dis[v] = dis[u] + node[i].cost;
                if(!vis[v]) vis[v] = 1, q.push(v);
            }
        }
    }
    return dis[t] != inf;
}
ld dfs(int u, ld flow)
{
    if(u == t) return flow;
    vis[u] = 1;
    ld used = 0;
    for(int i = cur[u]; i; i = node[i].nxt)
    {
        cur[u] = i;
        int v = node[i].to;
        if(!vis[v] && node[i].val > eps && abs(dis[v] - dis[u] - node[i].cost) < eps)
        {
            ld rlow = dfs(v, min(flow - used, node[i].val));
            if(rlow > eps)
            {
                used += rlow;
                node[i].val -= rlow;
                node[i ^ 1].val += rlow;
                mincost += rlow * node[i].cost;
                if(abs(used - flow) < eps) break;
            }
        }
    }
    vis[u] = 0;
    return used;
}
void Dinic()
{
    while(spfa())
    {
        memcpy(cur, head, sizeof(head));
        memset(vis, 0, sizeof(vis));
        dfs(s, inf);
    }
    return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cin >> n;
    for(int i = 1; i <= n; i++)
    {
        cin >> a[i] >> k[i];
        vec[k[i]][++sz[k[i]]] = i;
    }
    if(n <= 50)
    {
        for(int i = 1; i <= n - 2; i++) dep[++tot] = i;
        dep[++tot] = n - 1, dep[++tot] = n - 1;
    }
    else
    {
        tot = 49;
        for(int i = 1; i <= tot; i++) dep[i] = i;
    }
    for(int i = 2; i <= 10; i++)
    {
        sort(vec[i] + 1, vec[i] + sz[i] + 1, [](int x, int y)
        {
            if(a[x] != a[y]) return a[x] > a[y];
            return x < y;
        });
        int len = min(sz[i], tot);
        for(int j = 1; j <= len; j++) id[++m] = vec[i][j];
    }
    for(int i = 2; i <= 10; i++)
    {
        pw[i][0] = 1;
        for(int j = 1; j <= 50; j++) pw[i][j] = pw[i][j - 1] / i;
    }
    s = tot + m + 1, t = s + 1;
    for(int i = 1; i <= tot; i++) addedge(s, i, 1, 0);
    for(int i = 1; i <= tot; i++)
    {
        for(int j = 1; j <= m; j++)
        {
            int x = id[j];
            addedge(i, tot + j, 1, -a[x] * pw[k[x]][dep[i]]);
        }
    }
    for(int j = 1; j <= m; j++) addedge(tot + j, t, 1, 0);
    Dinic();
    for(int i = 1; i <= tot; i++)
    {
        for(int j = head[i]; j; j = node[j].nxt)
        {
            int v = node[j].to;
            if(v > tot && v <= tot + m && node[j].val < eps)
            {
                match[i] = v - tot;
                break;
            }
        }
    }
    for(int i = 1; i <= tot; i++)
    {
        int x = id[match[i]];
        used[x] = 1;
        ba[++bacnt] = {dep[i], x};
    }
    sort(ba + 1, ba + bacnt + 1, [](banana x, banana y)
    {
        if(x.dep != y.dep) return x.dep > y.dep;
        return x.id < y.id;
    });
    for(int i = 1; i <= n; i++)
    {
        if(!used[i]) ans[++anscnt] = i;
    }
    for(int i = 1; i <= bacnt; i++) ans[++anscnt] = ba[i].id;
    cout << ans[1] << " " << ans[2] << "\n";
    for(int i = 3, lst = n + 1; i <= anscnt; i++, lst++) cout << lst << " " << ans[i] << "\n";
    return 0;
}
```
:::
