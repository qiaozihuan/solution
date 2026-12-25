首先这东西感觉上就强于一般二分图带权最大匹配，所以可以直接考虑费用流。

$q_u\ge q_{fa_u}$ 已经明示让你树上差分了，差分完设 $q'_u=q_u-q_{fa_u}$。考虑每一个点 $u$ 向上的边，如果其子树内选了 $c$ 个点，那么会造成 $q'_u\times \dbinom c2$ 的贡献。这个也比较经典，你建无穷条边，每条边流量均为 $1$，费用为 $0,q'_u,2q'_u,3q'_u,\cdots$ 即可。实现时不需要将边显式地建出来，只要在推流或退流的时候顺带更新一下费用就好了。

上个原始对偶，只需要跑 $K$ 次 dijkstra，时间复杂度 $\mathcal{O}(nmK\log(nm))$。

:::info[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 3e4 + 10;
const int MAXM = 4e4 + 10;

const ll inf = 0x3f3f3f3f3f3f3f3fll;

struct edge {
	int v, nxt, c, d; ll w;
	edge(int v = 0, int nxt = 0, int c = 0, int d = 0, ll w = 0) : v(v), nxt(nxt), c(c), d(d), w(w) {}
} e[MAXM << 1]; int head[MAXN], tot = 1;

inline 
void add(int u, int v, int c, ll w) {
	e[++tot] = edge(v, head[u], c, w, 0), head[u] = tot;
	e[++tot] = edge(u, head[v], 0, w, w), head[v] = tot;
}

struct node {
	int u; ll d;
	node(int u = 0, ll d = 0) : u(u), d(d) {}
	bool operator < (const node &rhs) const { return d > rhs.d; }
};

ll dis[MAXN], h[MAXN]; bool vis[MAXN]; int pre[MAXN];

inline 
void dij(int S, int T) {
	memset(dis, 0x3f, sizeof dis);
	memset(vis, 0, sizeof vis);
	memset(pre, 0, sizeof pre);
	priority_queue<node> q; q.emplace(S, dis[S] = 0);
	for (; !q.empty(); ) {
		int u = q.top().u; q.pop();
		if (u == T) break;
		if (vis[u]) continue; vis[u] = 1;
		for (int i = head[u]; i; i = e[i].nxt) {
			int v = e[i].v, c = e[i].c;
			ll w = e[i].w + h[u] - h[v];
			if (c && dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w, pre[v] = i;
				q.emplace(v, dis[v]);
			}
		}
	}
	for (int i = 0; i <= S; i++) if (vis[i]) h[i] += dis[i];
}

int n, m, W, H, K, fa[MAXN], q[MAXN];

int main() {
	scanf("%d%d%d%d%d", &n, &m, &W, &H, &K); int S = W + H + n * m + 1, T = 0;
	for (int i = 1; i <= W + H; i++) scanf("%d", &fa[i]);
	for (int i = 1; i <= W; i++) scanf("%d", &q[i]);
	for (int i = 1; i <= W; i++) add(i, fa[i], K, q[i] - q[fa[i]]);
	for (int i = W + 1; i <= W + H; i++) add(i, fa[i], 1, 0);
	for (int i = W + 1; i <= W + H; i++) {
		int l; scanf("%d", &l);
		for (int d, t; l--; ) {
			scanf("%d%d", &d, &t);
			add(W + H + (d - 1) * m + t, i, 1, 0);
		}
	}
	for (int i = 1; i <= n * m; i++) add(S, W + H + i, 1, 0);
	ll ans = 0;
	for (; K--; ) {
		dij(S, T); if (!pre[T]) return puts("-1"), 0;
		for (int u = T; u != S; ) {
			int i = pre[u]; ans += e[i].w;
			e[i].w += e[i].d, e[i ^ 1].w -= e[i].d;
			--e[i].c, ++e[i ^ 1].c, u = e[i ^ 1].v;
		}
	}
	printf("%lld", ans);
}
```
:::
