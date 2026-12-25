点分树，就是处理跟点分治相关的树上距离相关问题，但又需要支持修改，多次在线询问的重构树。

设想可以记录下点分治的整个过程。设已经点分治到节点 $u$，则 $u$ 在点分数上的儿子为 $u$ 的所有子树的重心。记 $u$ 在点分树上的父亲为 $fa_u$。因为 $fa_u$ 的子树大小大于 $u$ 的子树大小的两倍，所以跳父亲不超过 $\log n$ 次就可以跳到根节点。易得整个树的树高为 $\log n$，所以这允许我们在树上暴跳父亲进行操作。

在点分治中，分治到 $u$ 点时，需要减去 $u$ 的子树的双重贡献，不让经过 $u$ 的路径的两个端点都在一个子树内。在点分树的题目中，我们一般需要维护 $u$ 的子树的所有节点到 $u$ 的深度信息，和 $u$ 的子树的所有节点到 $fa_u$ 的距离信息。这样就可以去掉经过 $fa_u$ 的路径的重复贡献。注意，由于点分树完全忽略了原树的结构，所以 $fa_{fa_u}$ 到 $u$ 的距离不等于 $fa_u$ 到 $u$ 的距离加上 $fa_{fa_u}$ 到 $fa_u$ 的距离之和，不能累加！

现在看具体题目。支持一定距离范围内的修改和单点查询。由于只有折点（折点就是点分治时枚举的路径的断点）在 $u$ 的祖先的路径才对 $u$ 有影响，$u$ 也只对折点是 $u$ 的祖先的路径有影响，所以修改我们只需要修改 $u$ 的祖先节点的信息，祖先不超过 $\log n$ 个。我们可以维护一个支持区间加的树状数组，维护 $u$ 子树内到 $u$ 或 $fa_u$ 的距离为 $d$ 的点的点权的变化情况。查询同理。一次操作复杂度为 $O(\log ^2 n)$。使用树链剖分求最近公共祖先的总时间复杂度为 $O(n + m \log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 7;
int n, head[N], ver[N << 1], nxt[N << 1], tot = 1, m, siz[N];
int vis[N], dep[N], Fa[N], fa[N], son[N], top[N];
struct BIT {
	vector<int> c;
	void add(int x, int k) {
		for(; x < c.size(); x += x & -x) c[x] += k;
	}
	int ask(int x) {
		int sum = 0;
		for(; x; x -= x & -x) sum += c[x];
		return sum;
	}
}d1[N], d2[N];
void add(int u, int v) {
	ver[++ tot] = v, nxt[tot] = head[u], head[u] = tot;
}
vector<int> tmp;
void getsize(int u, int f) {
	tmp.push_back(u), siz[u] = 1;
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(v == f || vis[v]) continue;
		getsize(v, u);
		siz[u] += siz[v];
	}
}
int centre(int u) {
	tmp.clear(); getsize(u, 0);
	int r = u;
	for(auto v : tmp) if(siz[v] > siz[u] / 2 && siz[v] < siz[r]) r = v;
	return r;
}
void dfs1(int u) {
	siz[u] = 1;
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(v == Fa[u]) continue;
		Fa[v] = u; dep[v] = dep[u] + 1;
		dfs1(v); siz[u] += siz[v];
		if(siz[v] > siz[son[u]]) son[u] = v;
	}
}
void dfs2(int u, int tp) {
	top[u] = tp;
	if(son[u]) dfs2(son[u], tp);
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(v == Fa[u] || v == son[u]) continue;
		dfs2(v, v);
	}
}
int lca(int u, int v) {
	while(top[u] != top[v]) {
		if(dep[top[u]] > dep[top[v]]) u = Fa[top[u]];
		else v = Fa[top[v]];
	}
	return dep[u] > dep[v] ? v : u;
}
int dis(int u, int v) {
	return dep[u] + dep[v] - 2 * dep[lca(u, v)];
}
void dfs(int u, int f) {
	u = centre(u); fa[u] = f;
	d1[u].c.resize(tmp.size() + 10, 0);
	d2[u].c.resize(tmp.size() + 10, 0);
	vis[u] = 1;
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(vis[v]) continue;
		dfs(v, u);
	}
}
int query(int u) {
	int ans = d1[u].ask(1), k;
	for(int v = u; fa[v]; v = fa[v]) {
		k = dis(u, fa[v]);
		ans += d1[fa[v]].ask(k + 1) - d2[v].ask(k + 1);
	}
	return ans;
} 
void upd(int u, int d, int w) {
	d1[u].add(1, w), d1[u].add(d + 2, -w);
	for(int v = u; fa[v]; v = fa[v]) {
		int k = dis(u, fa[v]);
		d1[fa[v]].add(1, w), d1[fa[v]].add(max(1, d - k + 2), -w);
		d2[v].add(1, w), d2[v].add(max(1, d - k + 2), -w);
	}
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i < n; i ++) {
		int u, v; cin >> u >> v;
		add(u, v), add(v, u);
	}
	dfs1(1), dfs2(1, 1);
	dfs(1, 0);
	while(m --) {
		char op;
		int x, d, w; cin >> op >> x;
		if(op == 'M') {
			cin >> d >> w;
			upd(x, d, w);
		} else cout << query(x) << '\n';
	}
	return 0;
}
```
