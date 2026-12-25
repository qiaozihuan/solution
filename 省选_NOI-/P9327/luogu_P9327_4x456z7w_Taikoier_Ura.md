## 说在前面

我去我也是开智了啊~~竟然花了 3.5h 切绿题~~。

前置知识：最短路，并查集。

## 题目分析

我们考虑先跑 $n$ 次分别以 $1\sim n$ 作为起点的最短路，在最短路中我们维护两个东西，一个是长度，而另一个则是最短路的数量。

接着我们枚举起点的邻边，设起点为 $s$，该边连接的点为 $x$，当前边权为 $w$。

此时大力分讨：

1. $x < s$：之前已经算过，不考虑。
2. $dis _ x < w$：说明最短路端点和 $s$ 无关，不考虑。
3. $dis _ x = w \land cnt _ x = 1$：说明只有一种走法，即这一条边，所以我们直接连这条边。
4. $dis _ x = w \land cnt _ x > 1$：不考虑。

情况 4 这样做为什么是对的呢？我们思考它最后会变成什么样子。如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/g2dfqf1b.png)

在这个图中我们认为这些直角三角形一样的东西两条直角边的长度和等于斜边，打勾的边是我们最后连的必经边，容易发现这些边是强制选择且现在的方案已经能满足所有最短距离需求，再选其他边肯定会造成多余花费。

具体地，我们会发现，一条 $s \to x$ 的边，会被划分为若干相等的边 $s \to p _ 1 \to p _ 2 \to \cdots \to p _ k \to x$，然后这些分出来的小边又会被接着划分，那么最后一定会出现分不动的情况，这个时候所有分不动的边就是必经边，我们把它们全部拼起来，它们会一层一层满足上层的最短路径，接着满足 $s \to x$。

然后你兴高采烈写完了，接着写了个对拍：为什么挂了？

注意数据范围：

> $0 \le l _ i \le 10 ^ 9$

而当一条边长度为 $0$ 时，会出现如下情况：假设有边 $(1,2,3)$（三个数分别代表 $(u, v, l)$）和边 $(2,3,0)$，dijkstra 是不能处理这种情况的，它会导致你算出从 $1 \to 2$ 的最短路数量是 $2$，那么这个时候怎么办呢？

我们观察一条长度为 $0$ 的边，注意到连接的两个端点实际上是可合并的，因为这两个点可以看作一个点，这启示我们对于所有长度为 $0$ 的边合并相邻的两个点。

但是我们是要花费最小的，所以我们把所有的长度为 $0$ 的边搞出来，再跑一个类似 kruskal 的东西就行。

那么之后使用的所有节点都不能直接用，要先找到当前节点所在根。

然后做完了，重边贪心搞一搞就 OK。

## 完整代码

我的代码不是给人看的，为了保证您的身心健康，请您按需查看。

:::success[AC 代码]
```cpp
#include <bits/stdc++.h>

#define int long long
#define PII pair<int, int>

using namespace std;

namespace zcq_qwq {
    const int N = 2000 + 5, inf = 0x3f3f3f3f3f3f3f3f;

    struct edge {
        int to, w, c;
    };

    struct node {
        int u, v, w, c;
    } b[N], p[N];

    vector<edge> G[N];

    int n, m, tot, ans, cnt;

    int fa[N], d[N], path[N];

    int f[N][N];

    bool vis[N], had[N];

    int find(int x) {
        if (fa[x] == x) return x;
        return fa[x] = find(fa[x]);
    }

    void merge(int x, int y) {
        x = find(x), y = find(y);
        if (x != y) {
            fa[x] = y;
        }
    }
    
    void dijkstra(int st) {
        st = find(st);
        if (had[st]) return;
        had[st] = true;
        for (int i = 1; i <= n; i++) {
        	d[i] = inf, vis[i] = path[i] = 0;
		} 
        priority_queue<PII, vector<PII> , greater<PII> > pq;
        pq.push({0, st});
        d[st] = 0;
        path[st] = 1;
        while (!pq.empty()) {
            int u = pq.top().second;
            pq.pop();
            if (vis[u]) continue;
            vis[u] = true;
            if (path[u] >= 2) path[u] = 2;
            for (auto [i, j, k] : G[u]) {
                i = find(i);
                if (d[i] > d[u] + j) {
                    d[i] = d[u] + j;
                    path[i] = 1;
                    pq.push({d[i], i});
                } else if (d[i] == d[u] + j) {
                    path[i] += path[u];
                }
            }
        }
        for (auto [i, j, k] : G[st]) {
            i = find(i);
            if (d[i] == j && i > st && path[i] == 1) {
                ans += k;
            }
        }
    }

    void kruskal() { // 缩点
        for (int i = 1; i <= cnt; i++) {
            int x = find(p[i].u), y = find(p[i].v);
            if (x != y) {
                fa[x] = y;
                ans += p[i].c;
            }
        }
    }

    void main() {
        cin >> n >> m;
        b[0] = {0, 0, inf, inf};
        for (int i = 1; i <= m; i++) {
            int u, v, l, c;
            cin >> u >> v >> l >> c;
            if (u == v) continue;
            b[i] = {u, v, l, c};
            if (l == 0) {
                p[++cnt] = {u, v, l, c};
            }
        }
        for (int i = 1; i <= n; i++) {
            fa[i] = i;
        }
        sort(p + 1, p + cnt + 1, [](node x, node y) {
            return x.c < y.c;
        });
        kruskal();
        memset(f, 0, sizeof f);
        for (int i = 1; i <= m; i++) {
            auto [u, v, l, c] = b[i];
            u = find(u), v = find(v);
            if (u == v) continue;
            b[i] = {u, v, l, c};
            // 这下面是判重边
            if (b[f[u][v]].w > b[i].w) {
                f[u][v] = i;
            } else if (b[f[u][v]].w == b[i].w) {
                if (b[f[u][v]].c > b[i].c) {
                    f[u][v] = i;
                }
            }
            if (b[f[v][u]].w > b[i].w) {
                f[v][u] = i;
            } else if (b[f[v][u]].w == b[i].w) {
                if (b[f[v][u]].c > b[i].c) {
                    f[v][u] = i;
                }
            }
        }
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n; j++) {
                if (f[i][j]) {
                    G[i].push_back({j, b[f[i][j]].w, b[f[i][j]].c});
                }
            }
        }
        for (int i = 1; i <= n; i++) {
            dijkstra(i);
        }
        cout << ans;
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    // freopen("roads.in", "r", stdin);
    // freopen("roads.out", "w", stdout);
    zcq_qwq::main();
    return 0;
}

/*
考虑跑出来最短路之后，我们看每一个起点的出边，要求to>st。
然后就是啥呢
我们确定这条边连不连，如果说它的长度=边权并且只有一条路径，那么说明这条边是必须连的
不然呢，好像就不用连了

？
s * 出题人怎么还要写对拍

woc 忘记写重边了

我的代码好像处理不了 0 边权

那我们就直接把边权为0的缩成一个点
*/

```
:::

## 说在后面

~~我是区。~~

观察，注意，启示。

若代码、思路讲解有误，欢迎提出！
