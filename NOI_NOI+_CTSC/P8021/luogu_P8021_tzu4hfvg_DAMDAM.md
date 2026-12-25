一眼费用流（二分图最大权匹配）。

强盗看成左部，抢劫时间看成右部，对应抢走的钱看成（负）边权从源点连向强盗流量上限 $1$ 的边，强盗向每个对应抢劫时间点连流量上限为 $1$ 边权为 $0$ 的边，最后每个抢劫时间点向汇点连流量上限为 $1$ 边权为 $0$ 的边。然后跑最大费用最大流即可。

额额太棒了。

仔细想想这个建图是【数据已删除】的 $\Theta(nV)$ 的（$V$ 为时间值域）。我怒了。

考虑 DS 优化建图。用线段树优化建图，具体地说我们建一棵入树，使得我们可以快速从点向区间连边。

建树：我们每个非叶子节点向其儿子连流量上限 $\infin$，边权 $0$ 的边，叶子节点代表每个抢劫事件点，还要向汇点连流量上限 $1$，边权 $0$ 的边。

点向区间连边：拆分为区间后直接连边即可。

这样建树后边的瓶颈转在点向区间连边上，为 $\Theta(n\log V)$。

然后稍微写一下这道题就过了。

```cpp
#include <algorithm>
#include <bitset>
#include <cstdio>
#include <cstring>
#include <ext/pb_ds/priority_queue.hpp>
#include <queue>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
const int maxV = 5e3 + 5, maxn = 4 * maxV, maxm = 17 * maxV;
const ll inf = 0x3f3f3f3f3f3f3f3f;
struct Vertex {
	int num;
	ll dis;
	bool operator<(const Vertex &b) const & {
		return dis > b.dis;
	}
};

struct Edge {
	int to;
	ll dis, flow;
	int next;
} edge[maxm << 1];

int head[maxn];
void insert(const int &u, const int &v, const ll &w, const ll &c) {
	static int len = 1;
	edge[++len] = {v, w, c, head[u]}, head[u] = len;
}

void emplace(const int &u, const int &v, const ll &w, const ll &c) {
	insert(u, v, w, c), insert(v, u, -w, 0);
}

int s, t, cur[maxn];
ll w[maxn], dis[maxn], reply;
bitset<maxn> vis;
queue<int> q;
void Bellman_Ford() {
	q.push(s), memset(w, 63, sizeof w), w[s] = 0, vis[s] = 1;
	for (int u, v; !q.empty(); ) {
		u = q.front(), q.pop(), vis[u] = 0;
		for (int i = head[u]; i; i = edge[i].next)
			if (edge[i].flow && w[v = edge[i].to] > w[u] + edge[i].dis)	
				w[v] = w[u] + edge[i].dis, vis[v] || (q.push(v), vis[v] = 1);
	}
}

__gnu_pbds::priority_queue<Vertex> h;
bool Dijkstra() {
	memset(dis, 63, sizeof dis), h.push({s, dis[s] = 0});
	ll d;
	for (int u, v; !h.empty(); ) {
		u = h.top().num, h.pop();
		if (vis[u]) continue;
		vis[u] = 1;
		for (int i = head[u]; i; i = edge[i].next) {
			v = edge[i].to;
			if (edge[i].flow && dis[v] > (d = dis[u] + edge[i].dis + w[u] - w[v]))
				h.push({v, dis[v] = d});
		}
	}
	return dis[t] != inf;
}

ll Dfs(const int &u, const ll &flow) {
	if (u == t || !flow) return flow;
	ll ans = 0, d;
	vis[u] = 1;
	for (int &i = cur[u], v; i; i = edge[i].next) {
		v = edge[i].to;
		if (!vis[v] && dis[v] == dis[u] + edge[i].dis + w[u] - w[v] && (d = Dfs(v, min(flow - ans, edge[i].flow)))) {
			edge[i].flow -= d, edge[i ^ 1].flow += d, reply += d * edge[i].dis;
			if ((ans += d) == flow) break;
		}
	}
	return vis[u] = 0, ans;
}

void init() { for (int i = 0; i < maxn; ++i) w[i] += dis[i]; }

ll Dinic() {
	ll flow = reply = 0;
	for (Bellman_Ford(); Dijkstra(); vis.reset(), memcpy(cur, head, sizeof cur), flow += Dfs(s, inf), init()) ;
	return flow;
}

int n, len, ls[maxV << 1], rs[maxV << 1], rtIn;
void Build(const int &l = 1, const int &r = 5e3, int &p = rtIn) {
	p || (p = ++len);
	if (l == r) return emplace(p, t, 0, 1);
	int mid = l + ((r - l) >> 1);
	Build(l, mid, ls[p]), Build(mid + 1, r, rs[p]);
	emplace(p, ls[p], 0, inf), emplace(p, rs[p], 0, inf);
}

void PointToRange(const int &l, const int &r, const int &u, const ll &w, const ll &c, const int &s = 1, const int &t = 5e3, const int &p = rtIn) {
	if (l <= s && t <= r) return emplace(u, p, w, c);
	int mid = s + ((t - s) >> 1);
	if (l <= mid) PointToRange(l, r, u, w, c, s, mid, ls[p]);
	if (r > mid) PointToRange(l, r, u, w, c, mid + 1, t, rs[p]);
}

int main() {
	scanf("%d", &n), s = ++len, t = ++len, Build();
	for (int a, b, c, u; n; --n) u = ++len, scanf("%d%d%d", &a, &b, &c), emplace(s, u, -c, 1), PointToRange(a, b - 1, u, 0, 1);
	Dinic(), printf("%lld", -reply);
	return 0;
}
```
