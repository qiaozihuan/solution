构造题。

考虑每个点度数较小的情况，不难发现我们可以把边看作点，然后暴力将连接一个点之间的边暴力两两连边，然后跑最短路。

原图：

![](https://cdn.luogu.com.cn/upload/image_hosting/2f1i0hze.png)

建图（暴力，我们将边看作点）：

![](https://cdn.luogu.com.cn/upload/image_hosting/1tbyq9e9.png)

但是我们发现这种方法边数可以被卡到 $m^2$ 级别（菊花图）。

考虑如何优化这个过程。

我们发现，一个边往比自己大的边走是需要补代价的，往比自己小的点走不用补代价。

短暂思索后，发现可以将原图上的边按照边权排序，设 A < B < C（边权）。

A 到 C 的代价即为 A 到 B 的代价再加上 B 到 C 的代价。

然后可以构建出下面这张图。

![](https://cdn.luogu.com.cn/upload/image_hosting/hfjuwbhs.png)

我们对于每个边点的一端都建出一个辅助点，辅助点向第一个比自己大的点连有向边，边权为需补的代价，向比自己第一个小的点连有向边，边权为 0，因为不用补代价。

至此，本题解决，我们需要建 $3 \times m$ 左右个点，以及 $6 \times m$ 条边，然后在上面跑最短路即可。复杂度 $\mathcal O(m\log m)$。

code:

```cpp
int n, m, cnt, dis[L];

struct node {
    int u, v, w;
} f[L];

vector<pii> nds[L];
vector<pii> e[L];

void dij(int u) {
    dis[u] = inf; priority_queue<pii, vector<pii>, greater<pii> > p; p.push({0, u});
    while(!p.empty()) { auto tp = p.top(); p.pop(); int u = tp.second;
        if(dis[u] != inf) continue;
        dis[u] = tp.first;
        for(auto v : e[u]) {
            if(dis[v.first] == inf) p.push({v.second + dis[u], v.first});
        }
    }
}

signed main() {
    rd(n, m);
    f[1].u = 0, f[1].v = 1, f[1].w = 0;
    rep(i, 2, m + 1) rd(f[i].u, f[i].v, f[i].w);
    f[m + 2].u = n + 1, f[m + 2].v = n, f[m + 2].w = 0;
    cnt = m + 2;
    rep(i, 1, m + 2) {
        e[i].pb({++ cnt, f[i].w});
        e[cnt].pb({i, 0});
        nds[f[i].v].pb({i, cnt});
        e[i].pb({++ cnt, f[i].w});
        e[cnt].pb({i, 0});
        nds[f[i].u].pb({i, cnt});
    } 
    rep(i, 1, n) sort(nds[i].begin(), nds[i].end(), [&](pii a, pii b) { return f[a.first].w < f[b.first].w; }); // 
    rep(i, 1, n) {
        rep(j, 0, signed(nds[i].size()) - 2) {
            e[nds[i][j].second].pb({nds[i][j + 1].second, f[nds[i][j + 1].first].w - f[nds[i][j].first].w});
            e[nds[i][j + 1].second].pb({nds[i][j].second, 0});
        }
    }
    rep(i, 1, cnt) dis[i] = inf; dij(1);
    cout << dis[m + 2] << endl;
    return 0;
}
```
