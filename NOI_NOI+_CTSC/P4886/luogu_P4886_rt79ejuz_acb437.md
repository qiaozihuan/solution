# 题解: [P4886 快递员](https://www.luogu.com.cn/problem/P4886)
## 思路简述
下称题目所求的 $c\rightarrow u\rightarrow c\rightarrow v\rightarrow c$ 长度的二分之一，即 $u\rightarrow c\rightarrow v$ 的长度为 $u,v$ 两点间的快递距离，一个点 $x$ 的答案则指以 $x$ 为快递中心 $c$ 时，所有 $m$ 对 $u,v$ 中快递距离的最大值，$x$ 的最长点对指以 $x$ 为快递中心 $c$ 时，快递距离与 $x$ 的答案相等的点对 $u,v$。

首先显然无法二分答案，然后对于一个点，其答案也无法快速计算，所以必须枚举一些点，暴力求出它们的快答案，从中找出最优答案。

先随便钦定一个点 $x$ 为快递中心，方便起见以 $x$ 为根，然后暴力计算其答案，接着观察性质。对于一个点对 $u,v$，它们的快递距离就是 $dep_u+dep_v$，其中比 $u$ 和 $v$ 之间的距离多出的部分是 $2dep_{lca_{u,v}}$。由于要寻找最优快递中心，应该寻找一个点 $y$ 使得它的答案比 $x$ 的答案小，所以考虑影响 $x$ 答案的因素，最显然的就是 $x$ 的最长点对。首先可以确定的是，若 $x\neq y$，那么在快递中心为 $y$ 的情况下，这些点对的快递距离一定会变小。于是只能缩小这些点对的 $dep_{lca_{u,v}}$。

到这里就比较清晰了，缩小 $dep_{lca_{u,v}}$ 就意味着 $y$ 在以 $x$ 为根的 $lca_{u,v}$ 所在子树中。如果存在 $lca_{u,v}$ 就是 $x$，那么 $x=y$，答案即为 $x$ 的答案。如果存在两个不同的 $lca_{u,v}$，使得它们在 $x$ 的不同子树中，那往其中任何一个子树转移都会使得答案变大，也有 $x=y$。所以当且仅当所有 $x$ 的最长点对的 $lca_{u,v}$ 都在 $x$ 的同一颗子树中时，才有可能使答案变小。

当然，我们并不需要求出 $lca_{u,v}$。事实上 $lca_{u,v}$ 的位置关系与 $u,v$ 的位置关系是相似的。如果 $lca_{u,v}=x$，代表 $u$ 和 $v$ 位于 $x$ 的不同子树中。如果 $lca_{u,v}$ 位于 $x$ 的某个子树，说明 $u$ 和 $v$ 在 $x$ 的这一子树中。

将 $y$ 往 $x$ 的儿子转移显然是不可行的，因为对于每个点求出所有点对的快递距离都需要 $O(m)$ 的时间，如果往儿子转移的话，复杂度就是 $O(mh)$，其中 $h$ 为树高，在树为链的情况下最劣，达到 $O(nm)$。由于每次是选择一颗子树，所以可以参考点分治的思路，以子树中的重心为转移的点。这样就达到了 $O(m\log_2 n)$ 的复杂度。

需要注意的是，转移过去的点不一定更优，只是有可能更优，因为在 $x$ 时不是最长点对的点对在 $y$ 时可能会变为最长点对。所以对于转移过的每个点都记录答案，从中取 $\min$。

## 代码
```cpp
#include <cstdio>
#include <iostream>
using namespace std;
typedef pair <int, int> PII;
const int N = 1e5 + 5;
int n, m, ans;PII p[N];

int idx, h[N];
struct edge{int w, to, nxt;}e[N << 1];
void addEdge(int u, int v, int w)
{
    e[++idx] = (edge){w, v, h[u]};
    h[u] = idx;
}

bool vis[N];
int sz[N], msz[N], sub[N], dis[N];
void findRt(int u, int f, int &rt, int tot)
{
    sz[u] = 1, msz[u] = 0;
    for(int i = h[u];i;i = e[i].nxt)
    {
        int v = e[i].to;
        if(v == f || vis[v])continue;
        findRt(v, u, rt, tot), sz[u] += sz[v], msz[u] = max(msz[u], sz[v]);
    }
    msz[u] = max(msz[u], tot - sz[u]);
    if(msz[u] <= msz[rt])rt = u;
}
void cal(int u, int f, int t)
{
    sub[u] = t;
    for(int i = h[u];i;i = e[i].nxt)
    {
        int v = e[i].to;
        if(v == f)continue;
        dis[v] = dis[u] + e[i].w, cal(v, u, t);
    }
}
void solve(int u)
{
    if(vis[u])printf("%d\n", ans), exit(0);vis[u] = true;
    int rt = 0, res = 0, son = 0;dis[u] = 0;
    for(int i = h[u];i;i = e[i].nxt)
    {
        int v = e[i].to;
        dis[v] = e[i].w, cal(v, u, v);
    }
    for(int i = 1;i <= m;i++)
    {
        int d = dis[p[i].first] + dis[p[i].second];
        int v1 = sub[p[i].first], v2 = sub[p[i].second];
        if(res < d)res = d, son = (v1 == v2) ? v1 : -1;
        else if(res == d && (v1 != v2 || v1 != son))son = -1;
    }
    ans = min(ans, res);
    if(son == -1)printf("%d\n", ans), exit(0);
    findRt(son, u, rt, sz[son]), findRt(rt, 0, rt, sz[son]), solve(rt);
}

int main()
{
    scanf("%d%d", &n, &m), ans = 1e9;
    for(int i = 1, u, v, w;i < n;i++)scanf("%d%d%d", &u, &v, &w), addEdge(u, v, w), addEdge(v, u, w);
    for(int i = 1;i <= m;i++)scanf("%d%d", &p[i].first, &p[i].second);
    int rt = 0;msz[0] = n, findRt(1, 0, rt, n), findRt(rt, 0, rt, n);
    solve(rt);
    return 0;
}
```
