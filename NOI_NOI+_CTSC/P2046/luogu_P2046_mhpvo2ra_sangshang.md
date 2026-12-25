## 题意分析

有 $(n+1)^2$ 个点，每个点与上下左右四个点相邻，每个点有它的海拔，下文记作 $h$，左上角固定为 $0$，右下角固定为 $1$，对于每条有向边 $(i,j)\in E$，有一个流量 $f$，并会花费 $\max\{0,(h_j-h_i)\times f\}$。求出一种方案使得花费最小。

## 贪心策略

如果一些个节点，它的高度大于 $1$ 或小于 $0$，那一定不是最优的，因为如果将这些节点高度调整到 $[0,1]$。首先，这些点与高度在 $[0,1]$ 的点之间花费减少，而这些点内部花费也没道理增加。

如果一个点，它的高度比周围点都高，那将他的高度调到 $\max\{h_{\text{周围节点}}\}$，一定更优。因为原来下坡的路，现在花费一定还是 $0$；原来上坡的路，现在花费一定减少了。同理，如果一个点，高度比周围都低，将他的高度调到 $\min\{h_{\text{周围节点}}\}$ 一定更优，因为原来下坡的路花费还是 $0$，原来上坡的路，花费一定会减小。

遵循如上规则，对图的高度进行调整。对于一个点，要么被当作较高点，同左上角一片点，高度被调为 $0$。要么，被同右下角的一片点，被当作高度较低的点，高度被调为 $1$。因此，最后图的高度会类似断崖，左上角是 $0$，右下角是 $1$。

此时我们要做的就是求出图的最小割。

## 求解

根据定理，最小割等于最大流，但此题数据过大，使用最大流算法会被第二组测试数据卡掉。我们要转网格图最小割为对偶图最短路。

将每个点之间的网格转化为点，两个点之间连一条边，边权就是原图上两点之间边权。原图上以左上角为起点，右下角为终点，那，对偶图以左下角为起点，右上角为终点。对偶图上的最短路径类似于原图上沿着一条路径将边切开，阻断原图的起点和终点。

对于处在原图边上的边，要相应把边连在起点或终点上，表示将图切开。

最后，关于 SPFA，它死了，对于边权非负的单源最短路问题，应该使用 dijkstra 求解。

## C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace IO {
	const int IN_LEN = (1 << 21);
	char buf[IN_LEN], *front = buf, *back = buf;
	inline char FastGetchar() {
		if (front == back) {
			back = (front = buf) + fread(buf, 1, IN_LEN, stdin);
			if (front == back) {return EOF;}
		}
		return (front++)[0];
	}
	inline int read() {
		int in = 0;char ch = FastGetchar();bool flag = false;
		while (ch < '0' || ch > '9') {
			if (ch == '-') {flag = true;}
			ch = FastGetchar();
		}
		while (ch >= '0' && ch <= '9') {in = in * 10 + ch - '0';ch = FastGetchar();}
		if (flag) {in = -in;}
		return in;
	}
}
using namespace IO;
const int  maxn = 1200000, maxm = 1200000, inf = 0x7f7f7f7f;
#define id(x,y) ((x-1)*n+y)
int dis[maxn];bool vis[maxn];
class edge {
	public:
		int to, cost;
		edge(int to, int cost): to(to), cost(cost) {};
		edge() {}
};
vector<edge>E[maxn];
inline void add(int u, int v, int c) {E[u].push_back(edge(v, c));}
inline int dijkstra(int s, int t) {
	memset(vis, false, sizeof(vis));memset(dis, inf, sizeof(dis));dis[s] = 0;
	priority_queue<pair<int, int>, vector< pair<int, int> >, greater< pair<int, int> > >q;
	q.push(make_pair(0, s));
	while (!q.empty()) {
		int tmp = q.top().second;q.pop();
		if (vis[tmp]) {continue;}
		if (tmp == t) {return dis[t];}
		vis[tmp] = true;
		for (edge &e : E[tmp]) {
			int v = e.to;
			if (dis[v] > dis[tmp] + e.cost) {
				dis[v] = dis[tmp] + e.cost;
				if (!vis[v]) {q.push(make_pair(dis[v], v));}
			}
		}
	}
	return dis[t];
}
int main() {
	int n;n = read();++n;int s = 0, t = n * n + 2;
	for (int i = 1; i <= n; ++i) {
		for (int j = 1; j < n; ++j) {
			int f;f = read();
			if (i == 1) {add(s, id(i, j), f);
			} else if (i == n) {add(id(i - 1, j), t, f);
			} else {add(id(i - 1, j), id(i, j), f);}
		}
	}
	for (int i = 1; i < n; ++i) {
		for (int j = 1; j <= n; ++j) {
			int f;f = read();
			if (j == 1) {add(id(i, j), t, f);
			} else if (j == n) {add(s, id(i, j - 1), f);
			} else {add(id(i, j), id(i, j - 1), f);}
		}
	}
	for (int i = 1; i <= n; ++i) {
		for (int j = 1; j < n; ++j) {
			int f;f = read();
			if (i == 1) {add(id(i, j), s, f);
			} else if (i == n) {add(t, id(i - 1, j), f);
			} else {add(id(i, j), id(i - 1, j), f);}
		}
	}
	for (int i = 1; i < n; ++i) {
		for (int j = 1; j <= n; ++j) {
			int f;f = read();
			if (j == 1) {add(t, id(i, j), f);
			} else if (j == n) {add(id(i, j - 1), s, f);
			} else {add(id(i, j - 1), id(i, j), f);}
		}
	}
	printf("%d\n", dijkstra(s, t));return 0;
}
```
