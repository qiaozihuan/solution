~~首先考虑到最小割树~~。

~~然后也可以不用，边三就好了~~。

但是上面的我都不会怎么办呢？

首先题目要我们求两两之间的最大流的和，直接转换成最小割，然后知道答案是小于等于 $3$ 的。那其实就转换成了求这两点是否在同一个连通块、同一个边双、同一个边三中。

我们不妨使用边双来递推给出边三。边三连通分量就是极大连通子图使得对于删去任意两条边以后，这些点依旧处于同一个连通块中。

那我们可以通过任意断一条边以后求边双得知，如果一对点 $(x,y)$ 无论如何都在同一个边双连通分量中，那这两个点是边三连通的。这个怎么做处理呢？我们可以对任意断掉一条边以后的 e-DCC 的编号做一次哈希就可以了。

那我们就可以统计答案了。对于 $(x,y)$ 在原图不连通，对答案的贡献就是 $0$，连通但是不在同一个边双中，贡献就是 $1$，在同一个边双但是不在同一个边三中，贡献就是 $2$，否则就是 $3$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 3e3 + 5;

vector<pair<int, int> > G[N];
#define pb push_back

struct dsu {
	int n; vector<int>father, siz;
	void init(int n) { siz.resize(n + 1); father.resize(n + 1); for(int i = 1; i <= n; i++) father[i] = i, siz[i] = 1; }
	int find(int x) { return (father[x] == x ? x : father[x] = find(father[x])); }
	void bing(int a, int b) { int x = find(a), y = find(b); if(x == y) return; if(siz[x] < siz[y]) swap(x, y); siz[x] += siz[y]; father[y] = x; }
	bool same(int a, int b) { return find(a) == find(b); }
	int get_siz(int a) { return siz[find(a)]; }
	bool is_root(int x) { return father[x] == x; }
} d1;

int anti;
int dcc[N], dfn[N], low[N], dcc_cnt, num;
stack<int> stk; int ins[N];
int hsh[N], base = 114514451, mod = 998244353;

void tarjan(int u, int from) {
	dfn[u] = low[u] = ++num; ins[u] = 1; stk.push(u);
	for(auto [v, id] : G[u]) {
		if(id == from || id == anti) continue;
		if(!dfn[v]) { tarjan(v, id); low[u] = min(low[u], low[v]); }
		else if(ins[v]) { low[u] = min(low[u], dfn[v]); }
	}
	if(low[u] == dfn[u]) {
		int v; dcc_cnt++;
		do {
			v = stk.top(); stk.pop();
			dcc[v] = dcc_cnt; ins[v] = 0;
		} while(v != u);
	}
}

void solve() {
	int n, m; cin >> n >> m;
	d1.init(n + 1);
	for(int i = 1; i <= m; i++) {
		int u, v; cin >> u >> v;
		d1.bing(u, v); G[u].push_back({v, i}), G[v].push_back({u, i});
	}
	for(int i = 1; i <= m; i++) {
		anti = i, num = 0, dcc_cnt = 0;
		for(int j = 1; j <= n; j++) dfn[j] = 0;
		for(int j = 1; j <= n; j++)
			if(!dfn[j]) tarjan(j, 0);
		for(int j = 1; j <= n; j++)
			hsh[j] = (hsh[j] * base % mod + dcc[j]) % mod;
	}
	anti = 0, num = 0, dcc_cnt = 0;
	for(int j = 1; j <= n; j++) dfn[j] = 0;
	for(int j = 1; j <= n; j++)
		if(!dfn[j]) tarjan(j, 0);
	for(int j = 1; j <= n; j++)
		hsh[j] = (hsh[j] * base % mod + dcc[j]) % mod;
	int ans = 0;
	for(int i = 1; i <= n; i++) 
		for(int j = i + 1; j <= n; j++)
			if(d1.same(i, j)) {
				if(dcc[i] != dcc[j]) ans++;
				else if(hsh[i] != hsh[j]) ans += 2;
				else ans += 3;			
			}
	cout << ans << '\n';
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
