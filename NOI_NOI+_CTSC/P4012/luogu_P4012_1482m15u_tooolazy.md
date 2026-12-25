~~什么？题解没满？水一波水一波（划掉~~

建议：看过 [P2045 「网络流24题」方格取数加强版](https://www.luogu.com.cn/problem/P2045) 后再来看这道题~~你会发现芝士双倍经验！（划掉~~

这个套路是差不多的，在路径上取数，可以取若干次。但不一样的是，[方格取数](https://www.luogu.com.cn/problem/P2045) 是附点权，而这题是附边权。

实际上是差不多的，我们依旧是用单位流量来表示一个机器人——附点权，我们一点拆**出入两点**。不同点之间的连接就**出点**连**入点**，表示移动；一个点的出入两点要**连两条边**，一条边是容量为 $1$，单价为 $w$，表示只能有**唯一的机器人**取这个样本，另一条边是容量为 $\infty$，单价为 $0$，表示剩下**后来的机器人取不到样本**，但是可以通过。

示意图差不多就这样（作图使用 [Graph Editor](https://csacademy.com/app/graph_editor/)）：

![](https://cdn.luogu.com.cn/upload/image_hosting/db62hf70.png)

~~（可能和准确描述有些出入，但介于其对于重边的显示问题，就将就一下啦（~~

这里对于一个点的出入两点中间连边的思路，我们也可以借鉴过来，而且更简单了：**一边拆两边**，一边单价不变，容量为 $1$，表示只能有**一个机器人**取这个边，另一边单价为 $0$，容量为 $\infty$，表示后来的机器人取不到边，**但可以通过**。

建模就是这样的啦，代码也不用怎么改。~~奉上丑陋的代码，我的 `MCMF` 和正常人不太一样qwq：~~

```C++
#include <iostream>
#include <vector>
#include <bitset>
#include <queue>
#include <cstring>
using namespace std;

#define MS 1005

struct edge {
	int to, rev, capacity, price;
};
vector<edge> g[MS];

void adde(int a, int b, int capacity, int price) {
	g[a].push_back({b, g[b].size(), capacity, price});
	g[b].push_back({a, g[a].size() - 1, 0, -price});
}

int s, t, cost, f, dis[MS], pre[MS], preIndex[MS];
#define inf 0x3f3f3f3f

int p, q, a, b, k, x, y;

#define pos(y, x) ((x) + (y) * (q + 1))

void createGraph() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> a >> b >> p >> q;
	for (int i = 0; i <= p; i ++) {
		for (int j = 0; j < q; j ++) {
			int w; cin >> w;
			adde(pos(i, j), pos(i, j + 1), 1, -w);
			adde(pos(i, j), pos(i, j + 1), inf, 0);
		}
	}
	for (int j = 0; j <= q; j ++) {
		for (int i = 0; i < p; i ++) {
			int w; cin >> w;
			adde(pos(i, j), pos(i + 1, j), 1, -w);
			adde(pos(i, j), pos(i + 1, j), inf, 0);
		}
	}
	s = pos(p, q) + 1, t = pos(p, q) + 2;
	while (a --) {
		cin >> k >> x >> y;
		adde(s, pos(x, y), k, 0);// 这里不要换过来!
	}
	while (b --) {
		cin >> k >> x >> y;
		adde(pos(x, y), t, k, 0);// 这里也是!!
	}
}

bitset<MS> inQ;
queue<int> Q;

bool SPFA(int s, int t) {
	memset(dis, 0x3f, sizeof(dis));
	memset(pre, -1, sizeof(pre));
	Q.push(s); inQ[s] = true; dis[s] = 0;
	while (!Q.empty()) {
		int u = Q.front();
		Q.pop(); inQ[u] = false;
		for (int i = 0; i < g[u].size(); i ++) {
			if (g[u][i].capacity == 0)
				continue;
			int v = g[u][i].to, w = g[u][i].price;
			if (dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w;
				pre[v] = u; preIndex[v] = i;
				if (!inQ[v])
					Q.push(v);
			}
		}
	}
	return pre[t] != -1;
}

int augment(int start, int p, int neck, int & cost) {
	if (p == start)
		return neck;
	edge & e = g[pre[p]][preIndex[p]];
	edge & fe = g[e.to][e.rev];
	int flow = augment(start, pre[p],
		min(neck, e.capacity), cost);
	cost += flow * e.price;
	e.capacity -= flow;
	fe.capacity += flow;
	return flow;
}

void MCMF(int s, int t, int & flow, int & cost) {
	while (SPFA(s, t))
		flow += augment(s, t, inf, cost);
}

int main() {
	createGraph();
	MCMF(s, t, f, cost);
	cout << -cost;
	return 0;
}
```

话说网络流可真是个宝，你谷题单里面不是蓝紫就是黑，还不赶紧刷起来？
