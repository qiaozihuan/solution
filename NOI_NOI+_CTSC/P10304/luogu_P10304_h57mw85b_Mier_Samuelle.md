:::info[记号]{open}

- $d_u$ 表示节点 $u$ 在 DFS 树上的深度；
- $\text{path}(u,v)$ 表示 DFS 树上 $u \rightarrow v$ 的简单路径的点集；
- $\text{lca}(u,v)$ 表示 $u,v$ 在 DFS 树上的最近公共祖先。

:::

对某个点 $u$，记 $z$ 为它的某个祖先，若删除路径 $z \rightarrow u$ 上的所有边后 $1$ 仍可达 $u$，则称点 $u$ 可绕过深度 $d_z$。记 $f_u$ 为点 $u$ 可绕过的最小深度。对于询问 $(a,b)$，$1$ 不可达 $b$ 子树中的某个点 $u$，当且仅当 $\min_{v \in \text{path}(b,u)}f_v>d_a$，即路径 $b \rightarrow u$ 上没有任何点可以绕行到点 $a$ 上方。

先来考虑如何求 $f$。容易发现这是一个 dp。对于任意一条非树边 $(u,v)$，记 $z=\text{lca}(u,v)$，有转移 $\min_{x \in \text{path}(z,u)} f_x \rightarrow f_v$，对节点 $v$ 自身，有转移 $d_v \rightarrow f_v$。按拓扑序转移即可，路径上 $f$ 的最小值可倍增求。

然后考虑如何回答询问。将询问离线下来挂在 $b$ 上，维护一棵以深度为下标的权值线段树。处理节点 $u$ 时，先将所有子节点的线段树合并，然后将 $f_u$ 插入，并将 $>f_u$ 的部分全部加进 $f_u$。处理询问时查询一段后缀和即可。

复杂度 $O(n \log n+q \log n)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
#define mid ((l + r) >> 1)
using namespace std;
const int MAXN = 2e5 + 10;
vector <int> adj[MAXN], tr[MAXN];
int ord[MAXN], deg[MAXN], dep[MAXN], rt[MAXN], up[MAXN][20], mn[MAXN][20], c, n, m, q, tim;
int f[MAXN], ans[MAXN];
bool vis[MAXN];
vector <pair<int, int>> qr[MAXN];
struct Segment_tree{
	int ls[MAXN << 5], rs[MAXN << 5], sum[MAXN << 5], tot;
	void pushup(int u){
		sum[u] = sum[ls[u]] + sum[rs[u]];
		return;
	}
	void insert(int &u, int l, int r, int pos, int val){
		if (!u) u = ++tot;
		if (l == r){
			sum[u] += val;
			return;
		}
		if (pos <= mid){
			insert(ls[u], l, mid, pos, val);
		}
		else{
			insert(rs[u], mid + 1, r, pos, val);
		}
		pushup(u);
		return;
	}
	int merge(int u, int v, int l, int r){
		if (!u || !v) return u + v;
		if (l == r){
			sum[u] += sum[v];
			return u;
		}
		ls[u] = merge(ls[u], ls[v], l, mid);
		rs[u] = merge(rs[u], rs[v], mid + 1, r);
		pushup(u);
		return u;
	}
	void split(int &u, int &v, int l, int r, int val){
		if (!u){
			v = 0;
			return;
		}
		if (l > val){
			v = u;
			u = 0;
			return;
		}
		if (r <= val){
			v = 0;
			return;
		}
		v = ++tot;
		if (val <= mid){
			rs[v] = rs[u];
			rs[u] = 0;
			split(ls[u], ls[v], l, mid, val);
		}
		else{
			split(rs[u], rs[v], mid + 1, r, val);
		}
		pushup(u);
		pushup(v);
		return;
	}
	int query(int u, int l, int r, int ql, int qr){
		if (ql > qr){
			return 0;
		}
		if (ql <= l && r <= qr){
			return sum[u];
		}
		int res = 0;
		if (ql <= mid){
			res += query(ls[u], l, mid, ql, qr);
		}
		if (qr > mid){
			res += query(rs[u], mid + 1, r, ql, qr);
		}
		return res;
	}
}str;
void dfs1(int u, int p){
	dep[u] = dep[p] + 1;
	up[u][0] = p;
	for (int i = 1; i <= 19; i++){
		up[u][i] = up[up[u][i - 1]][i - 1];
	}
	vis[u] = true;
	sort(adj[u].begin(), adj[u].end());
	for (int v : adj[u]){
		if (vis[v]){
			continue;
		}
		tr[u].push_back(v);
		dfs1(v, u);
	}
	return;
}
void dfs2(int u, int p){
	for (int v : tr[u]){
		dfs2(v, u);
		rt[u] = str.merge(rt[u], rt[v], 1, n);
	}
	str.insert(rt[u], 1, n, f[u], 1);
	int nt = 0, ncnt = 0;
	str.split(rt[u], nt, 1, n, f[u]);
	ncnt = str.sum[nt];
	str.insert(rt[u], 1, n, f[u], ncnt);
	for (auto [a, i] : qr[u]){
		ans[i] = str.query(rt[u], 1, n, dep[a] + 1, n);
	}
	return;
}
int get_min(int u, int v){
	int res = 1e9;
	for (int i = 19; i >= 0; i--){
		if (dep[up[u][i]] >= dep[v]){
			res = min(res, mn[u][i]);
			u = up[u][i];
		}
	}
	return min(res, f[v]);
}
int find(int u, int v){
	if (dep[u] < dep[v]){
		swap(u, v);
	}
	for (int i = 19; i >= 0; i--){
		if (dep[up[u][i]] >= dep[v]){
			u = up[u][i];
		}
	}
	if (u == v){
		return u;
	}
	for (int i = 19; i >= 0; i--){
		if (up[u][i] != up[v][i]){
			u = up[u][i];
			v = up[v][i];
		}
	}
	return up[u][0];
}
void toposort(){
	queue <int> q;
	for (int i = 1; i <= n; i++){
		f[i] = dep[i];
		if (!deg[i]){
			q.push(i);
		}
	}
	int cur = 0;
	while (!q.empty()){
		int u = q.front();
		q.pop();
		ord[++cur] = u;
		mn[u][0] = f[u];
		for (int i = 1; i <= 19; i++){
			mn[u][i] = min(mn[u][i - 1], mn[up[u][i - 1]][i - 1]);
		}
		for (int v : adj[u]){
			deg[v]--;
			if (up[v][0] != u){
				f[v] = min(f[v], get_min(u, find(u, v)));
			}
			if (!deg[v]){
				q.push(v);
			}
		}
	}
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> c >> n >> m >> q;
	for (int i = 1; i <= m; i++){
		int u, v;
		cin >> u >> v;
		adj[u].push_back(v);
		deg[v]++;
	}
	dfs1(1, 0);
	toposort();
	for (int i = 1; i <= q; i++){
		int a, b;
		cin >> a >> b;
		qr[b].push_back({a, i});
	}
	dfs2(1, 0);
	for (int i = 1; i <= q; i++){
		cout << ans[i] << "\n";
	}
	return 0;
}
```

:::
