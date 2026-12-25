## 分析
我们想想如何处理时间。由于直接处理好像并不容易，所以我们可以二分时间。

接着，对于每一个二分出来的时间，判断是否可以摧毁所有的机甲。这一个东西可以用最大流解决，具体建图如下（设时间为 $t$）：

- 建立超级源点和超级汇点。
- 一个激光武器最多造成 $B_i\times t$ 的伤害，所以我们从源点向这个激光武器连一条边权为 $B_i\times t$ 的边。
- 一个激光武器可以对机甲造成伤害可以抽象为激光武器向机甲连一条边权为 $\infin$ 的边。这样，一个激光武器的上界伤害有限制，又可以任意分配每个时间的伤害，正好符合题意。
- 每一个机甲都有 $A_i$ 的血量，可以抽象为机甲向汇点连一条边权为 $A_i$ 的边。如果这些边可以满流，也就是最大流等于 $\sum A_i$，那么经过时间 $t$ 可以击毁所有的机甲；否则不行。

## 代码
需要提一句的是由于我之前的最大流写法很劣，导致精度炸了，换成 `long double` 也只有 $20$ 分，是学习了同学的优秀写法才过的……

```cpp
#include <bits/stdc++.h>
#define double long double
#define endl '\n'
using namespace std;
const int N = 200 + 10;
const int M = 20000 + 10;
const double INF = 1e15;
const double eps = 1e-10; 
double L = 0, R = 5000000, mid;
struct edge { int to, nxt; double w; } e[M];
int head[N], tot, su;
void init() {
//	cout << "initialize\n";
	tot = -1;
	memset(head, -1, sizeof head);
}
void adde(int u, int v, double w) {
//	cout << "add edge:" << u <<"->" << v << ",w=" << w << endl;
	e[++ tot] = {v, head[u], w};
	head[u] = tot;
	e[++ tot] = {u, head[v], 0};
	head[v] = tot;
}
int n, m, a[N], b[N], c[N][N];
int dep[N];
queue<int> q;
bool bfs(int s) {
	memset(dep, 0, sizeof dep);
	dep[s] = 1;
	q.push(s);
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		for(int i = head[u]; i != -1; i = e[i].nxt) {
			int v = e[i].to;
			if(!dep[v] && e[i].w > eps) {
				dep[v] = dep[u] + 1;
				q.push(v);
			}
		}
	}
	return dep[2] != 0;
}
int cur[N];
double dfs(int u, double flow) {
	if(u == 2) return flow;
	double delta = 0;//这里要用delta表示这个点已经流过的流量，我之前的爆精度写法是用delta表示这个点还可以流的流量。大家不要学我。
	for(int &i = cur[u]; i != -1; i = e[i].nxt) {
		int v = e[i].to;
		if(dep[v] == dep[u] + 1 && e[i].w > eps) {
			double f = dfs(v, min(flow - delta, e[i].w));
			if(f < eps) continue; 
			delta += f;
			e[i].w -= f;
			e[i ^ 1].w += f;
			if(fabs(flow - delta) < eps) break;
		}
	}
	return delta;
}
double mf;
void dinic() {
	mf = 0;
	while(bfs(1)) {
		memcpy(cur, head, sizeof head);
		mf += dfs(1, INF);
	}
}
bool check(double t) {
	init();
	for(int i = 1; i <= m; i++) adde(1, i + 2, b[i] * t);//源点->激光武器
	for(int i = 1; i <= n; i++) adde(i + m + 2, 2, a[i]);//机甲->汇点
	for(int i = 1; i <= m; i++) {
		for(int j = 1; j <= n; j++) {
			if(c[i][j] == 1) adde(i + 2, j + m + 2, INF);//激光武器->机甲
		}
	}
	dinic();
	return mf + eps >= su;
}
int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i++) cin >> a[i], su += a[i];
	for(int i = 1; i <= m; i++) cin >> b[i];
	for(int i = 1; i <= m; i++) {
		for(int j = 1; j <= n; j++) cin >> c[i][j];
	}
	while(R - L > eps) {//二分时间
		mid = (L + R) / 2;
		if(check(mid)) R = mid;
		else L = mid;
	}
	cout << fixed << setprecision(6) << R << endl;
	return 0;
} 
```
