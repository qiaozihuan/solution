为什么现有的题解全是 SSP 啊？

## SSP 连续最短路

其他题解讲的比较清楚，这里只提一下思想：寻找增广路的时候用费用最小的增广路去增广即可，注意由于反向边费用为负，在原图无负圈时只能使用 Bellman-Ford 和 SPFA 求解最短路，在原图有负圈时需使用消圈算法。

该算法由于寻找的不再是经过边数最小的增广路，不能说明每条关键边被增广一次最短路长度增加，也就无法每条边至多成为 $\mathcal{O}(|V|)$ 次关键边，所以是 FF 的复杂度上界 $\mathcal{O}(nm|f|)$，已经被 Min_25 卡成 $\mathcal{O}(n^32^{n/2})$ 了。

### Code

代码方便，但是肉眼可见的慢，跑了 1500ms。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ld cin
#define jyt cout
#define int long long
#define ll long long
#define ull unsigned long long
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
const int N = 1e5 + 7;
const int inf = 1e9 + 7;
const ll linf = 1e18 + 7;
const int P = 998244353;
namespace JoKing {
	int n, m, S, T, Q[N], vis[N], Dfs_vis[N], dis[N], now[N], Ans1 = 0, Ans2 = 0;
	struct Node {int to, nxt, w, cost;} e[N << 1]; int h[N], ec = 1;
	inline void AddEdge(int u, int v, int w, int cost) {e[++ec].to = v, e[ec].nxt = h[u], e[ec].w = w, e[ec].cost = cost, h[u] = ec;}
	inline void SpanEdge(int u, int v, int w, int cost) {AddEdge(u, v, w, cost), AddEdge(v, u, 0, -cost);}
#define nxt(x) (x = (x + 1 > n ? 1 : x + 1))
#define FR(x) for (int i = x, v = e[i].to, w = e[i].w, cost = e[i].cost; i; i = e[i].nxt, v = e[i].to, w = e[i].w, cost = e[i].cost)
	inline bool Spfa() { int head = 1, tail = 1, sz = 1; REP(i, 1, n) now[i] = h[i], dis[i] = linf, Dfs_vis[i] = 0; dis[Q[head] = S] = 0;
		for (int x = Q[head]; sz; x = Q[nxt(head)], --sz, vis[x] = 0) 
			FR(h[x]) if (w && dis[v] > dis[x] + cost) dis[v] = dis[x] + cost, (!vis[v] && (Q[nxt(tail)] = v, ++sz, vis[v] = 1));
		return dis[T] != linf;
	}
	inline int Dfs(int x, int flow) {
		if (x == T) return Ans1 += flow, flow; int used = 0, flowing_boat = 0; Dfs_vis[x] = 1;
		FR(now[x]) if ((now[x] = i) && !Dfs_vis[v] && w && dis[v] == dis[x] + cost && (flowing_boat = Dfs(v, min(w, flow - used)), Ans2 += cost * flowing_boat, e[i].w -= flowing_boat, e[i ^ 1].w += flowing_boat, (!flowing_boat && (dis[v] = linf)), used += flowing_boat) == flow) return used; 
		return used;
	}
	signed main() { int u, v, w, cost;
		ld >> n >> m >> S >> T;
		REP(i, 1, m) ld >> u >> v >> w >> cost, SpanEdge(u, v, w, cost);
		while (Spfa()) Dfs(S, linf);
		jyt << Ans1 << ' ' << Ans2 << '\n';
		return 0;
	}
}
signed main() {
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	JoKing::main(); return 0;
}
```

## KM 重标号 & zkw 费用流

核心：SPFA 很慢，所以手动模拟最短路。

每增广一次需要跑一遍 SPFA 的原因是增广后关键边会消失，有反向边会加入，导致距离数组变化，考虑利用标号快速维护距离数组。

最开始，将每个点的标号 $d$ 全部置为 $0$。我们称满足 $d_v = d_u + w(u,v)$ 的边为可行边，可以由 $S$ 只经过可行边到达的点构成的连通块称作可行连通块，此时，求出所有一段位于可行连通块，另一端不位于可行联通块的边 $(u,v)$ 中 $\delta w = d_u + w(u,v) - d_v$ 最小的边。

若 $S,T$ 均在可行连通块中，使用可行边进行增广，反之说明有些点的标号 $d_v$ 过小，需要增加，而我们肯定贪心的想使得增加的权值最小。那究竟需要增加多少呢？发现一条边 $(u,v)$ 想成为可行边，需要满足 $d_u + w(u,v) = d'_v$，那么此时权值变化量为 $d'_v-d_v=d_u+w(u,v)-d_v$，正是我们上面所维护的 $\delta w$，此时修改 $\delta w$ 最小的边的 $d_v$ 的值，重新尝试增广。若没有结点可以扩展可行边且无增广路，算法终止。

该算法在增广路较短的时候比 SSP 常数更为优秀。

很不幸的是，这个基于 SSP 的费用流也被 Min_25 卡成指数复杂度了。

### Code

由于它平时实际表现仅比 SSP 略好（除非特意卡 SSP 的题），所以没有代码实现。

## Primal-Dual 原始~~人~~对偶算法

核心：SPFA 太慢，所以 Dijkstra。

你可能会问：负权图怎么 Dijkstra？类似多元最短路，考虑添加偏移量使边权非负。

SPFA 跑一遍求出距离数组 $d$，设置初始势能 $h_i=d_i$。此时，设新权值 $w'(u,v) = w(u,v)+h_u-h_v$。

为什么这么设？因为根据最短路性质 $d_u+w(u,v) \ge d_v$，所以 $w'(u,v)=w(u,v)+d_u-d_v \ge w(u,v)+d_u-(d_u+w(u,v))=0$，此时新边权非负，而且原图关键边的新边权为 $0$，仍可以正确的找到增广路！此时，使用 Dijkstra 求出新边权上最短路距离数组 $d'_u=d_u+h_S-h_u$，由于 $h_S=0$，不难得到 $d_u=d'_u+h_u$。

现在考虑增广一次后，关键边 $(u,v)$ 流量变为 $0$，被删除，加入反向边 $(v,u)$，我们需要证明在这之后边权仍非负。

因为 $(u,v)$ 在最短路上，所以 $d'_u + w'(u,v) = d'_u + (w(u,v)+h_u-h_v)=d'_v$，那么有：

$$
\begin{aligned}
&w(v,u) = -w(u,v) = d'_u+h_u-(d'_v+h_v) \\
&w(v,u)+(d'_v+h_v)-(d'_u+h_u) = 0 \ge 0
\end{aligned}
$$

所以令 $h'_u=h_u+d'_v$ 即可，可以证得此时 $(u,v)$ 的新边权仍非负，所以本算法拥有正确性。此时用 Dijkstra 求出新势能下最短路，如此往复扩流直至无法扩流。

$\mathcal{O}(|f|m\log m)$，较为快速。

### Code

代码常数太大，相比 SSP 还是快了 $3$ 倍，需要 500ms。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace fast_IO{ // 省略快读快写
...
} using namespace fast_IO;
#define ll long long
#define ull unsigned long long
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
const int N = 5e3 + 7;
const int M = 1e5 + 7; // 反向边 双倍空间
const int inf = 1.05e9 + 7;
const ll linf = 1e18 + 7;
const int P = 998244353;
namespace MCMF { // Min-cost-Max-flow
    int n, m, S, T, d[N], p[N], h[N]; bool inq[N], vis[N];
    struct Edge {int u, v, nxt, w, cost;} e[M]; int head[N], ec = 1; // 边编号从 2 开始 方便寻找反向边
    inline void AddEdge(int u, int v, int w, int cost) {e[++ec] = (Edge) {u, v, head[u], w, cost}, head[u] = ec;}
    inline void Span(int u, int v, int w, int cost) {AddEdge(u, v, w, cost), AddEdge(v, u, 0, -cost);}
    inline bool SPFA() {
        static queue<int> Q; 
        REP(i, 1, n) inq[i] = false, d[i] = inf;
        Q.emplace(S), inq[S] = true, d[S] = 0;
        while (!Q.empty()) {
            int x = Q.front(); Q.pop(), inq[x] = false;
            for (int i = head[x], v = e[i].v; i; i = e[i].nxt, v = e[i].v)
                if (e[i].w && d[v] > d[x] + e[i].cost) {
                    d[v] = d[x] + e[i].cost;
                    if (!inq[v]) Q.emplace(v), inq[v] = true;
                }
        }
        return d[T] != inf;
    }
    struct Node {int x, dis; inline bool operator < (const Node &p) const {return dis > p.dis;}};
    inline pair<int, int> solve() {
        if (!SPFA()) return {0, 0};
        static priority_queue<Node> Q;
        REP(i, 1, n) h[i] = d[i], vis[i] = false, d[i] = inf; // 初始势能
        int Flow = 0, Cost = 0;
        while (true) {
            Q.emplace((Node) {S, d[S] = 0});
            while (!Q.empty()) { // 执行 Dijkstra.
                int x = Q.top().x; Q.pop();
                if (vis[x]) continue; else vis[x] = true;
                for (int i = head[x], v = e[i].v; i; i = e[i].nxt, v = e[i].v)
                    if (e[i].w && d[v] > d[x] + e[i].cost + h[x] - h[v]) d[v] = d[x] + e[i].cost + h[x] - h[v], p[v] = i, Q.emplace((Node) {v, d[v]});
            }
            if (d[T] == inf) break;
            int flowing_boat = inf, costing_boat = 0; // 当前增广路流流量,当前增广路流单位费用
            for (int x = T; x != S; x = e[p[x]].u) flowing_boat = min(flowing_boat, e[p[x]].w), costing_boat += e[p[x]].cost;
            Flow += flowing_boat, Cost += flowing_boat * costing_boat;
            for (int x = T; x != S; x = e[p[x]].u) e[p[x]].w -= flowing_boat, e[p[x] ^ 1].w += flowing_boat;
            REP(i, 1, n) h[i] += d[i], vis[i] = false, d[i] = inf; // 更新势能
        }
        return {Flow, Cost};
    }
} using namespace MCMF;
namespace JoKing {

    signed main() { int u, v, w, c;
        ld >> n >> m >> S >> T;
        REP(i, 1, m) ld >> u >> v >> w >> c, Span(u, v, w, c);
        pair<int, int> Ans = solve();
        return jyt << Ans.first << ' ' << Ans.second << '\n', 0; 
    }
}
signed main() {
#ifndef WYY 
    // freopen("mcmf.in", "r", stdin);
    // freopen("mcmf.out", "w", stdout);
#endif
    JoKing::main(); return 0;
}
```

## 参考资料

- [OI-WIKI 费用流](https://oi-wiki.org/graph/flow/min-cost/)。
- [Manjusaka丶梦寒 网络流学习--费用流](https://www.cnblogs.com/rmy020718/p/9548758.html)。
- [Min_25 最小費用最大流の悪例題](https://web.archive.org/web/20211009144446/https://min-25.hatenablog.com/entry/2018/03/19/235802)。
