考虑先每小时都吃饭，再改睡觉。

发现一个点可以贡献 $k$ 个限制，因此直接把所有的限制先拆个点限制一下再串成一串。

然后直接用每个点连向前面最远的限制，费用为睡觉和吃饭的差值，形成一个闭环就完事了。

跑无源汇上下界最大费用可行流。

但是我们发现这玩意好像出正环了，于是再套上一个上下界就行了。

```cpp
# include <cstdio>
# include <cstring>
# include <utility>
# include <algorithm>

# define int long long

constexpr int MAXN = 2e3 + 5, MAXM = 1e6 + 5, INF = 0x3f3f3f3f3f3f3f3f;

int n, k, A, B;

int s = 0, t = MAXN;

int head[MAXN << 1], cur[MAXN << 1], numE = 1;

struct Edge {
	int nxt, to, cap, val;
	
	Edge() {}
	Edge(int N, int T, int C, int V) {
		nxt = N, to = T, cap = C, val = V;
	}
} edge[MAXM << 1];

void addE2(int x, int y, int C, int V) {
	edge[++numE] = Edge(head[x], y, C, V), head[x] = numE;
	edge[++numE] = Edge(head[y], x, 0, -V), head[y] = numE;
}

int que[MAXN << 1], *tl, *hd;

int dis[MAXN << 1];

bool vis[MAXN << 1];

bool spfa() {
	hd = tl = que;
	memcpy(cur, head, sizeof cur);
	memset(vis, false, sizeof vis);
	for (int i = 0; i < MAXN << 1; ++i) dis[i] = -INF;
	*tl ++ = s, dis[s] = 0, vis[s] = true;
	while (hd != tl) {
		int u = *hd ++; if (hd - que > MAXN) hd = que;
		vis[u] = false;
		for (int i = head[u]; i; i = edge[i].nxt) {
			int k = edge[i].to;
			if (dis[k] < dis[u] + edge[i].val && edge[i].cap) {
				dis[k] = dis[u] + edge[i].val;
				if (!vis[k]) {
					*tl ++ = k; if (tl - que > MAXN) tl = que;
					vis[k] = true;
				}
			}
		}
	}
	return dis[t] != -INF;
}

int cost;

int dfs(int u, int flw) {
	if (u == t) return flw;
	int tot = 0; vis[u] = true;
	for (int& i = cur[u]; i; i = edge[i].nxt) {
		int k = edge[i].to;
		if (dis[k] == dis[u] + edge[i].val && edge[i].cap && !vis[k]) {
			int add = dfs(k, std::min(flw, edge[i].cap));
			if (!add) dis[k] = -INF;
			edge[i].cap -= add, edge[i ^ 1].cap += add;
			flw -= add, tot += add, cost += add * edge[i].val;
			if (!flw) break;
		}
	}
	return vis[u] = false, tot;
}

void dinic() {
	while (spfa()) {
		memset(vis, false, sizeof vis);
		while (dfs(s, INF));
	}	
}

int a[MAXN << 1], b[MAXN << 1];

int deg[MAXN << 1], Deg[MAXN << 1];

signed main() {
	
	std::vector<std::pair<int, int> > ans;
	scanf("%lld %lld %lld %lld", &n, &k, &A, &B);
	for (int i = 1; i <= n; ++i) scanf("%lld", &a[i]), cost += a[i];
	for (int i = 1; i <= n; ++i) scanf("%lld", &b[i]);
	for (int i = 1; i <= n; ++i) {
		if (i < n) addE2(i + n, i + 1, INF, 0);
		if (i + k - 1 <= n) {
			deg[i + n] += B, deg[i] -= B;
			addE2(i, i + n, k - A - B, 0);
		}
		else addE2(i, i + n, INF, 0);
		if (b[i] > a[i]) {
			cost += b[i] - a[i];
			addE2(std::max(1LL, i - k + 1), i + n, 1, a[i] - b[i]), ans.emplace_back(numE, 0);
			++Deg[std::max(1LL, i - k + 1)], --Deg[i + n];
		}
		else addE2(i + n, std::max(1LL, i - k + 1), 1, b[i] - a[i]), ans.emplace_back(numE, 1);
	}
	for (int i = 1; i <= 2 * n; ++i) {
		if (deg[i] > 0) addE2(s, i, deg[i], 0);
		if (deg[i] < 0) addE2(i, t, -deg[i], 0);
	}
	std::vector<int> vec;
	addE2(t, s, INF, 0); vec.push_back(numE);
	s = MAXN + 1, t = MAXN + 2;
	for (int i = 0; i <= 2 * n + 1; ++i) {
		if (i == 2 * n + 1) i = MAXN;
		if (Deg[i] > 0) addE2(s, i, Deg[i], 0), vec.push_back(numE);
		if (Deg[i] < 0) addE2(i, t, -Deg[i], 0), vec.push_back(numE);
	}
	dinic();
	s = 0, t = MAXN;
	for (int k : vec) edge[k].cap = edge[k ^ 1].cap = 0;
	dinic();
	printf("%lld\n", cost);
	for (auto k : ans) putchar(edge[k.first].cap ^ k.second ? 'S' : 'E'); putchar('\n');
	
	return 0;
}
```
