### Description

ROI 国有 $n$ 个城市，以及 $m$ 条铁路，每条铁路都是**单向**运行的，第 $i$ 条铁路依次经过 $v_{i,1},v_{i,2},\dots,v_{i,l_i+1}$ 号城市并停靠，其中 $v_{i,j} \to v_{i,j+1}$ 的铁路长度是 $t_{i,j}$。

你需要找到一条从 $1$ 号城市到 $n$ 号城市的路径，这条路径需要满足其总长度最小，并且在此条件上路径上相邻两个**换乘点**距离的平方和最大。

### Solution

首先容易想到把最短路图建出来，然后拓扑排序。

和一般的 DAG 上的 dp 不同，这里只要求 DAG 上的偏序关系。

然后 $dp_i=dp_j+(d_i-d_j)^2$，要满足两个条件：

1. $j$ 在 $i$ 之前（拓扑）
2. $j$ 和 $i$ 在**同一条铁路上**

建最短路图会删掉一些边，会把原来的铁路分成几段，这个**在同一条铁路**指的是删边后在同一段。

这里就可以 $O(n^2)$ 做了，优化可以给每个**新铁路**开一个李超线段树。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

const int MAXN = 2e6, MAXM = 2e6, inf = 1e18;
int n, m;
vector<pair<int, int> > G[MAXN + 5];
vector<pair<int, int> > T[MAXN + 5];

struct node {
	int u, d;
	friend bool operator <(node a, node b) {
		return a.d > b.d;
	}
} ;
bool vis[MAXN + 5];
int dist[MAXN + 5];
void Dijkstra(int s) {
	memset(dist, 0x3f3f3f3f, sizeof(dist));
	dist[s] = 0;
	priority_queue<node> q; q.push({s, 0});
	while (!q.empty()) {
		int u = q.top().u; q.pop();
		if (vis[u]) continue; vis[u] = 1;
		for (auto e : G[u]) {
			int v = e.first, w = e.second;
			if (dist[v] > dist[u] + w) {
				dist[v] = dist[u] + w;
				q.push({v, dist[v]});
			}
		}
	}
	return ;
}
bool ex[MAXM + 5];
struct edge {
	int u, v, w;
} E[MAXM + 5], E2[MAXM + 5];
int M, MM;
int L[MAXN + 5], R[MAXN + 5], id[MAXM + 5];

int in[MAXN + 5];
int ord[MAXN + 5];



namespace fhz {
	int root[MAXN + 5];
	struct line {
		int k, b;
		line(){k = 0, b = -inf;}
		line(int kk, int bb){k = kk, b = bb;}
	} Line[MAXM + 5];
	int lineCnt, nodeCnt, lc[MAXN + 5], rc[MAXN + 5], val[MAXN + 5];
	int newLine(int k, int b) {
		Line[++ lineCnt] = {k, b};
		return lineCnt;
	}
	int calc(int i, int x) {
		return Line[i].k * x + Line[i].b;
	}
	void insert(int &id, int l, int r, int x) {
		if (x == 0) return ;
		if (id == 0) {
			id = ++ nodeCnt;
			val[id] = x;
			return ;
		}
		int mid = (l + r) >> 1;
		if (calc(x, mid) > calc(val[id], mid)) swap(x, val[id]);
		if (l == r) return ;

		if (calc(x, l) > calc(val[id], l)) insert(lc[id], l, mid, x);
		if (calc(x, r) > calc(val[id], r)) insert(rc[id], mid + 1, r, x);
		return ;
	}
	int query(int id, int l, int r, int x) {
		if (id == 0) return -inf;
		if (l == r) return calc(val[id], x);
		int mid = (l + r) >> 1, res = calc(val[id], x);
		if (x <= mid) res = max(res, query(lc[id], l, mid, x));
		else res = max(res, query(rc[id], mid + 1, r, x));
		return res;
	}
}
int dp[MAXN + 5];
vector<int> vec[MAXN + 5];
signed main() {
	scanf("%lld%lld", &n, &m);
	for (int i = 1; i <= m; i ++) {
		int s, u; scanf("%lld%lld", &s, &u);
		L[i] = M + 1;
		for (int j = 1; j <= s; j ++) {
			int w, v; scanf("%lld%lld", &w, &v);
			G[u].push_back({v, w});
			E[++ M] = {u, v, w};
			u = v;
		}
		R[i] = M;
	}
	Dijkstra(1);
	for (int i = 1; i <= M; i ++) {
		int u = E[i].u, v = E[i].v, w = E[i].w;
		if (dist[u] + w == dist[v]) {
			ex[i] = 1;
			T[u].push_back({v, w});
			in[v] ++;
		}
	}
	for (int i = 1; i <= m; i ++) {
		for (int j = L[i]; j <= R[i]; j ++) {
			if (ex[j]) {
				if (j != L[i] && ex[j - 1]) id[j] = id[j - 1];
				else id[j] = ++ MM;
			}
		}
	}
	int ccc = 0;
	for (int i = 1; i <= M; i ++) {
		if (ex[i]) {
			vec[E[i].u].push_back(id[i]);
			vec[E[i].v].push_back(id[i]);
			ccc += 2;
		}
	}
	for (int i = 1; i <= n; i ++) {
		sort(vec[i].begin(), vec[i].end());
		vec[i].erase(unique(vec[i].begin(), vec[i].end()), vec[i].end());
	}

	queue<int> q; 
	for (int i = 1; i <= n; i ++) {
		if (!in[i]) q.push(i);
	}
	int OO = 0;
	while (!q.empty()) {
		int u = q.front(); q.pop();
		ord[++ OO] = u;
		for (auto e : T[u]) {
			int v = e.first;
			if (!(-- in[v])) q.push(v);
		}
	}



	for (int i = 1; i <= n; i ++) {
		int u = ord[i];
		for (int j : vec[u]) {
			dp[u] = max(dp[u], fhz::query(fhz::root[j], 0, dist[n], dist[u]) + dist[u] * dist[u]);
		}
		for (int j : vec[u]) {
			fhz::insert(fhz::root[j], 0, dist[n], fhz::newLine(-2 * dist[u], dp[u] + dist[u] * dist[u]));
		}
	}
	cout<<dist[n]<<' '<<dp[n];
	return 0;
}
```
