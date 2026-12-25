![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ymaaoadu.webp)

~~雷霆题号。~~

转化一下题意：每个点有一个 $[0, 2^m)$ 的 mask，每次操作可以将一个叶子（根不是叶子）的 mask 修改为任意值。对每个点 $i$，求以它为根时，最少操作几次能使得每个叶子到 $i$ 的路径或和都相同。

由于 $m$ 很小，我们直接枚举 $s$ 表示最后叶子到根的路径或和是 $s$。

设所有非叶子的 mask 的或和是 $t$。那么 $s$ 必须满足 $t \subseteq s$（即 `(s & t) == t`），因为每个非叶子点都有至少一条根到叶子的路径经过它。

那么，对于叶子 $j$，如果 $(i,j)$ 的路径或和已经是 $s$，那么显然不用操作。否则，直接将 $j$ 的 mask 修改为 $s$ 就能满足条件。这么做是对的，因为把 $j$ 去掉后 $(i,j)$ 的路径或和必然是 $s$ 子集，再加一个全集就能构成 $s$ 了。

因此问题变成，求有多少叶子到 $i$ 的路径或和为 $s$。DNA 动了，直接点分治即可。

复杂度 $\mathcal O(n 2^m \log n )$。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10;

int n, m, val[N], tot, cnt[64], sz[N], s, buc[N][64];
vector<int> g[N];
bool vis[N];

void get_root(int u, int F, int sum, int &mn, int &rt) {
	sz[u] = 1;
	int mx = 0;
	for (int v : g[u])
		if (v != F && !vis[v]) {
			get_root(v, u, sum, mn, rt);
			sz[u] += sz[v];
			mx = max(mx, sz[v]);
		}
	mx = max(mx, sum - sz[u]);
	if (mx < mn) mn = mx, rt = u;
}

void get_size(int u, int F) {
	sz[u] = 1;
	for (int v : g[u])
		if (v != F && !vis[v]) {
			sz[u] += sz[v];
			get_size(v, u);
		}
}

int get_root(int u, int sum) {
	int mn = 1e9, rt;
	get_root(u, 0, sum, mn, rt);
	get_size(rt, 0);
	return rt;
}

void query(int u, int F, int x) {
	x |= val[u];
	
	for (int i = 0; i < 1 << m; ++ i ) {
		buc[u][x | i] += cnt[i];
	}
	
	for (int v : g[u])
		if (v != F && !vis[v]) query(v, u, x);
}

void add(int u, int F, int x) {
	x |= val[u];
	if (g[u].size() == 1) {
		cnt[x] ++ ;
	}
	for (int v : g[u])
		if (v != F && !vis[v]) add(v, u, x);
}

void dfs(int u) {
	vis[u] = 1;
	if (g[u].size() == 1) cnt[val[u]] ++ ;
	vector<int> vec;
	for (int v : g[u])
		if (!vis[v]) {
			query(v, u, val[u]);
			add(v, u, val[u]);
			vec.push_back(v);
		}
	
	memset(cnt, 0, sizeof cnt);
	reverse(vec.begin(), vec.end());
	for (int v : vec)
		if (!vis[v]) {
			query(v, u, val[u]);
			add(v, u, val[u]);
		}
	for (int i = 0; i < 1 << m; ++ i ) {
		buc[u][val[u] | i] += cnt[i];
	}
	memset(cnt, 0, sizeof cnt);
	
	for (int v : g[u])
		if (!vis[v]) dfs(get_root(v, sz[v]));
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1, a, b; i < n; ++ i ) {
		cin >> a >> b;
		g[a].push_back(b), g[b].push_back(a);
	}
	for (int i = 1; i <= n; ++ i ) {
		int k, x;
		cin >> k;
		while (k -- ) {
			cin >> x;
			x -- ;
			val[i] |= 1 << x;
		}
		if (g[i].size() > 1) s |= val[i];
	}
	dfs(get_root(1, n));
	
	int l = 0;
	for (int i = 1; i <= n; ++ i ) l += g[i].size() == 1;
	
	for (int i = 1; i <= n; ++ i ) {
		int res = 1e9;
		for (int t = 0; t < 1 << m; ++ t )
			if ((s & t) == s) {
				res = min(res, l - (g[i].size() == 1) - buc[i][t]);
			}
		cout << res << ' ';
	}
	
	return 0;
}
```
