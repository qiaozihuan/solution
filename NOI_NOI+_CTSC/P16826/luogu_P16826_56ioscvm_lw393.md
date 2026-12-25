在线 $O(n\log n)$ 做法。

首先我们会发现直径是单调的，它只会变大。我们考虑动态维护直径端点。

我们猜测，对于一次修改 $(u,v)$，如果直径变化，它一定过 $v$。对于证明，我们会知道，只有直径中点改变后，直径才会增大。此时依旧过原直径中点。

在后续图中求两点距离，我们会意外的发现非常好求。

假设一个点 $u_i$，原父亲为 $v_i$，现在父亲为 $p_i$，我们会知道 $dis'(u_i,u_j) = dis(u_i,p_i)+dis(p_i,p_j)+dis(p_j,u_j)$，$dis'$ 表示新图两点距离。这个计算方式画图后不难得出。

所以我们要求所有点的 $p_i$。当然，在一开始的时候是个例外，此时上式不成立，只有这个点成为某一个叶子时才成立。所以一开始的时候每个点的 $p_i = i$。

然后对于 $(u,v)$ 的修改，显然是拿这条路径剖出来，将 $v$ 的外子树中的节点全部接到 $v$ 上，此时这个外子树中的 $p_x$ 全部都更新为 $v$。

这个时候我们想着直径的一种求法：找一个点延伸出去的两条链。

我们就在合并上来的时候对于这两条链做一次统计，最终发现可以更换直径时，直接更换。

那么如何保证时间复杂度正确？

我们发现 $p_i$ 与并查集结构相似，所以我们直接跑掉 $p_i \not= i$ 的所有点，这些点是已经成为叶子的，不做考虑。

然后对于这样一张剩余图，我们在剩余图中跑 BFS 统计节点，更新即可。注意删去无用节点，包括 $v$，此时它只能被访问到 $path(u,v)$ 最接近 $v$ 的节点，而其余点均失效。

时间复杂度做到 $O(n+q\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5;
vector<pair<int, int> > G[N];
vector<int> G_[N];
int dep[N], dis[N], father[N][20];
void dfs(int u, int fa) {
	dep[u] = dep[fa] + 1;
	father[u][0] = fa;
	for(int i = 1; i < 20; i++)
		father[u][i] = father[father[u][i - 1]][i - 1];
	for(auto [v, l] : G[u]) {
		if(v == fa) continue;
		dis[v] = dis[u] + l; dfs(v, u);
	}
}
int lca(int x, int y) {
	if(dep[x] < dep[y]) swap(x, y);
	for(int i = 19; i >= 0; i--)
		if(dep[father[x][i]] >= dep[y])
			x = father[x][i];
	if(x == y) return x;
	for(int i = 19; i >= 0; i--)
		if(father[x][i] != father[y][i])
			x = father[x][i], y = father[y][i];
	return father[x][0];
}
int dist(int x, int y) {
	int L = lca(x, y);
	return dis[x] + dis[y] - 2 * dis[L];
}
int fa[N];
int find(int x) { if(x == fa[x]) return x; return fa[x] = find(fa[x]); }
int maxd, maxid;
void dfs2(int u, int fa, int d) {
	if(d > maxd) maxd = d, maxid = u;
	for(auto [v, l] : G[u]) {
		if(v == fa) continue;
		dfs2(v, u, d + l);
	}
}
pair<int, int> max1[N], max2[N];
void upd(int x, int y, int d) {
	if(y == max1[x].second || y == max2[x].second) return;
	if(d > max1[x].first) max2[x] = max1[x], max1[x] = {d, y};
	else if(d > max2[x].first) max2[x] = {d, y};
}
int get_nxt(int u, int v) {
	if(v != lca(u, v)) return father[v][0];
	int cur = u;
	for(int i = 19; i >= 0; i--)
		if(dep[father[cur][i]] > dep[v])
			cur = father[cur][i];
	return cur;
}
void solve() {
	int n; cin >> n;
	for(int i = 1; i < n; i++) {
		int u, v, l; cin >> u >> v >> l;
		G[u].push_back({v, l}), G[v].push_back({u, l});
	} dfs(1, 0);
	int L, R; maxd = -1; dfs2(1, 0, 0); L = maxid; maxd = -1; dfs2(L, 0, 0); R = maxid; int D = maxd;
	// cout << L << ' ' << R << '\n';
	for(int i = 1; i <= n; i++)
		fa[i] = i, max1[i] = {0, i}, max2[i] = {-1, -1};
	for(int i = 1; i <= n; i++)
		for(auto [v, l] : G[i])
			G_[i].push_back(v);
	int q; cin >> q;
	auto new_dis = [&](int x, int y) -> int {
		if(x == y) return 0;
		int X = find(x), Y = find(y);
		return dist(x, X) + dist(X, Y) + dist(Y, y);
	};
	for(int i = 1; i <= q; i++) {
		int op; cin >> op;
		if(op == 1) {
			int u, v; cin >> u >> v;
			if(find(u) == find(v) && v != find(u)) continue;
			int w = get_nxt(u, v);
			queue<pair<int, int> > qQ;
			vector<int> all;
			for(auto x : G_[v]) {
				if(x == w) continue;
				qQ.push({x, v});
				while(!qQ.empty()) {
					auto [h, p] = qQ.front(); qQ.pop();
					all.push_back(h);
					for(auto hh : G_[h])
						if(hh != p) qQ.push({hh, h});
				}
			} 
			for(auto h : all) {
				if(max1[h].second != -1)
					upd(v, max1[h].second, max1[h].first + dist(h, v));
				if(max2[h].second != -1)
					upd(v, max2[h].second, max2[h].first + dist(h, v));
				fa[h] = v; vector<int>().swap(G_[h]);
			} vector<int>().swap(G_[v]); G_[v].push_back(w);
			if(max1[v].second != -1 && max2[v].second != -1) {
				int dddd = max1[v].first + max2[v].first;
				if(dddd > D) D = dddd, L = max1[v].second, R = max2[v].second;
			}
		} else {
			int s; cin >> s;
			cout << max(new_dis(s, L), new_dis(s, R)) << '\n';
		}
	}
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
