考虑如果确定了最终路径，如何使答案最小。

首先显然一个点或一条边都不会经过超过 $1$ 次。

对于一条经过的边 $u \to v$，颜色为 $c$，如果与 $u$ 相邻的 $c$ 有超过一条边，那么有两种策略：

- 把这条边改为一种没出现过的颜色，代价为 $w_{u,v}$。不难发现一定可行因为颜色数最多 $m$。
- 把其它和它相同的边改了，代价为 $s_{u,c} - w_{u,v}$。

其中 $s_{u,c}$ 表示，与 $u$ 相邻的颜色为 $c$ 的边的代价和。

但可能会产生一种错误：$x \to y \to z$，这两条边颜色相同，都是 $c$。把 $x \to y$ 用策略一，把 $y \to z$ 用策略二，这样上面算的代价是 $w_{x,y}+ s_{y,c} - w_{y,z}$，然而事实上是 $w_{x,y} + (s_{y,c}-w_{x,y})-w_{y,z}$，即 $s_{y,c}-w_{y,z}$。这是因为从 $y$ 走到 $z$ 时，$x \to y$ 已经不是颜色相同的边了。

所以可以对于所有颜色相同的 $x \to y \to z$，建一条 $x \to z$，边权为 $s_{y,c}-w_{y,z}$。原来的边还保留，因为原来是劣于现在的，反正最后最短路是取 $\min$。

复杂度显然炸了。考虑优化建图。

考虑建虚点。对于每个中间点 $y$ 以及每种与它相邻的颜色 $c$，建一个虚点 $v_{c,y}$，然后 $x \to v_{c,y}$ 边权为 $0$，$v_{c,y} \to z$ 边权为 $s_{y,c}-w_{y,z}$。

这样虚点最多 $\mathcal O(m)$ 个。最终复杂度 $\mathcal O(m \log m)$。

```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

#define int long long

const int N = 1e6 + 10;

int n, m;
vector<tuple<int, int, int>> g[N];
map<int, int> s[N];

int cnt;
map<pair<int, int>, int> mp;

int get(int x, int c) {
	return mp.count({x, c}) ? mp[{x, c}] : mp[{x, c}] = ++ cnt;
}

bool st[N];
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> q;
int dis[N];

vector<pair<int, int>> h[N];

void add(int a, int b, int c) {
	h[a].emplace_back(b, c);
}

signed main() {
	cin >> n >> m;
	for (int i = 1; i <= m; ++ i ) {
		int a, b, c, p;
		cin >> a >> b >> c >> p;
		g[a].emplace_back(b, c, p);
		g[b].emplace_back(a, c, p);
		s[a][c] += p, s[b][c] += p;
	}
	
	cnt = n;
	
	for (int y = 1; y <= n; ++ y )
		for (auto e : g[y]) {
			int x = get<0>(e), c = get<1>(e), w = get<2>(e);
			int id = get(y, c);
			add(x, id, 0);
			add(id, x, s[y][c] - w);
			
			add(y, x, w);
			add(y, x, s[y][c] - w);
		}
	
	memset(dis, 0x3f, sizeof dis);
	dis[1] = 0;
	q.emplace(0, 1);
	
	while (q.size()) {
		int u = q.top().second;
		q.pop();
		
		if (st[u]) continue;
		st[u] = true;
		
		for (auto e : h[u]) {
			int v = e.first, w = e.second;
			if (dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w;
				q.emplace(dis[v], v);
			}
		}
	}
	
	cout << (dis[n] < 1e18 ? dis[n] : -1);
	
	return 0;
}
```
