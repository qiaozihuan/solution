# 【PMOI-4】 可怜的团主

:::info[生活小技巧]
图上问题可以考虑转换成树来做，例子：[P14362](https://www.luogu.com.cn/problem/P14362) 等一系列最小生成树题。
:::

## 思路

### Sub $2$

直接在图上做显然不太现实。注意到有个部分分满足图是一棵树，我们考虑这东西如何上树：

1. 如果要满足 b6e0 的要求，直接乱搞求独立集，在里面随便输出 $\left\lfloor\dfrac n3 \right\rfloor$ 个点即可。
2. 如果要满足 ducati 的要求，我们先满足“所有点都被覆盖”：我们可以从叶子走到另一个叶子。
   
考虑把所有叶子按 dfs 序排序，然后第一个连最后一个，第二个连倒数第二个……简单 hack：

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/7611kcxi.png)
:::

按照上面的方法，路径一共有以下几条：

- $3\to2\to1\to9\to10$；
- $5\to4\to8$；
- $7$。

好了，我们成功地发现 $6$ 被忽略了。考虑换一种构造方法。

考虑把所有叶子按 DFS 序排序，设一共 $x$ 个叶子，我们让第一个连第 $\left\lfloor\dfrac x2\right\rfloor+1$ 个，第二个连第 $\left\lfloor\dfrac x2\right\rfloor+2$ 个……

这样路径就变成了：

- $3\to2\to1\to4\to6\to7$；
- $5\to4\to8$；
- $7\to6\to4\to1\to9\to10$。

搞定。好了我们考虑满足“一共 $\left\lceil\dfrac n6\right\rceil$ 条路径”的要求。显然这么搞要求 $x=\left\lceil\dfrac n6\right\rceil\times2\le\left\lceil\dfrac n3\right\rceil$，那么我们**优先满足 b6e0 的要求**。

### Sub $3$

注意到蒟蒻不会在图上求独立集。注意到树的叶子之间没有连边，那我们可以在图上找到一棵生成树满足叶子之间没有边。

注意到图的 DFS 生成树叶子之间实际上没有边。感性证明一下：在图上 DFS，如果走到尽头，要么是这个点度数为 $1$ 走到这周围没有点；要么就是旁边全是祖宗或其他子树的节点。可能是其他子树的叶子吗？那当时递归到那个点之后，旁边还有空的点你不递归下去？

那么我们数一下 DFS 生成树的叶子数量 $y$，如果 $y\ge\left\lfloor\dfrac n3 \right\rfloor$，满足 b6e0 的要求，随便输出 $y\ge\left\lfloor\dfrac n3 \right\rfloor$ 个叶子，否则按上面的连边方法满足 ducati 的要求即可。

总时间复杂度约为 $ O(n\log_2n+n^2)\approx O(n^2)$。

剩下有些细节在代码里有注释和高亮。

## ACCode

```cpp line-numbers lines=87-90,99-103
#include <iostream>
#include <vector>
#include <algorithm>
#include <stack>
using namespace std;

const int maxn = 1e3+5;
vector<int> G[maxn],H[maxn];
int dfn[maxn],__cnt;
int sons[maxn],scnt;

void init(int u) {
    dfn[u] = ++__cnt;
    int f = 0;
    for (int v : G[u]) {
        if (dfn[v]) continue;
        H[u].push_back(v);
        H[v].push_back(u);
        init(v); f++;
    }
    if (f == 0) sons[++scnt] = u;
}

int z[maxn][32],d[maxn];

void ddd(int u, int vat) {
    d[u] = d[vat]+1;
    z[u][0] = vat;
    for (int j = 1; j <= 20; j++)
        z[u][j] = z[z[u][j-1]][j-1];
    for (int v : H[u]) {
        if (v == vat) continue;
        ddd(v,u);
    }
}
int LCA(int u, int v) {
    if (d[u] < d[v]) swap(u,v);
    for (int i = 20; i >= 0; i--)
        if (d[z[u][i]] >= d[v]) u = z[u][i];
    if (u == v) return v;
    for (int i = 20; i >= 0; i--)
        if (z[u][i] != z[v][i]) {
            u = z[u][i];
            v = z[v][i];
        }
    return z[u][0];
}
void get(int u, int v) {
    vector<int> p1 = {u};
    stack<int> p2;
    int l = LCA(u,v);
    while (u != l) {
        u = z[u][0];
        p1.push_back(u);
    }
    while (v != l) {
        p2.push(v);
        v = z[v][0];
    }
    while (!p2.empty()) {
        p1.push_back(p2.top());
        p2.pop();
    }
    cout << p1.size();
    for (int i : p1)
        cout << " " << i;
    cout << endl;
}

int main() {
    int n,m;
    cin >> n >> m;
    while (m--) {
        int u,v;
        cin >> u >> v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    init(1);
    if (scnt >= n/3) {
        cout << "2\n";
        int cnt = n/3;
        for (int i = 1; i <= cnt; i++)
            cout << sons[i] << " ";
    } else {
        cout << "1\n"; 
        if (H[1].size() == 1) sons[++scnt] = 1;
        // 注意到这里，如果根在树上度数为 1 也算叶子。
        // 为什么不在上面算呢？随便一个环轻松 hack：
        // 这样生成树是一条链，唯一一个叶子和根在图上是有边相连的。
        sort(sons+1,sons+scnt+1,[](int x, int y) {
            return dfn[x] < dfn[y];
        });
        ddd(1,0);
        int cnt = (n+5)/6;
        for (int i = 1, j = scnt/2+1; j <= scnt; i++,j++,cnt--)
            get(sons[i],sons[j]);
        int pos = 1;
        while (cnt--) {
            get(pos,pos); pos++;
        }
        // 如果不够随便输出几条路径。
        // 这里偷个懒：题目没说路径两个端点必须不同。
    }
    return 0;
}
```
