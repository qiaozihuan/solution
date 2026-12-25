### 思路

有一个显然但是错误的思路：将一条边 $(x,y)$ 的权值当作 $\displaystyle\min\Big(\sum_{c(x,k)=c(x,y)}p(x,k)-p(x,y),p(x,y)\Big)$，直接跑最短路。

这样会漏掉一种情况：走 $x\to y\to z$，最优方案可能是将所有 $(x,k)\ (c(x,k)=c(x,y),k\ne y)$ 都改成其他颜色，然后以 $0$ 的代价走过 $(x,y),(y,z)$。下图就是例子（$1\to 2\to 5$）：

![](https://cdn.luogu.com.cn/upload/image_hosting/4zh8knr8.png)

考虑建虚点处理上述情况：

1. 对每个点的每一种颜色的出边建一个虚点。对于一条边 $(x,y)$，令 $x$ 的颜色为 $c(x,y)$ 的虚点为 $u$。

1. 连边 $(x,u)$，令 $c(x,u)=0,p(x,u)=0$。（注意，虚点连出的都是有向边，下同）

1. 连边 $(u,y)$，令 $c(u,y)=0,p(u,y)=\displaystyle\sum_{c(x,k)=c(x,y)}p(x,k)-p(x,y)$。

1. 连边 $(y,u)$，令 $c(y,u)=0,p(y,u)=0$。

如下图：（由于软件显示问题，下图中用 $6.,7.$ 代替 $6,7$）

![](https://cdn.luogu.com.cn/upload/image_hosting/j5xvcfah.png)

可以发现，建立虚点后，所有 $x\to y\to z$ 的路径包含了所有可能的最优路径，跑最短路即可。

### 代码

这题的出边需要排序，因此用 vector 存图。

注意千万不能用迭代器遍历出边，因为加边操作会使迭代器失效，从而 RE。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, cnt;
long long s[1000005], dis[1000005];
bitset<1000005> vis;
struct graph {
    int y, c;
    long long p;
};
vector<graph> g[1000005];
priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<pair<long long, int>>> q;
bool cmp(graph x, graph y) {
    return x.c < y.c;
}
void dijkstra() {
    memset(dis, 0x3f, sizeof dis);
    dis[1] = 0, q.push({0, 1});

    while (!q.empty()) {
        int x = q.top().second;
        q.pop();

        if (vis[x])
            continue;

        vis[x] = 1;

        for (graph i : g[x]) {
            int y = i.y, c = i.c;
			long long p = i.p;

            if (dis[x] + p < dis[y]) {
                dis[y] = dis[x] + p;
                q.push({dis[y], y});
            }
        }
    }
}
int main() {
    cin >> n >> m;
    cnt = n;

    while (m--) {
        int x, y, a, b;
        cin >> x >> y >> a >> b;
        g[x].push_back({y, a, b});
        g[y].push_back({x, a, b});
    }

    for (int i = 1; i <= n; i++) {
        sort(g[i].begin(), g[i].end(), cmp);

        for (int j = 0; j < g[i].size(); j++)
            if (g[i][j].c)
                s[g[i][j].c] += g[i][j].p;

        for (int j = 0; j < g[i].size(); j++) {
            int y = g[i][j].y, c = g[i][j].c;
            long long p = g[i][j].p;

            if (!c)
                continue;

            if (!vis[c]) {
                g[i].push_back({++cnt, 0, 0});
                vis[c] = 1;
            }

            g[cnt].push_back({y, 0, s[c] - p});
            g[y].push_back({cnt, 0, 0});
        }

        for (int j = 0; j < g[i].size(); j++)
            if (g[i][j].c)
                s[g[i][j].c] = vis[g[i][j].c] = 0;
    }

    dijkstra();

    if (dis[n] > 1e18)
        cout << "-1";
    else
        cout << dis[n];

    return 0;
}
```
