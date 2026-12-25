## P4662 [BalticOI 2008] 黑手党 题解

### 题目大意

给出一个无向图，割掉一些点使得源点无法到达汇点，求割点方案中费用之和最小的方案。

### 解题思路

分析题目，容易想到是最小割问题。

由于是割点，考虑进行边点转换，对于一个点 $u$，我们可以拆成入点 $u_1$ 和出点 $u_2$，两点的边权就是 $u$ 的点权。跑一边最大流即可。

考虑如何输出方案，该点被割掉的一个条件是该点拆出来的边流量流满，但是如果这样判断就会输出多余的点导致错误，比如如下数据。
```
4 3
1 4
2
1
1
2
1 2
2 3
3 4
```
所以我们应该从源点开始进行搜索，如果该点没有流满就访问，将能访问的点进行标记，如果一个点其入点被访问过，但出点没有被访问过，那么该点被割掉。

代码如下。

```cpp
#define F(i, l, r) for(int (i) = (l); (i) <= (r); (i) ++)
using namespace std;
const int N = 1e5+3, M = 1e6+3;
struct Edge{
	int to, nxt, w;
}e[M];
int head[N], ide = 1;
void add(int u, int v, int w) {
	e[++ide] = (Edge){v, head[u], w};
	head[u] = ide;
	e[++ide] = (Edge){u, head[v], 0};
	head[v] = ide;
}
int n, m, s, t, inf = 1e9;
int dis[N], cur[N];
bitset<N>vis;
bool Bfs() {
	F(i, 1, n*2) dis[i] = -1, cur[i] = head[i];
	queue<int>q;
	q.push(s);
	dis[s] = 0;
	while(q.size()) {
		int u = q.front(); q.pop();
		if(vis[u]) continue;
		vis[u] = 1;
		for(int i = head[u]; i; i = e[i].nxt) {
			int to = e[i].to;
			if(dis[to] == -1 and e[i].w > 0) {
				dis[to] = dis[u] + 1;
				q.push(to);
			}
		}
	}
	return dis[t] != -1;
}
int Dfs(int u, int flow) {
	if(u == t) return flow;
	int lef = flow;
	for(int i = head[u]; i; i = e[i].nxt) {
		int to = e[i].to;
		if(dis[to] == dis[u] + 1 and e[i].w > 0) {
			int curflow = Dfs(to, min(lef, e[i].w));
			lef -= curflow;
			e[i].w -=  curflow;
			e[i^1].w += curflow;
			if(!lef) break;
		}
	}
	if(lef == flow) dis[u] = -1;
	return flow - lef;
}
void Work(int u, int f) {
	vis[u] = 1;
	for(int i = head[u]; i; i = e[i].nxt) {
		int to = e[i].to;
		if(to == f) continue;
		if(e[i].w > 0 and !vis[to]) Work(to, u); 
	}
}
int main() {
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0); 
	cin >> n >> m >> s >> t;
	t += n;
	int x, op=0;
	F(i, 1, n) {
		cin >> x;
		add(i, i+n, x);
	}
	F(i, 1, m) {
		int u, v;
		cin >> u >> v;
		add(u+n, v, inf);	
		add(v+n, u, inf);
	}
	int res = 0;
	while(Bfs()) {
		res += Dfs(s, inf);
	}
	F(i, 1, n*2) vis[i] = 0;
	Work(s, 0);
	F(i, 1, n) {
		if(vis[i] == 1 and vis[i+n] == 0) 
			cout << i << " ";
	}
	return 0;
}
```
