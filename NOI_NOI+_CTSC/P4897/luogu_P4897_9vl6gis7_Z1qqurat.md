试着写写最小割树的算法总结捏。

最小割树解决的问题是类似于给你一个图，要求快速查询任意两点之间的最小割（也就是以这两个点为源汇的最小割）。自然不可以每次都重新跑一遍 Dinic，要得出一个能快速查询的结构。这就是最小割树。

具体就是这样：点集初始为图中所有的点。

1.若点集内只剩下 $1$ 个点，直接终止。

2.否则从点集任意选择两个点作为源汇 $s, t$，跑一遍全局的最大流，求出 $s, t$ 之间的最小割 $w$，在树中连边 $(s, t, w)$。

3.现在的残量网络就会把点集内的点分为与 $s$ 相通和与 $t$ 相通的两个不相通点集，那么分别递归这两个点集即可。

这为啥对啊？因为你每次割，割掉的边肯定不会全部位于 $s$ 相通 / $t$ 相通的点集内，肯定会将原点集分离成两部分。

那建出来就会是一棵树，$u, v$ 之间的最小割就是树上 $u, v$ 路径上的最小边权。这很好理解，因为 $u, v$ 路径上的每一条边都代表着一种割开 $u, v$ 的方法，那么最小的边权肯定就是最小割了。

实现的话我是用 vector 传当前点集，可能慢但是好写。每次跑完网络流记得要退流，说白了就是把剩余容量恢复成原先的初始边权。

然后有几个小题题。你会发现网络流题的很多数据范围都极小，所以一些平常大数据范围下需要用一些 DS 之类的技巧维护的东西可能直接暴力就能求。

* 求不同的最小割数：把树上的所有边权放到 unique 一下即可。

* P3729：题意就是给你一个有点权无边权的无向连通图，每次给出一个 $x$，要求在你选出的点集权值和 $\ge x$ 的情况下，使得点集内的点对 $(u, v)$ 都满足 $u, v$ 之间存在至少 $k$ 条不交的路径，然后最大化这个 $k$。

  这咋做啊，首先 $u, v$ 之间在至少 $k$ 条不交的路径等价于以 $u, v$ 为源汇，所有边的容量都看作 $1$，$u, v$ 之间的最大流 $\ge k$。你发现这个 $(u, v)$ 不只一组啊，考虑转最大流为最小割。那么相当于 $u, v$ 之间最小割 $\ge k$，也就是最小割树上的 $u, v$ 之间最小边权 $\ge k$。

  考虑一个类似于 Kruskal 的过程，把最小割树上的边从大到小排序，然后依次加入。用并查集实时维护当前点权和最大的连通块的权值。因为你当前最小树边都是一个值，所以点权和最大的肯定更有竞争力。如果某个询问的 $x \le$ 目前最大点权和 $maxs$，那么用当前的最小树边 $w$ 去更新这个 $x$ 对应的答案。

* CF343E：shit。首先考虑一个类似于边分治的过程，每次选出最小割树上边权最小的边 $(u, v, w)$，考虑到无论如何总会有一组 $(a_i, a_{i + 1})$ 经过了它，所以它肯定会贡献一个 $w$ 当做最小割而被算入答案中。所以答案就是最小割树上所有边的边权和。现在考虑构造方案，通过手动分析最小割树与最小割的性质，发现先将 $u$ 所在连通块走了，再走 $(u, v)$，最后走 $v$ 所在连通块，答案最大。所以直接边分治，每次找出当前连通块内最小权边，然后往这条边两侧递归，如果连通块大小 为$1$ 就输出该点，之后退出。注意边分治最好用链式前向星，因为边分治的 $vis$ 是对边打，也方便得到反向边，然后最小割树的加边最好别和网络流的建边用同一个函数，因为这两者的反向边建法不同，然后别建树的时候把边加多了。

给一个板子代码。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define pii pair<int, int>
#define mr make_pair
#define fi first
#define se second 
using namespace std;
const int N = 505, M = 6005;
int n, m, q, tot = 1, to[M], nxt[M], head[M], limit[M], cut[N][N];
vector <pii> T[N];

void addedge(int u, int v, int w) {
    to[++tot] = v, limit[tot] = w, nxt[tot] = head[u], head[u] = tot;
    to[++tot] = u, limit[tot] = 0, nxt[tot] = head[v], head[v] = tot;
    return ;
}

namespace Dinic{
    int cur[M], s, t, dis[N];
    queue <int> q;
    void FlowBack() {
        for (int i = 2; i <= tot; i += 2) {
            limit[i] += limit[i ^ 1], limit[i ^ 1] = 0;
        }
        return ;
    }
    int Augmenting(int u, int rest) {
        if(u == t) return rest;
        int ret = 0;
        for (int i = cur[u]; i && rest; i = nxt[i]) {
            cur[u] = i;
            int v = to[i], c = min(rest, limit[i]);
            if(dis[v] == dis[u] + 1 && c) {
                int f = Augmenting(v, c);
                rest -= f, ret += f;
                limit[i] -= f, limit[i ^ 1] += f;
            }
        }
        if(!ret) dis[u] = -1;
        return ret;
    }
    int MaxFlow(int ss, int tt) {
        FlowBack();
        int maxflow = 0; s = ss, t = tt;
        while(1) {
            while(!q.empty()) q.pop();
            memset(dis, -1, sizeof(dis));
            memcpy(cur, head, sizeof(head));
            dis[s] = 0, q.emplace(s);
            bool bl = 0;
            while(!q.empty()) {
                if(bl) break;
                int u = q.front(); q.pop();
                for (int i = head[u]; i; i = nxt[i]) {
                    int v = to[i];
                    if(dis[v] == -1 && limit[i]) {
                        dis[v] = dis[u] + 1;
                        if(v == t) { bl = 1; break;}
                        q.emplace(v);
                    }
                }
            }
            if(dis[t] == -1) return maxflow;
            maxflow += Augmenting(s, 2e9);
        }
    }
    void Cut(vector <int> vec) {
        if(vec.size() == 1) return ;
        int ss = vec[0], tt = vec[1], w = MaxFlow(ss, tt);
        T[ss].emplace_back(tt, w), T[tt].emplace_back(ss, w);
        vector <int> vec1, vec2;
        for (int i : vec) {
            if(dis[i] != -1) vec1.emplace_back(i);
            else vec2.emplace_back(i);
        }
        Cut(vec1), Cut(vec2);
        return ;
    }
}

void dfs(int u, int ff, int s) {
    for (pii e : T[u]) {
        int v = e.fi, w = e.se;
        if(v == ff) continue;
        cut[s][v] = min(cut[s][u], w);
        dfs(v, u, s);
    }
    return ;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (int i = 1, u, v, w; i <= m; ++i) {
        cin >> u >> v >> w;
        addedge(u, v, w), addedge(v, u, w);
    }
    vector <int> vec;
    for (int i = 1; i <= n; ++i) vec.emplace_back(i);
    Dinic::Cut(vec);   
    memset(cut, 0x3f, sizeof(cut));
    for (int i = 1; i <= n; ++i) dfs(i, 0, i);
    /*for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= n; ++j) {
            cout << i << ' ' << j << ' ' << cut[i][j] << "\n";
        }
    }*/
    cin >> q;
    for (int i = 1, u, v; i <= q; ++i) {
        cin >> u >> v; cout << cut[u][v] << "\n";
    }
    return 0;
}
```
