## 分析
诈骗题。

首先，标题就诈骗了我们，这道题其实不需要费用流。~~不会有人被骗到吧~~

首先我们看看 Bob 应该怎么分配 $P$。由于费用流的计算是 $\sum c_i\cdot f_i$，又有 $\sum c_i = P$，所以我们只需要让 $P$ 乘到最大的流量上就行了。样例其实可以把 $P$ 都乘到任意一条边权为 $10$ 的边上，费用也是 $10$，样例给出的那种分配方法完全是诈骗。

于是 Alice 的最优策略就是让这个最大流中最大的边权尽量小。那么，我们怎么找这个最小边权呢？直接找不好做，所以我们考虑二分最大边权。每次判定的时候把每一条边的边权建成原来的边权和二分的最大边权取一个最小值就行了。然后判断跑出来的最大流和原本的最大流是不是相等的。

最后的答案就是这个最小边权乘上 $P$，如果你不乘 $P$ 会喜提 $20$ 分（别问我怎么知道的）。

## 代码

按着思路写即可。

```cpp
#include <bits/stdc++.h>
#define endl '\n'
using namespace std;
const int N = 100 + 10;
const int M = 2000 + 10;
const int INF = 0x3f3f3f3f;
const double eps = 1e-8;
int m, n, p, u[M], v[M];
double w[M];
struct edge {int to, nex; double w; } e[M];
int head[N], tot;
void init() {
	memset(head, -1, sizeof head);
	tot = -1;
}
void adde(int u, int v, double w) {
	e[++ tot].to = v;
	e[tot].nex = head[u];
	e[tot].w = w;
	head[u] = tot;
	e[++ tot].to = u;
	e[tot].nex = head[v];
	e[tot].w = 0;
	head[v] = tot;
}
double L, R, mid;
int dis[N];
queue<int> q;
bool bfs(int s) {
	memset(dis, 0, sizeof dis);
	dis[s] = 1;
	q.push(s);
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		for(int i = head[u]; i != -1; i = e[i].nex) {
			int v = e[i].to;
			if(e[i].w && !dis[v]) {
				dis[v] = dis[u] + 1;
				q.push(v);
			}
		}
	}
	return dis[n] != 0;
}
int cur[N];
double dfs(int u, double flow) {
	if(u == n) return flow;
	double delta = flow;
	for(int &i = cur[u]; i != -1; i = e[i].nex) {
		int v = e[i].to;
		if(e[i].w && dis[v] == dis[u] + 1) {
			double f = dfs(v, min(delta, e[i].w));
			delta -= f;
			e[i].w -= f;
			e[i ^ 1].w += f;
			if(delta == 0) break; 
		}
	}
	return flow - delta;
}
void dinic(double &f) {
	while(bfs(1)) {
		memcpy(cur, head, sizeof cur);
		f += dfs(1, INF); 
	}
}
bool check(double mw, int mf) {
	init();
	for(int i = 1; i <= m; i++) adde(u[i], v[i], min(mw, w[i]));
	double flow = 0;
	dinic(flow);
	return fabs(mf - flow) < eps;
}
int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m >> p;
	for(int i = 1; i <= m; i++) {
		cin >> u[i] >> v[i] >> w[i];
		R = max(R, w[i]);
	}
	init();
	for(int i = 1; i <= m; i++) adde(u[i], v[i], w[i]);
	double mflow = 0;
	dinic(mflow);
	cout << mflow << endl;
	while(R - L > eps) {
		mid = (L + R) / 2;
		if(check(mid, mflow)) R = mid;
		else L = mid;
	}
	cout << fixed << setprecision(5) << L * p << endl;
	return 0;
}
```
