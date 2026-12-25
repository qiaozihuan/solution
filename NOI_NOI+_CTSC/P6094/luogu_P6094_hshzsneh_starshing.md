### 思路
首先看到题面以及数据范围 ~~当然还有标签~~ 可以想到网络流，这道题让我们分割土地，那很自然地想到最小割。

那建图又如何建呢？不难想到，对于 $a$ 大于零的情况，将地于源点连边；对于 $a$ 小于零的情况，将地于汇点连边；等于零的情况就啥也不做。~~毕竟也做不了啥~~

至于围墙，就直接把两块地相连，权值为墙的造价。

接下来跑一遍最小割，得到的答案就是我们所需要付出的最小代价，所以只需要将总收益减去付出的最小代价就可以得到答案啦！

### 代码
```cpp
#include <bits/stdc++.h>
#define int long long
#define INF 0x3f3f3f3f
using namespace std;

struct JZ {
	int to, nxt, val;
}edge[10000005];
queue <int> q;
int n, m, s, t, cnt = 1, sum, ans;
int head[200005], dep[200005], now[200005];
void add(int u, int v, int w) { //最小割模板
	edge[++cnt] = {v, head[u], w};
	head[u] = cnt;
}
void add_edge(int u, int v, int w) {
	add(u, v, w), add(v, u, 0);
}
bool bfs() {
	while (!q.empty()) q.pop();
	memset(dep, -1, sizeof dep);
	dep[s] = 1, q.push(s), now[s] = head[s];
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (int i = head[u]; i; i = edge[i].nxt) {
			int v = edge[i].to, w = edge[i].val;
			if (w && dep[v] == -1) dep[v] = dep[u]+1, q.push(v), now[v] = head[v];
		}
	}
	return ~dep[t];
}
int dfs(int u, int val) {
	if (u == t || !val) return val;
	int res = 0;
	for (int i = now[u]; i; i = edge[i].nxt) {
		int v = edge[i].to, w = edge[i].val;
		now[u] = i;
		if (w && dep[v] == dep[u]+1) {
			int flow = dfs(v, min(val, w));
			if (!flow) dep[v] = INF;
			val -= flow, res += flow;
			edge[i].val -= flow, edge[i^1].val += flow;
			if (!val) break;
		}
	}
	if (!res) dep[u] = -1;
	return res;
}
void dinic() {
	while (bfs()) ans += dfs(s, INF);
}
signed main() {
	scanf("%lld %lld", &n, &m);
	s = 0, t = n*m+1;
	for (int i = 1; i <= n; i++) {
		for (int j = 1, x; j <= m; j++) {
			scanf("%lld", &x); sum += abs(x); //将单个点的收益加起来得到总收益
			if (x > 0) add_edge(s, (i-1)*m+j, x); //建边
			if (x < 0) add_edge((i-1)*m+j, t, -x);
		}
	}
  //建围墙的边，注意是双向边！！！因为割边的时候要割两边
	for (int i = 1; i < n; i++) {
		for (int j = 1, x; j <= m; j++) {
			scanf("%lld", &x);
			add_edge((i-1)*m+j, i*m+j, x), add_edge(i*m+j, (i-1)*m+j, x); 
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 1, x; j < m; j++) {
			scanf("%lld", &x);
			add_edge((i-1)*m+j, (i-1)*m+j+1, x), add_edge((i-1)*m+j+1, (i-1)*m+j, x);
		}
	}
	dinic(); //跑最小割
	printf("%lld\n", sum-ans); //输出答案
	return 0;
} 
```
