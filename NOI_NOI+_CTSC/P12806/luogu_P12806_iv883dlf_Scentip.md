首先我们有一个对于简单连通平面图的结论：总存在一个点的度数不超过 $5$。于是我们可以给每条无向边赋方向。类似拓扑排序地，每次选择一个度数不超过 $5$ 的点加入队列，不断扩展，同时记录删除掉的点。每次从队列中取出点就标记删除。令 $u$ 为取出的点，相邻点有 $v$，那么让它的相邻边的方向全部加上方向从 $u\to v$。引入一个转化：将点的分离时间转化成边的断裂时间，具体怎么做可以看后面。令 $d_{u,v}=\sqrt{(x_u-x_v)^2+(y_u-y_v)^2}$，显然对于第 $i$ 条边，最大承受高度差为 $\lfloor\sqrt{l_i^2-{d_{u,v}}^2}\rfloor$。令最大承受高度差为 $r_i$。若边不断裂，需满足 $|z_u-z_v|\le r_i$，转化一下变成 $z_v-z_u\le r_i$ 或 $z_u-z_v\le r_i$，即 $z_u-r_i\le z_v \le z_u+r_i$。则我们可以对于每条边 $u\to v$，我们可以对于 $v$ 点建立两个集合 $L$ 和 $R$，$L$ 中存储的是 $z_u-r_i$，$R$ 中存储的是 $z_u+r_i$。然后每次将断裂的边给去掉，明确记录断裂时间戳。最后根据每个边的时间戳降序排序，建立最大生成树。假设本次询问到 $u, v$，那么答案显然是 $u$ 到 $v$ 的树上简单路径长度的最小值。这个可以画图理解一下。用倍增求 LCA 随便求一下就行了。注意 set 维护的时候当 $L$ 删除元素时 $R$ 中对应的也要删除。删除 $R$ 时同理。细节较多，代码较长。

