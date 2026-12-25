由于最短路唯一，把松弛过的边都拿出来就构成了一棵树，即最短路树。这题我们就建立一棵以 $1$ 为根的最短路树即可。

如果封住 $i$ 点的最后一条边，其实就是禁止走 $(fa_i,i)$ 的边，于是新的最短路就是从 $1$ 到 $x$ 再到 $y$ 再到 $i$，其中 $x$ 不在 $i$ 子树中，而 $y$ 在 $i$ 的子树中。

发现非树边是关键的。枚举非树边 $(u,v,w)$，则贡献即为 $dis_u+dis_v+w$，对 $u$ 到 $v$ 的路径做一个区间最值操作，当然 $\operatorname{lca}(u,v)$ 不行，因为这个点是断向根的边，而不是向儿子的边。

所以我们可以抽象一个做法了：先跑 Dijkstra 建立最短路树，然后树剖，接着实现一个标记永久化的线段树，支持区间取 $\min$，单点查询，单点修改。复杂度 $O(n \log^2 n)$。

然而这个做法最 NB 的地方来了。本蒟蒻线段树写挂于是打了个暴力，结果直接通过了，于是发了个[工单](https://www.luogu.com.cn/ticket/FHUU864255)，然而 [Gold14526](https://www.luogu.com.cn/user/345930) 大佬说暴力复杂度是正确的！下面复述一遍复杂度证明：

对于一条非树边 $(u,v,w)$，$u,v$ 之间树上路径的长度不超过 $w$，不然这个树肯定不能是最短路树，因而 $u,v$ 链的边数不超过 $w$，于是总复杂度是 $O(mV)$，$V$ 为边权的值域，可以 AC，甚至连树剖都不用打暴力跳即可。按这个做法这题应该降蓝了（

```cpp
const int N = 1e5 + 5;
int tot = 1, head[N];
struct Edge {
	int next, from, to, dis;
} edge[N << 2];
inline void add_edge(int u, int v, int w) {
	edge[++tot].next = head[u], edge[tot].from = u, edge[tot].to = v, edge[tot].dis = w, head[u] = tot;
}
bool ontree[N << 2];

int dis[N];
struct node {
	int to, dis;
	node() : to(0), dis(0) {}
	node(int v, int w) : to(v), dis(w) {}
	bool operator< (const node& a) const {return a.dis < dis;}
};

void dijkstra(int s) {
	priority_queue<node> q;
	memset(dis, 0x3f, sizeof(dis));
	dis[s] = 0, q.emplace(s, 0);
	stack<int> st;
	while (!q.empty()) {
		int u = q.top().to; long long d = q.top().dis; q.pop();
		if (dis[u] != d) continue;
		st.emplace(u);
		for (int j = head[u]; j != 0; j = edge[j].next) {
			int v = edge[j].to; long long w = edge[j].dis;
			if (dis[v] > dis[u] + w) {	
				dis[v] = dis[u] + w;
				q.emplace(v, dis[v]);
			} 
		}
	}
	while (!st.empty()) {
		int u = st.top(); st.pop();
		for (int j = head[u]; j != 0; j = edge[j].next) {
			int v = edge[j].to; long long w = edge[j].dis;
			if (dis[v] == dis[u] + w) ontree[j] = ontree[j ^ 1] = true;
		}
	}
}

int dep[N], sz[N], fa[N], son[N], top[N], cnt, dfn[N];
void dfs1(int u, int f) {
	sz[u] = 1, fa[u] = f;
	for (int j = head[u]; j != 0; j = edge[j].next) {
		if (!ontree[j]) continue;
		int v = edge[j].to;
		if (v == f) continue;
		dep[v] = dep[u] + 1, dfs1(v, u), sz[u] += sz[v];
		if (sz[v] > sz[son[u]]) son[u] = v;
	}
}
void dfs2(int u, int t) {
	dfn[u] = ++cnt, top[u] = t;
	if (son[u]) dfs2(son[u], t);
	for (int j = head[u]; j != 0; j = edge[j].next) {
		if (!ontree[j]) continue;
		int v = edge[j].to;
		if (v != fa[u] && v != son[u]) dfs2(v, v);
	}
}

int lca(int u, int v) {
	while (top[u] != top[v]) {
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		u = fa[top[u]];
	}
	return dep[u] < dep[v] ? u : v;
}

struct segtree {
#define ls (rt << 1)
#define rs (rt << 1 | 1)
	int a[N];
	void build() {memset(a, 0x3f, sizeof(a));}
	void update(int l, int r, int c) {
		//debug(l), debug(r), debug(c);
		for (int i = l; i <= r; i++) a[i] = min(a[i], c);
	}
	void change(int x, int c) {a[x] = c;}
	long long query(int i) {return a[i];}
} sgt;

int n, m, u, v, w;
void change(int u, int v, int c) {
	while (top[u] != top[v]) {
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		sgt.update(dfn[top[u]], dfn[u], c);
		u = fa[top[u]];
	}
	if (dfn[u] > dfn[v]) swap(u, v);
	sgt.update(dfn[u], dfn[v], c);
}

void _main() {
	cin >> n >> m;
	for (int i = 1; i <= m; i++) {
		cin >> u >> v >> w;
		add_edge(u, v, w), add_edge(v, u, w);
	}
	dijkstra(1); 
	dfs1(1, -1), dfs2(1, 1);
	sgt.build();
	for (int j = 2; j <= tot; j++) {
		int u = edge[j].from, v = edge[j].to, w = edge[j].dis;
		if (ontree[j]) continue;
		int f = lca(u, v), x = sgt.query(dfn[f]);
		change(u, v, dis[u] + dis[v] + w);
		sgt.change(dfn[f], x);
	} 
	for (int i = 2; i <= n; i++) {
		int x = sgt.query(dfn[i]) - dis[i];
		cout << (x > 1e9 ? -1 : x) << '\n';
	}
}
```
