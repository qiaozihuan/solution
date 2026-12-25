考虑在残量网络上，源点 $S$ 和汇点 $T$ 之间是不存在增广路的。如果增加一条边能够增加最大流，就说明变成了存在增广路。那么我们要求的边即是增加了之后能使图上存在增广路的边。而一条增广路在二分图上是从源点经过若干次左部点和右部点的交替最终到达汇点，其中从右部点到左部点的路径是由于网络流退流而产生的。

那么我们考察源点在残量网络上能到达的左部点点集 $V_a$ 和汇点在残量网络上能到达的右部点点集 $V_b$。容易发现只要在 $V_a$ 中随便选出一个点与 $V_b$ 中随便选出的一个点连边都能产生增广路。所以答案就是 $\lvert V_a\rvert \lvert V_b\rvert$。时间复杂度 $\mathcal O(m\sqrt{n})$。

好像需要稍微卡一下常数。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e6 + 5;
struct Node { int v, nxt, c; } e[N]; int head[N], cnt = 1, n, m, cnta, cntb, now[N], dis[N], s, t; bool visa[N], visb[N];
void Add(int u, int v, int w) {
	e[++cnt] = {v, head[u], w}; head[u] = cnt;
	e[++cnt] = {u, head[v], 0}; head[v] = cnt;
}
bool bfs(int s, int t) {
	for(int i = 1; i <= n * 2 + 2; i++) dis[i] = 0;
	queue <int> q; q.push(s); dis[s] = 1;
	while(!q.empty()) {
		int u = q.front(); q.pop(); now[u] = head[u];
		for(int i = head[u]; i; i = e[i].nxt) {
			int v = e[i].v;
			if(!dis[v] && e[i].c) dis[v] = dis[u] + 1, q.push(v);
		}
	}
	return dis[t];
}
int dfs(int u, int flow) {
	if(u == t || !flow) return flow;
	int rest = flow;
	for(int i = now[u]; i && rest; i = e[i].nxt) {
		int v = e[i].v; now[u] = i;
		if(dis[v] == dis[u] + 1 && e[i].c) {
			int r = dfs(v, min(rest, e[i].c));
			if(!r) dis[v] = 0;
			e[i].c -= r, e[i^1].c += r, rest -= r;
		}
	}
	return flow - rest;
}
int dinic(int s, int t) {
	int maxflow = 0, flow = 0;
	while(bfs(s, t)) while(flow = dfs(s, (int)1e9)) maxflow += flow;
	return maxflow;
}
void dfsa(int u) {
	visa[u] = 1; if(1 <= u && u <= n) cnta++;
	for(int i = head[u]; i; i = e[i].nxt) {
		int v = e[i].v;
		if(e[i].c && !visa[v]) dfsa(v);
	}
}
void dfsb(int u) {
	visb[u] = 1; if(n < u && u <= 2 * n) cntb++;
	for(int i = head[u]; i; i = e[i].nxt) {
		int v = e[i].v;
		if(e[i^1].c && !visb[v]) dfsb(v);
	}
}
int main() {
	int T; scanf("%d", &T);
	while(T--) {
		scanf("%d%d", &n, &m);
		cnt = 1, s = 2 * n + 1, t = s + 1;
		for(int i = 1; i <= t; i++) head[i] = 0;
		for(int i = 1; i <= n; i++) Add(s, i, 1), Add(i + n, t, 1);
		while(m--) {
			int u, v; scanf("%d%d", &u, &v);
			Add(u, v + n, 1);
		}
		int flow = dinic(s, t); bfs(s, t); int cnt = 0;
		for(int i = 1; i <= t; i++) visa[i] = 0, visb[i] = 0;
		if(flow == n) printf("%d\n", 0);
		else { cnta = 0; cntb = 0; dfsa(s); dfsb(t); printf("%lld\n", cnta * 1ll * cntb); }
	}
	return 0;
}
```
