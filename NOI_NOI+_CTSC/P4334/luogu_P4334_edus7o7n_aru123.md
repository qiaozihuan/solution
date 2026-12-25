我一直不理解为啥都把第一个问题转换为第二个问题，显然第一个问题更简单，于是写一篇题解。

先考虑第一个问题, DAG 中给任意两点再给一条边，问是否必须过这条边这两点才能互达。非常明显的，如果这条边**不是割边**，那对这两点显然**没有任何影响**。如果**是割边**，那么必须要求指定的**两点在这条边的两侧**，才会对这两点间的连通性有影响。那么第一个问题就是求割边了，跑一遍 **tarjan** ，把割边记录下来完事。不会 **tarjan** 的点[这里](https://www.luogu.com.cn/problem/P3388)，题解区教你求割边割点，包教包会。剩下的问题由于这题卡空间，扔到第二个问题里一并解决，不然我会建议你直接缩点做。

第二个问题求割点，不过为了更方便的求出这两个点之间的道路是否一定经过某个割点，要求建一棵**圆方树**，这样任意两点之间的道路变为一条链子。

有了圆方树，对于第一个问题，割边必代表**只连接** $g1$ **和** $g2$ **的方点** $f$，**那么只要 $AB$ 两点中一点是 $f$ 的子节点，另一节点不是那么 $AB$ 路径必经过   $f$**，反之则不然。

对于第二个问题，仍然是相同的想法，**不过这时候由于给出的 $C$ 点并非只连接两点，使得 $AB$ 同为 $C$ 的子节点时仍有可能必经过 $C$ 点**，不能用问题一的方法简单判断。好在唯一不同的地方只有 $A$ 和 $B$ 同为 $C$ 的子节点，这时经过 $C$ 的情况只有 **$LCA(A, B) = C$** 的情况。

理论上 tarjan 也能求 LCA ,不过为了顺带解决判断某点是否是子树中的一点同时省点空间，用树剖在线求 LCA 算了。 Over

代码
```cpp
#include <bits/stdc++.h>
#define ll long long

const int maxN = 1E5 + 5, maxM = 5E5 + 5;
struct edge{
    int to, next;
}edges[maxM << 1], nEdges[maxN << 2];

int stk[maxN], dfn[maxN << 1], low[maxN], noe = 0;
int head[maxN], nHead[maxN << 1], tot = 0, cnt = 0, scc;
int sz[maxN << 1], top[maxN << 1], depth[maxN << 1], son[maxN << 1], f[maxN << 1];
std::unordered_set<ll> cut;

inline void add(int u, int v, edge* es, int* hs)
{
    es[noe].to = v, es[noe].next = hs[u], hs[u] = noe++;
}

inline void tarjan1(int u, int pre)
{
    dfn[u] = low[u] = ++cnt;
    for(int e = head[u]; ~e; e = edges[e].next)
    {
        if(e == (pre ^ 1)) continue;
        int &v = edges[e].to;
        if(!dfn[v])
        {
            tarjan1(v, e);
            low[u] = std::min(low[u], low[v]);
            if(dfn[u] < low[v]) cut.emplace((1ll * u) << 17 | v);
        }
        else low[u] = std::min(low[u], dfn[v]);
    }
}

inline void tarjan2(int u)
{
    dfn[u] = low[u] = ++cnt;
    stk[++tot] = u;
    for(int e = head[u]; ~e; e = edges[e].next)
    {
        int &v = edges[e].to;
        if(!dfn[v])
        {
            tarjan2(v);
            low[u] = std::min(low[u], low[v]);
            if(dfn[u] == low[v])
            {
                ++scc;
                do{
                    add(stk[tot], scc, nEdges, nHead);
                    add(scc, stk[tot], nEdges, nHead);
                }while(stk[tot--] != v);
                add(u, scc, nEdges, nHead);
                add(scc, u, nEdges, nHead);
            }
        }
        else low[u] = std::min(low[u], dfn[v]);
    }
}

inline void dfs1(int u, int fa)
{
    depth[u] = depth[fa] + 1;
    f[u] = fa, sz[u] = 1;
    for(int e = nHead[u]; ~e; e = nEdges[e].next)
    {
        int &v = nEdges[e].to;
        if(v == fa) continue;
        dfs1(v, u);
        sz[u] += sz[v];
        if(sz[son[u]] < sz[v]) son[u] = v;
    }
}

inline void dfs2(int u, int topf)
{
    dfn[u] = ++cnt;
    top[u] = topf;
    if(!son[u]) return;
    dfs2(son[u], topf);
    for(int e = nHead[u]; ~e; e = nEdges[e].next)
    {
        int &v = nEdges[e].to;
        if(dfn[v]) continue;
        dfs2(v, v);
    }
}

inline int LCA(int u, int v)
{
    while(top[u] != top[v])
    {
        if(depth[top[u]] < depth[top[v]]) std::swap(u, v);
        u = f[top[u]];
    }
    return dfn[u] < dfn[v]? u:v;
}

bool isSon(int fa, int p)
{
    return dfn[fa] <= dfn[p] && dfn[fa] + sz[fa] - 1 >= dfn[p];
}

int main()
{
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n, m, u, v, q, g1, g2, t, c;
    std::cin >> n >> m;
    memset(head + 1, -1, sizeof(int) * n);
    for(int i = 0; i < m; ++i)
    {
        std::cin >> u >> v;
        add(u, v, edges, head);
        add(v, u, edges, head);
    }
    tarjan1(1, -1);
    
    noe = cnt = 0;
    scc = n;
    memset(dfn + 1, 0, sizeof(int) * n);
    memset(low + 1, 0, sizeof(int) * n);
    memset(nHead + 1, -1, sizeof(int) * (n << 1));
    tarjan2(1);
    
    cnt = 0;
    memset(dfn + 1, 0, sizeof(int) * n);
    dfs1(1, 0), dfs2(1, 1);

    std::cin >> q;
    for(int i = 0; i < q; ++i)
    {
        std::cin >> t >> u >> v;
        if(t == 1)
        {
            std::cin >> g1 >> g2;
            if(!cut.count((1ll * g1) << 17 | g2) && !cut.count((1ll * g2) << 17 | g1))
            {
                std::cout << "yes\n";
                continue;
            }

            int fa = dfn[g1] > dfn[g2]? f[g1]:f[g2];
            if(isSon(fa, u) ^ isSon(fa, v)) std::cout << "no\n";
            else std::cout << "yes\n";
        }
        else
        {
            std::cin >> c;
            bool f1 = isSon(c, u), f2 = isSon(c, v);
            if(f1 ^ f2) std::cout << "no\n";
            else if(f1 && f2 && LCA(u, v) == c) std::cout << "no\n";
            else std::cout << "yes\n";
        }
    }
    return 0;
}
```
