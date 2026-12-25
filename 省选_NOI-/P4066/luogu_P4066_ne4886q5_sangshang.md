# Description

两个 PACMAN 吃豆，每只 PACMAN 都只能向上走，或向右走。路径可以有交点但不能互相穿过。有 $n$ 个豆子，给出坐标，求最多一共吃多少豆子。

# Solution

“*路径可以交点但不能互相穿过*”这个条件明显是没用的。因为，任意一个有交叉的路径，都能转化为有交点但不交叉的路径。只要让一个 PACMAN 始终走在另一个 PACMAN 上方即可，而两种路径对求出答案没有影响。

现在问题就简单很多了。因为 PACMAN 只能向上或向右走，也就是说，若现在位置是 $(x_i,y_i)$，下一步的位置 $(x_i',y_i')$ 必须满足 $x_i'\ge x_i,y_i'\ge y_i$。

考虑费用流模型。以吃到一颗豆子为标准，建出 $n$ 组点，每组点分为入点和出点。从入点向出点连两条边，一条边费用为 $-1$，容量为 $1$，表示将豆子吃掉，费用为负主要是为了方便的实现最大费用最大流，最后答案取相数时即可。另一条边容量为 $+\infty$，费用为 $0$，表示经过这个豆子，这是因为路径可以有交点。

然后就一个套路了。将豆子按坐标排序，将每个豆子枚举一边,对于每个豆子，枚举它下一个可到的豆子，从他的出点向可到达豆子的入点连一条容量为 $+\infty$ 费用为 $0$ 的边，表示到达下一个豆子。注意因为起点和终点都可任选，所以要多建两个点用以限制流量，源点和汇点只和这两个点相连一条容量为 $2$ 费用为 $0$ 的边。而这两个点与每个豆子的入点或出点对应都要连一条容量为 $+\infty$ 的边。

但这样暴力建图明显会超时。考虑优化，如果从 $A$ 能到 $B$，从 $B$ 能到 $C$。那完全没必要连一条从 $A$ 到 $C$ 的边，因为跳过 $B$ 直接去吃 $C$ 一定不是更优的。具体的，对于每个豆子 $i$，从 $x_i$ 开始，优先按 $x$ 小的枚举，如果这个豆子纵坐标大于等于上个豆子纵坐标，即这个豆子上一个豆子可以到达，就跳过；否则，记录这个豆子纵坐标，并连边。

# C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Dinic {
	public:
		typedef int TYPE;
		static const int maxn = 2005 * 4, inf = 0x7f7f7f7f, maxm = inf;
		class edge {
			public:
				int to, rev;
				TYPE flow, cost;
				edge(int to, TYPE flow, TYPE cost, int rev): to(to), flow(flow), cost(cost), rev(rev) {}
				edge() {}
		};
		std::vector<edge>vec[maxn];
		TYPE dist[maxn], MinCost, MaxFlow;
		int cur[maxn], n, m, s, t;
		bool vis[maxn];
		Dinic(int n, int m, int s, int t): n(n), m(m), s(s), t(t),
			cur({0}), dist({0}), vis({false}), MinCost(0), MaxFlow(0) {}
		Dinic() {}
		inline void Add_Edge(int from, int to, TYPE flow, TYPE cost) {
			vec[from].push_back(edge(to, flow, cost, vec[to].size()));
			vec[to].push_back(edge(from, 0, -cost, vec[from].size() - 1));
		}
		inline bool SPFA() {
			int back = -1, front = 0;
			queue<int>que;
			std::memset(vis, false, sizeof(vis));
			std::memset(dist, inf, sizeof(dist));
			dist[t] = 0;
			std::memset(cur, 0, sizeof(cur));
			for (que.push(t), vis[t] = true; !que.empty();) {
				int u = que.front();
				que.pop();
				vis[u] = false;
				for (edge &e : vec[u]) {
					int v = e.to;
					if (vec[v][e.rev].flow && dist[v] > dist[u] + vec[v][e.rev].cost) {
						dist[v] = dist[u] + vec[v][e.rev].cost;
						if (!vis[v]) {
							que.push(v);
							vis[v] = true;
						}
					}
				}
			}
			return dist[s] != inf;
		}
		inline TYPE dfs(int u, TYPE flow) {
			if (u == t || !flow) {
				return flow;
			}
			vis[u] = true;
			int sz = vec[u].size();
			TYPE res = 0;
			for (int &i = cur[u]; i < sz && flow; ++i) {
				edge &e = vec[u][i];
				int v = e.to;
				if (e.flow && dist[v] + e.cost == dist[u] && !vis[v]) {
					TYPE Preflow = dfs(v, std::min(flow, e.flow));
					res += Preflow, flow -= Preflow, MinCost += (Preflow * e.cost);
					e.flow -= Preflow, vec[v][e.rev].flow += Preflow;
				}
			}
			return res;
		}
		inline TYPE Get_MCMF() {
			MaxFlow = 0;
			while (SPFA()) {
				TYPE res = 0;
				while ((res = dfs(s, inf))) {
					MaxFlow += res;
				}
			}
			return MaxFlow;
		}
		std::pair<TYPE, TYPE>Node[2005];
		inline void Solve() {
#define id(a,CLASS) (a+(CLASS*N))
			int N;
			scanf("%d", &N);
			this[0] = Dinic((N << 1) + 5, inf, 0, (N << 1) + 1);
			for (int i = 1; i <= N; ++i) {
				scanf("%d%d", &Node[i].first, &Node[i].second);
			}
			std::sort(Node + 1, Node + N + 1);
			int LimS = (N << 1) + 2, LimT = (N << 1) + 3;
			Add_Edge(s, LimS, 2, 0);
			Add_Edge(LimT, t, 2, 0);
			for (int i = 1; i <= N; ++i) {
				TYPE y = inf;
				for (int j = i + 1; j <= N; ++j) {
					if (Node[j].second >= y || Node[j].second < Node[i].second) {
						continue;
					}
					y = Node[j].second;
					Add_Edge(id(i, 1), id(j, 0), 2, 0);
				}
				Add_Edge(id(i, 0), id(i, 1), 1, -1);
				Add_Edge(id(i, 0), id(i, 1), 2, 0);
				Add_Edge(LimS, id(i, 0), 2, 0);
				Add_Edge(id(i, 1), LimT, 2, 0);
			}
			Get_MCMF();
			printf("%d\n", -MinCost);
		}
};
Dinic Main;

int main() {
	Main.Solve();
	return 0;
}
```