```c++
#include <bits/stdc++.h>
#define ll long long
#define fi first
#define se second
using namespace std;
const int N = 5e5+5, M = 3*N, K = 25, INF = 1e9;
int Q, n, m, k, qry, deg[N], eu[M], ev[M], dep[N],
	ew[M], timer[M], fa[N], rk[N], st[N][K], anc[N][K];
ll r[3*N], px[N], py[N], pz[N];
struct E {int u, v, w, ti;} e[M];
struct edge {
	int v, w, id;
}; vector<edge> G[N];
struct Tedge {
	int v, w;
}; vector<Tedge> T[N];
vector<int> O[N];
queue<int> q;
bool del[N], use[M];
set<pair<pair<ll, int>, int>> L[N], R[N];
ll S(ll x) {return x*x;}
bool cmp(E l, E r) {return l.ti > r.ti;}
int LCA(int x, int y, int res) {
	if(dep[x]<dep[y]) swap(x, y);
	for(int i=20; i>=0; i--)
		if(dep[anc[x][i]]>=dep[y])
			res = min(res, st[x][i]), x = anc[x][i];
	if(x==y) return res;
	for(int i=20; i>=0; i--)
		if(anc[x][i]!=anc[y][i])
			res = min(res, min(st[x][i], st[y][i])),
			x = anc[x][i], y = anc[y][i];
	return min(res, min(st[x][0], st[y][0]));
} void dfs(int u, int fa, int w) {
	dep[u] = dep[fa]+1, st[u][0] = w, anc[u][0] = fa;
	for(int i=0; i<T[u].size(); i++) {
		int v = T[u][i].v, w = T[u][i].w;
		if(v!=fa) dfs(v, u, w);
	}
} int Find(int root) {
	if(fa[root]==root) return root;
	return fa[root] = Find(fa[root]);
} void merge(int x, int y) {
	int r = Find(x), s = Find(y);
	if(r==s) return ;
	if(rk[r]>rk[s]) fa[s] = r;
	else if(rk[r]<rk[s]) fa[r] = s;
	else fa[r] = s, rk[s]++;
} void Kruscal(int tot) {
	for(int u=1; u<=n; u++) for(int id:O[u])
		e[++tot] = {u, (u==eu[id]?ev[id]:eu[id]), ew[id], timer[id]};
	sort(e+1, e+tot+1, cmp);
	for(int i=1; i<=tot; i++) use[i] = 0;
	for(int i=1; i<=tot; i++)
		if(Find(e[i].u)!=Find(e[i].v))
			merge(e[i].u, e[i].v), use[i] = 1;
	for(int i=1; i<=tot; i++) if(use[i])
		T[e[i].u].push_back({e[i].v, e[i].ti}),
		T[e[i].v].push_back({e[i].u, e[i].ti});
} void add(int u, int v, int w, int id) {
	G[u].push_back({v, w, id}), deg[u]++;
} void solve() {
	cin >> n; while(!q.empty()) q.pop();
	for(int i=1; i<=n; i++) {
		cin >> px[i] >> py[i],
		pz[i] = deg[i] = del[i] = 0,
		G[i].clear(), O[i].clear(),
		L[i].clear(), R[i].clear(), T[i].clear(),
		fa[i] = i, rk[i] = 1;
	} cin >> m;
	for(int i=1, u, v, l; i<=m; i++) {
		cin >> u >> v >> l;
		eu[i] = u, ev[i] = v, ew[i] = l, timer[i] = INF;
		ll d = S(l)-S(px[u]-px[v])-S(py[u]-py[v]);
		r[i] = sqrtl(d);
		while(S(r[i]+1)<=d) r[i]++;
		while(S(r[i])>d) r[i]--;
		add(u, v, l, i), add(v, u, l, i);
	} for(int i=1; i<=n; i++)
		if(deg[i]<=5) q.push(i);
	while(!q.empty()) {
		int u = q.front(); q.pop();
		if(del[u]) continue; del[u] = 1;
		for(int i=0; i<G[u].size(); i++) {
			int v = G[u][i].v, w = G[u][i].w, id = G[u][i].id;
			if(del[v]) continue;
			if(eu[id]!=u) swap(eu[id], ev[id]);
			O[u].push_back(G[u][i].id);
			if((--deg[v])<=5) q.push(v);
		}
	} for(int i=1; i<=m; i++) {
		L[ev[i]].insert({{pz[eu[i]]-r[i], eu[i]}, i});
		R[ev[i]].insert({{pz[eu[i]]+r[i], eu[i]}, i});
	} cin >> k;
	for(int i=1, v, h; i<=k; i++) {
		cin >> v >> h, pz[v] += h;
		while(!R[v].empty()&&R[v].begin()->fi.fi<pz[v]) {
			int id = R[v].begin()->se;
			timer[id] = i, R[v].erase(R[v].begin());
			L[v].erase({{pz[eu[id]]-r[id], eu[id]}, id});
		} auto it = L[v].upper_bound({{pz[v], INF}, INF});
		while(it!=L[v].end()) {
			int id = it->se; it = L[v].erase(it);
			timer[id] = i, R[v].erase({{pz[eu[id]]+r[id], eu[id]}, id}); 
		} for(int id : O[v]) if(timer[id]==INF) {
			L[ev[id]].erase({{pz[v]-h-r[id], v}, id}),
			R[ev[id]].erase({{pz[v]-h+r[id], v}, id});
			if(pz[ev[id]]<pz[v]-r[id]||pz[ev[id]]>pz[v]+r[id]) timer[id] = i;
			else L[ev[id]].insert({{pz[v]-r[id], v}, id}),
				R[ev[id]].insert({{pz[v]+r[id], v}, id});
		}
	} Kruscal(0), dep[0] = -1, dfs(1, 0, 0);
	for(int j=0; j<=20; j++) st[0][j] = INF;
	for(int j=1; j<=20; j++)
		for(int i=1; i<=n; i++)
			st[i][j] = min(st[i][j-1], st[anc[i][j-1]][j-1]),
			anc[i][j] = anc[anc[i][j-1]][j-1];
	cin >> qry; int qu, qv;
	while(qry--) {
		cin >> qu >> qv;
		int res = LCA(qu, qv, INF);
		cout << (res==INF?-1:res) << '\n';
	}
} int main() {
	ios::sync_with_stdio(0); cin.tie(0), cout.tie(0);
	cin >> Q;
	while(Q--) solve();
	return 0;
}
```
