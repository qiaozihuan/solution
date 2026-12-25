认为是一道比较 easy 的网络流，但是一开始没看懂题。。。

数据范围非常小，不难想到网络流。

我们首先把所有的收益算进答案，然后用最小割来反悔。

考虑建边：
1. 不选某个房子：将 $S$ 连向 $A$ 想要的房子，容量为这个房子的房价，表示如果割掉这条边，利润会减少这么多，同理，将 $B$ 想要的房子连向 $T$，容量为这个房子的房价。
2. 选某个墙：将两个格子间互相连边，容量为这个墙的造价，表示如果将两个格子划分到不同集合，建立这个墙，利润会减少这么多。

然后就做完了。

:::info[$\large{\mathbf{Code}}$]{open}
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 200 + 10, V = 4e4 + 10, E = 2e5 + 10;
int n, m, cnt, s, x, id[N][N];
template<typename T>
struct FlowGraph{ // Max Flow Graph
	int s, t, vtot;
	int h[V], etot;
	int dist[V], cur[V];
	struct Edge{
		int v, nxt;
		T f;
	}e[E << 1];
	void add_edge(int u, int v, T f, T f2 = 0) {
		e[etot] = {v, h[u], f}; h[u] = etot ++;
		e[etot] = {u, h[v], f2}; h[v] = etot ++;
	}
	bool bfs() {
		for(int i = 0; i < vtot; i ++) {
			dist[i] = 0;
			cur[i] = h[i];
		}
		queue<int> q;
		q.push(s); dist[s] = 1;
		while(!q.empty()) {
			int u = q.front(); q.pop();
			for(int i = h[u]; ~i; i = e[i].nxt) {
				int v = e[i].v;
				if(e[i].f && !dist[v]) {
					dist[v] = dist[u] + 1;
					if(v == t) return true;
					q.push(v);
				}
			}
		}
		return false;
	}
	T dfs(int u, T m) {
		if(u == t) return m;
		T flow = 0;
		for(int &i = cur[u]; ~i; i = e[i].nxt) {
			int v = e[i].v;
			if(e[i].f && dist[v] == dist[u] + 1) {
				T f = dfs(v, min(e[i].f, m));
				e[i].f -= f;
				e[i ^ 1].f += f;
				flow += f;
				if(!(m -= f)) break;
			}
		}
		if(!flow) dist[u] = -1;
		return flow;
	}
	T dinic() {
		T flow = 0;
		while(bfs()) flow += dfs(s, numeric_limits<T>::max());
		return flow;
	}
	void init(int s_, int t_, int vtot_) {
		s = s_, t = t_, vtot = vtot_, etot = 0;
		for(int i = 0; i < vtot; i ++) h[i] = -1;
	}
};
FlowGraph<int> G;
int main()
{
	scanf("%d%d", &n, &m);
	G.init(0, n * m + 1, n * m + 2);
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= m; j ++) {
			id[i][j] = ++ cnt;
			scanf("%d", &x);
			if(x > 0) G.add_edge(0, id[i][j], x);
			if(x < 0) G.add_edge(id[i][j], G.t, -x);
			s += abs(x);
		}
	for(int i = 1; i < n; i ++)
		for(int j = 1; j <= m; j ++) {
			scanf("%d", &x);
			G.add_edge(id[i][j], id[i + 1][j], x, x);
		}
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j < m; j ++) {
			scanf("%d", &x);
			G.add_edge(id[i][j], id[i][j + 1], x, x);
		}
	printf("%d\n", s - G.dinic());
	return 0;
}
```
:::
