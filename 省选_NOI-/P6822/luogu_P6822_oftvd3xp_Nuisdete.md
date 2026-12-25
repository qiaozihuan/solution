题目中的代价是指点的代价，因此考虑点化边跑最短路。

朴素的建边方式边数可达 $\mathcal{O}(n^2)$，考虑差分优化一下。

假设现在要建边表示出一号点的代价：

![](https://cdn.luogu.com.cn/upload/image_hosting/wmn9kl66.png)

那么差分一下就大概长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/dk81k4yg.png)

大概就是围绕着中心点建一圈点，然后按照边权从小到大排序依次连边，反向都为 $0$。

起点和终点的代价特殊处理一下就行了，有一点点细节需要注意。

```cpp
# include <cstdio>
# include <queue>
# include <vector>
# include <utility>
# include <cstring>
# include <iterator>
# include <algorithm>

# define int long long

typedef std::pair<int, int> Pii;

constexpr int MAXN = 1e6 + 5;

int n, m;

int head[MAXN << 1], numE;

std::vector<Pii> G[MAXN << 1];

struct Edge {
	int nxt, to, val;
	
	Edge() {}
	Edge(int N, int T, int V) {
		nxt = N, to = T, val = V;
	}
} edge[MAXN << 1];

void addE(int x, int y, int val) {
	edge[++numE] = Edge(head[x], y, val), head[x] = numE;
}

int dis[MAXN << 1];

bool vis[MAXN << 1];

void dij(int s) {
	std::priority_queue<Pii, std::vector<Pii>, std::greater<Pii> > hp;
	memset(dis, 0x3f, sizeof dis);
	memset(vis, false, sizeof vis);
	hp.emplace(dis[s] = 0, s);
	while (!hp.empty()) {
		int u = hp.top().second; hp.pop();
		if (!vis[u]) {
			vis[u] = true;
			for (int i = head[u]; i; i = edge[i].nxt) {
				int k = edge[i].to;
				if (dis[k] > dis[u] + edge[i].val) 
					hp.emplace(dis[k] = dis[u] + edge[i].val, k);
			}
		}
	}
}

signed main() {
	
	scanf("%lld %lld", &n, &m);
	int numN = 0, s = MAXN, t = MAXN + 1;
	for (int i = 1; i <= m; ++i) {
		int x, y, val;
		scanf("%lld %lld %lld", &x, &y, &val);
		G[x].emplace_back(++numN, val), G[y].emplace_back(++numN, val);
		addE(numN, numN - 1, val), addE(numN - 1, numN, val);
		if (x == 1) addE(s, numN - 1, val); if (y == 1) addE(s, numN, val);
		if (x == n) addE(numN, t, val); if (y == n) addE(numN - 1, t, val);
	}
	for (int u = 1; u <= n; ++u) {
		std::sort(G[u].begin(), G[u].end(), [&](const Pii& A, const Pii& B) {
			return A.second < B.second;
		});
		if (!G[u].empty()) for (auto it = G[u].begin(); it != std::prev(G[u].end()); ++it) {
			addE((*std::next(it)).first, (*it).first, 0);
			addE((*it).first, (*std::next(it)).first, (*std::next(it)).second - (*it).second);
		}
	}
	dij(s);
	printf("%lld\n", dis[t]);
	
	return 0;
} 
```
