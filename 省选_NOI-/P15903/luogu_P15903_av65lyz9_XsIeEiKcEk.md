注意到当将一个位置的石头移动到同一行或同一列的其他空格子时，只需要一步，否则是两步。\
由于每个空格子都必须有石子，所以要最大化一步的数量。\
考虑先记录空格子的数量，并默认它们都需要两步，再计算一步的最大值就可以得出答案。\
那该如何计算一步的数量呢？考虑网络最大流，建边如下：
- 若当前 $a_{i, j} \gt 0$，就连 $s \to (i, j)$，流量为 $a_{i, j} - 1$，表示在 $(i, j)$ 可以将 $a_{i, j} - 1$ 个石子移给其他位置。在找到所有的 $a_{i, k} = 0$ 和 $a_{k, j} = 0$，连 $(i, j) \to (i, k)$，$(i, j) \to (k, j)$，流量为 $1$，表示将 $(i, j)$ 的石子移到那满足只需要一步。
- 否则，即 $a_{i, j} = 0$，就连 $(i, j) \to t$，流量为 $1$，表示记录答案。

然后跑一遍最大流即可。

:::warning{open}
由于种种原因，不能在 $a_{i, j} \gt 0$ 的时候枚举每一个 $a_{i, k} = 0$ 和 $a_{k, j} = 0$ 并单独建边。我这样做时数组开小了 RE，开大了 MLE /ll。\
一种可行的方法是：
- $a_{i, j} \gt 0$ 时，由 $(i, j)$ 朝第 $i$ 行和第 $j$ 列的编号连边，流量为 $\infty$（或 $a_{i, j} - 1$）。
- $a_{i, j} = 0$ 时，就由第 $i$ 行和第 $j$ 行的编号朝 $(i, j)$ 连流量为 $1$ 的边。
- 其他关于 $s, t$ 的边不变。

这样就减少了许多边。
:::

:::info[参考代码]
```cpp
#include <iostream>
#include <queue>
using namespace std;

constexpr int maxn = 505;
constexpr int MAXN = maxn * maxn;
constexpr int inf = 1e9;

int n, a[maxn][maxn], dis[MAXN], pre[MAXN], s, t, head[MAXN], tot = 1, ans;
struct node {int to, nxt, val;} edge[MAXN * 6];

inline void add_edge(int u, int v, int w) {
    edge[++tot] = {v, head[u], w}, head[u] = tot;
}
inline void add(int u, int v, int w) {add_edge(u, v, w), add_edge(v, u, 0);}
inline int num(int x, int y) {return (x - 1) * n + y;} // (x, y) 的编号

inline bool bfs() {
    for (register int i = 1; i <= n * n + 2 * n + 2; ++i) dis[i] = inf;
    queue<int> qwq;
    dis[s] = 0, pre[s] = head[s], qwq.push(s);

    while (!qwq.empty()) {
        int q = qwq.front(); qwq.pop();

        for (register int i = head[q]; i; i = edge[i].nxt) {
            auto [v, tmp, w] = edge[i];
            if (!w || dis[v] != inf) continue;
            dis[v] = dis[q] + 1, qwq.push(v), pre[v] = head[v];
            if (v == t) return true;
        }
    }

    return false;
}

inline int Dinic(int u, int flow) {
    if (u == t) return flow;
    int sum = 0;

    for (register int i = pre[u]; i && flow; i = edge[i].nxt) {
        pre[u] = i;
        auto [v, tmp, w] = edge[i];
        if (dis[v] != dis[u] + 1 || !w) continue;
        int mn = Dinic(v, min(flow, w));
        if (!mn) dis[v] = inf;
        edge[i].val -= mn, edge[i ^ 1].val += mn, sum += mn, flow -= mn;
    }

    return sum;
}

int main() {
    ios :: sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n, s = n * n + 2 * n + 1, t = n * n + 2 * n + 2;
    for (register int i = 1; i <= n; ++i) for (register int j = 1; j <= n; ++j) 
        cin >> a[i][j];

    for (register int i = 1; i <= n; ++i) for (register int j = 1; j <= n; ++j) 
        if (a[i][j]) {
            add(s, num(i, j), a[i][j] - 1), add(num(i, j), n * n + i, inf),
            add(num(i, j), n * n + n + j, inf);
        } else add(n * n + i, num(i, j), 1), add(n * n + n + j, num(i, j), 1), 
        add(num(i, j), t, 1), ++ans;

    ans <<= 1; // 有两步
    while (bfs()) ans -= Dinic(s, inf);
    cout << ans;
    return 0;
}
```
:::
