# Description

有 $n$ 块水晶，按特定形式摆放的水晶会产生共振，必须摧毁。问，最多能留下价值和多少水晶？

# Solution

本题与[老 C 的方块](https://www.luogu.com.cn/problem/P3756)思路如出一辙。

- 看到炸点，想到最小割。

- 发现题目所给的两种共振都需要三块水晶，其中必有特殊用意。

- B 共振题目有要求：三块连续的，连成一条直线的水晶中间必须有一个能量源，才可组成 B 共振。而 A 共振虽题目没说需夹有能量源，但观察题目给的图可发现，图中任意一个可能组成 A 共振的三个水晶，其中必有一个在能量源上。因此想到，能量源不只是用于给水晶增值，还是最小割路径组成的关键点。

方格图，染色是求解的重要手段。据如上分析，将图染成如下形式：

![](https://cdn.luogu.com.cn/upload/image_hosting/wox55qyh.png)

黄代表共振中第一个水晶，红代表第二个，绿代表第三个。因为能量源是两种共振的关键路径，所以将其染成红色，表示共振组成的第二个水晶。其他的水晶看情况染色，就行了。

我们发现，任何一组可能的，合法的共振水晶，都一定可以表示为一条黄到红，红到绿的路径。因此，对于可能的路径，对应连边。最后不存在源点到汇点，就是不存在共振；最小割，就是最小炸掉水晶价值和。

发现题目所给的三位坐标很难计算，做如下处理：

>将一个点的坐标转化为二维坐标 $(x,y)$，每个点 $(x,y)$ 与如下点相邻：$(x+1,y+1),(x+2,y),(x+1,y-1),(x-1,y-1),(x-2,y),(x-1,y+1)$。三维坐标上向 $z$ 走一步，就是 $x+2$，向 $x$ 走一步，就是 $x-1,y+1$，向 $y$ 走一步，就是 $x-1,y-1$。

根据如上坐标，可以很方便算出点的颜色，用 $1$ 代表黄色，$2$ 代表红色，$3$ 代表绿色。得出函数：

$$\operatorname{color}(x,y)=\begin{cases}2\ \operatorname{abs}(x)\ \operatorname{mod}\ 3=0\\ 1\ \operatorname{abs}(x)\ \operatorname{mod}\ 3=1,x>0\\ 1\ \operatorname{abs}(x)\ \operatorname{mod}\ 3=2,x<0\\ 3\ \operatorname{abs}(x)\ \operatorname{mod}\ 3=1,x<0\\ 3\ \operatorname{abs}(x)\ \operatorname{mod}\ 3=2,x>0\end{cases}$$

还有就是为防止一个点被多次计算贡献，若是黄色，将权值赋在源点到它的边上，若是绿色，将权值赋在它到汇点的边上，若是红色，就只能拆点了。（没被赋上权值的边，容量是 $+\infty$）。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Dinic {
	public:
		typedef unsigned int TYPE;
		static const int maxn = 50005 * 2, inf = 0x7f7f7f7f, maxm = inf;
		class edge {
			public:
				int to, rev;
				TYPE flow;
				edge(int to, TYPE flow, int rev): to(to), flow(flow), rev(rev) {}
				edge() {}
		};
		vector<edge>vec[maxn];
		int h[maxn], cur[maxn], n, m, s, t;
		Dinic(int n, int m, int s, int t): n(n), m(m), s(s), t(t) {}
		Dinic() {}
		inline void Add_Edge(int from, int to, TYPE flow) {
			vec[from].push_back(edge(to, flow, vec[to].size()));
			vec[to].push_back(edge(from, 0, vec[from].size() - 1));
		}
		inline bool bfs() {
			int que[maxn], front = 0, back = -1;
			memset(h, inf, sizeof(h)), h[t] = 0;
			memset(cur, 0, sizeof(cur));
			for (que[++back] = t; front <= back;) {
				int u = que[front++];
				for (edge &e : vec[u]) {
					int &v = e.to;
					if (vec[v][e.rev].flow && h[v] == inf) {
						h[v] = h[u] + 1;
						que[++back] = v;
					}
				}
			}
			return h[s] != inf;
		}
		inline TYPE dfs(int u, TYPE flow) {
			if (u == t || !flow) {
				return flow;
			}
			TYPE res = 0;
			int siz = vec[u].size();
			for (int i = cur[u]; i < siz && flow; ++i) {
				cur[u] = i;
				edge &e = vec[u][i];
				int v = e.to;
				if (e.flow && h[v] + 1 == h[u]) {
					TYPE tmp = dfs(v, min(flow, e.flow));
					flow -= tmp, res += tmp;
					e.flow -= tmp, vec[v][e.rev].flow += tmp;
				}
			}
			if (!res) {
				h[u] = inf;
			}
			return res;
		}
		inline TYPE GetMaxFlow() {
			TYPE res = 0;
			while (bfs()) {
				TYPE tmp = 0;
				while ((tmp = dfs(s, inf))) {
					res += tmp;
				}
			}
			return res;
		}
		class Node {
			public:
				int x, y;
				Node(int x, int y): x(x), y(y) {}
				Node() {}
				bool operator<(const Node a)const {
					if (this->x != a.x) {
						return this->x < a.x;
					} else {
						return this->y < a.y;
					}
				}
		};
		Node A[maxn];
		map<Node, int>Map;
		inline int color(Node a) {
			int tmp = (abs(a.x)) % 3;
			if (tmp == 0) {
				return 2;
			} else if (tmp == 2) {
				if (a.x > 0) {
					return 3;
				} else {
					return 1;
				}
			} else {
				if (a.x > 0) {
					return 1;
				} else {
					return 3;
				}
			}
		}
		inline void Solve() {
			int N, val[maxn];
			cin >> N;
			this[0] = Dinic(N * 2 + 3, inf, 0, N * 2 + 2);
			for (int i = 1; i <= N; ++i) {
				int tmp1, tmp2, tmp3;
				cin >> tmp1 >> tmp2 >> tmp3 >> val[i];
				A[i].x = 2 * tmp3 - tmp1 - tmp2;
				A[i].y = tmp1 - tmp2;
				if (Map.find(A[i]) != Map.end()) {
					val[(*Map.find(A[i])).second] += val[i];
					val[i] = -1;
				} else {
					Map[A[i]] = i;
				}
			}
			TYPE sum = 0;
			for (int i = 1; i <= N; ++i) {
				int tmp = color(A[i]);
				if (!(~val[i])) {
					continue;
				}
				if (tmp == 1) {
					Add_Edge(s, i, val[i] * 10);
					sum += val[i] * 10;
					map<Node, int>::iterator it;
					if ((it = Map.find(Node(A[i].x - 1, A[i].y - 1))) != Map.end()) {
						Add_Edge(i, (*it).second, 1e9);
					}
					if ((it = Map.find(Node(A[i].x - 1, A[i].y + 1))) != Map.end()) {
						Add_Edge(i, (*it).second, 1e9);
					}
					if ((it = Map.find(Node(A[i].x + 2, A[i].y))) != Map.end()) {
						Add_Edge(i, (*it).second, 1e9);
					}
				} else if (tmp == 2) {
					Add_Edge(i, i + N, val[i] * 11);
					sum += val[i] * 11;
					map<Node, int>::iterator it;
					if ((it = Map.find(Node(A[i].x + 2, A[i].y))) != Map.end()) {
						Add_Edge(i + N, (*it).second, 1e9);
					}
					if ((it = Map.find(Node(A[i].x - 1, A[i].y - 1))) != Map.end()) {
						Add_Edge(i + N, (*it).second, 1e9);
					}
					if ((it = Map.find(Node(A[i].x - 1, A[i].y + 1))) != Map.end()) {
						Add_Edge(i + N, (*it).second, 1e9);
					}
				} else {
					Add_Edge(i, t, val[i] * 10);
					sum += val[i] * 10;
				}
			}
			printf("%.1lf\n", (double)(sum - GetMaxFlow()) / 10);
		}
};
Dinic Main;

int main() {
	ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr);
	Main.Solve();
	return 0;
}
```
别忘了可能有多块水晶在一个点，需特判一下，否则 $25\text{pts}$。
