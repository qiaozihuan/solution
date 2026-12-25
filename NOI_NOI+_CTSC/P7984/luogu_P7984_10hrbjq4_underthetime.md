## 题意

> 给定 $n$ 个点，每个点有激活和未激活两种状态。你有 $k$ 种操作，第 $i$ 种操作有 $4$ 个参数 $c_i,p_i,l_i,r_i$，当编号为 $c_i$ 的点激活时，你可以花费 $p_i$ 的代价使得编号在 $[l_i,r_i]$ 区间内的点全部激活。对于每个 $i$，求一开始只有 $i$ 被激活的情况下，激活 $1$ 和 $n$ 两个点的最小代价。
>
> $1\le n,k\le 10^5$，$1\le p_i\le 10^9$。

## 解法

对于点 $u$，若按照题意建出一张图，那么最优路径就是从 $u$ 出发走到某个点 $v$，然后从 $v$ 出发分别走向 $1$ 和 $n$，且后面两条路径没有相交。若算出 $u$ 到 $1$ 和 $n$ 两条最短路的长度之和，那么从 $u\to v$ 这段代价会被计算两次，考虑怎么去掉这个代价。设 $\operatorname{dis}(u,v)$ 表示 $u$ 到 $v$ 的最短路，$f(u)$ 表示点 $u$ 的答案；那我们令 $f(u)=\operatorname{dis}(u,1)+\operatorname{dis}(u,n)$，即开始认为 $u\to 1$  和 $u\to n$ 两条最短路没有相交。那么对于本来两条路径就无交的点，这就是答案，记这些点点集为 $S$；对于有交的点，总是可以走若干条边代表有交的段，然后走到一个属于 $S$ 的点 $v$ 上，后面没有相交的路径答案就取 $f(v)$。再转化一下，对于边 $u\to v$，假设已经确定了 $v$ 的答案，那么就有 $f(u)\gets \min(f(u),f(v)+w(u\to v))$，就是考虑把 $u\to v$ 作为 $u$ 相交路径的一条边，然后取 $v$ 的答案路径接在 $u\to v$ 后面。发现这个可以建出反图后 Dijkstra 算。我们把图变成反图，线段树优化建边，算出 $f(u)=\operatorname{dis}(u,1)+\operatorname{dis}(u,n)$，然后把所有点压进优先队列里，算出最终的 $f$ 即可。时间复杂度 $O(n\log^2n)$​。

一个细节：区间向点连边时，建一个虚点，区间向虚点连边权为 $0$ 的边，虚点再向点连有边权的边。不然会出现从 $u$ 出发时分别去了两个点但是代价算了两次的情况。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn = 2e5 + 5;
namespace Graph {
	struct Edge { int to, nxt, val; } e[maxn << 3];
	int head[maxn << 2], ecnt = 0;
	void addEdge(int u, int v, int w) {
		e[++ ecnt] = Edge { v, head[u], w };
		head[u] = ecnt;
	}
} using namespace Graph;
#define ll long long
int n, m; ll dis[maxn << 2][3]; priority_queue<pair<ll, int> >q;
namespace SegmentTree {
	#define lson l, mid, rt << 1
	#define rson mid + 1, r, rt << 1 | 1
	int N = 0;
	void build(int l, int r, int rt) {
		N = max(N, rt + n);
		if (l == r) return addEdge(l, rt + n, 0);
		int mid = (l + r) >> 1;
		build(lson), build(rson);
		addEdge((rt << 1) + n, rt + n, 0), addEdge((rt << 1 | 1) + n, rt + n, 0); 
	}
	void modify(int l, int r, int rt, int nowl, int nowr, int frm, int val) {
		if (nowl <= l && r <= nowr) return addEdge(rt + n, frm, val);
		int mid = (l + r) >> 1;
		if (nowl <= mid) modify(lson, nowl, nowr, frm, val);
		if (mid < nowr) modify(rson, nowl, nowr, frm, val);
	}
} using namespace SegmentTree;
bool vis[maxn << 2];
void Dijkstra(int id) {
	memset(vis, 0, sizeof(vis));
	while (!q.empty()) {
		int u = q.top().second; q.pop();
		if (vis[u]) continue;
		vis[u] = 1
		for (int i = head[u]; i; i = e[i].nxt) {
			int v = e[i].to, w = e[i].val;
			if (dis[v][id] > dis[u][id] + w) {
				dis[v][id] = dis[u][id] + w;
				if (!vis[v]) q.push({-dis[v][id], v});
			}
		}
	}
} const ll inf = 1e18;
int main() {
	scanf("%d %d", &n, &m), build(1, n, 1);
	for (int i = 1, c, p, L, R; i <= m; i ++)
		scanf("%d %d %d %d", &c, &p, &L, &R), addEdge(++ N, c, p), modify(1, n, 1, L, R, N, 0);
	for (int i = 1; i <= N; i ++)
		dis[i][0] = dis[i][1] = inf;
	dis[1][0] = 0, q.push({0, 1}), Dijkstra(0);
	dis[n][1] = 0, q.push({0, n}), Dijkstra(1);
	for (int i = 1; i <= N; i ++)
		q.push({-(dis[i][2] = dis[i][0] + dis[i][1]), i});
	Dijkstra(2);
	for (int i = 1; i <= n; i ++)
		printf("%lld\n", dis[i][2] >= inf ? -1ll : dis[i][2]);
	return 0;
}
```
