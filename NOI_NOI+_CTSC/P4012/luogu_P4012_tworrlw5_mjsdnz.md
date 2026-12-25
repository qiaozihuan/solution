+ [原题链接](https://www.luogu.com.cn/problem/P4012)

+ 小吐槽：

不得不说这题的输入方式是真恶心，捣腾输入的时间比写板子的时间还长。

## 题目大意

给一张网格图，有 $a$ 个起点，$b$ 个终点，每个起点、终点有给定的流量限制，在网格中只能向北或向东（$i,j$ 到 $i+1,j$ 或 $i,j+1$）。每个点各有一个向东或向北走的收益，多个点可以同时在一个格子中，但每个点的收益只计算一次，求最大收益。

## 思路

如吐槽所说，这题最难的不是板子也不是建图，而是输入，想明白了其实很好写。由于每个点移动的收益只计算一次，所以每个 $i,j$ 到 $i+1,j$ 或 $i,j+1$ 之间建一条价值为 $val$，流量为一的边，为了使这条路能够多次同行，我们还需要建一条流量为 $inf$，价值为 $0$ 的边。源点向每个起点建一条流量为 $c_i$，价值为 $0$ 的边，汇点同理。然后跑个最大费用最大流（因为没有正环所以随便跑）就可以轻松解决这个问题。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e4 + 10;
const int M = 2e5 + 10;
const int inf = 0x3f3f3f3f;
int cnt = 1;
int head[N];
int now[N];
struct Edge {
	int u, v, c, val, nxt;
	Edge(int u = 0, int v = 0, int c = 0, int val = 0, int nxt = 0): u(u), v(v), c(c), val(val), nxt(nxt) {}
} e[M];
void ADD(int u, int v, int c, int val) {
	cnt++;
	e[cnt] = Edge(u, v, c, val, head[u]);
	head[u] = cnt;
}
void add_edge(int u, int v, int c, int val) {
	ADD(u, v, c, val);
	ADD(v, u, 0, -val);
}
int s, t;
int tot;
int loc[30][30];
int dis[N];
struct node {
	int num, dis;
	node(int num, int dis): num(num), dis(dis) {}
	bool operator<(const node & a) const {
		return dis < a.dis;
	}
};
int h[N];
int mncost, mxfl;
bool dj() {
	for (int i = 1; i <= tot; i++) dis[i] = -inf;
	priority_queue<node>q;
	dis[s] = 0;
	q.push(node(s, dis[s]));
	while (q.size()) {
		int u = q.top().num;
		int d = q.top().dis;
		now[u] = head[u];
		q.pop();
		if (d > dis[u]) continue;
		for (int i = head[u]; i; i = e[i].nxt) {
			int v = e[i].v;
			int c = e[i].c;
			int val = e[i].val;
			if (!c) continue;
			if (dis[v] < dis[u] + h[u] + val - h[v]) {
				dis[v] = dis[u] + h[u] + val - h[v];
				q.push({v, dis[v]});
			}
		}
	}
	return dis[t] == -inf;
}
bool vis[N];
int dfs(int u, int t, int flow) {
	if (u == t) return flow;
	vis[u] = 1;
	int nowflow = 0;
	for (int i = now[u]; i; i = e[i].nxt) {
		now[u] = i;
		int v = e[i].v;
		int c = e[i].c;
		int val = e[i].val;
		if (!c || vis[v] || dis[v] != dis[u] + h[u] + val - h[v]) continue;
		int ff = dfs(v, t, min(flow, c));
		if (ff) mncost += ff * val, flow -= ff, nowflow += ff, e[i].c -= ff, e[i ^ 1].c += ff;
	}
	vis[u] = 0;
	return nowflow;
}
void maxflow() {
	while (!dj()) {
		int nowflow;
		while ((nowflow = dfs(s, t, inf))) mxfl += nowflow;
		for (int i = 1; i <= tot; i++) h[i] += (dis[i] == inf) ? 0 : dis[i];
	}
}
int aa, bb;
int n, m;
signed main() {
	cin >> aa >> bb ;
	cin >> n >> m;
	for (int i = 0; i <= n; i++) for (int j = 0; j <= m; j++) loc[i][j] = ++tot;
	s = ++tot, t = ++tot;
	for (int i = 0; i <= n; i++)
		for (int j = 0; j < m; j++) {
			int val;
			cin >> val;
			add_edge(loc[i][j], loc[i][j + 1], 1, val);
			add_edge(loc[i][j], loc[i][j + 1], inf, 0);
		}
	for (int j = 0; j <= m; j++)
		for (int i = 0; i < n; i++) {
			int val;
			cin >> val;
			add_edge(loc[i][j], loc[i + 1][j], 1, val);
			add_edge(loc[i][j], loc[i + 1][j], inf, 0);
		}
	while (aa--) {
		int c, i, j;
		cin >> c >> i >> j;
		add_edge(s, loc[i][j], c, 0);
	}
	while (bb--) {
		int c, i, j;
		cin >> c >> i >> j;
		add_edge(loc[i][j], t, c, 0);
	}
	maxflow();
	cout << mncost;
}
```
