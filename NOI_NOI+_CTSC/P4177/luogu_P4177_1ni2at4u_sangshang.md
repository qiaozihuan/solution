# Description

有 $n$ 个工作，$m$ 个机器。每个工作有一定收入，有它所需用到的机器，和对应用到机器的租金。机器可租可买。

# Solution

工作需要机器，因此考虑最小割求解。

>源点连工作，工作连机器，机器连汇点。从源点到汇点，经过工作和机器的路径上必须割掉至少一条边。割掉源点到工作的边，表示不做工作。割掉工作到机器的边，表示租机器。割掉机器到汇点的边，表示买机器。

>考虑一开始所有工作都做，可获得 $\sum_{i=1}^{n}x_i$ 的收入，$x$ 表示工作收入。之后计算最小割，无论是放弃工作，还是花销用于机器，都将从此基础上减去。

对于每个工作，连边源点到它，容量为工作收入。

如果割掉从源点到它的边，则表示放弃那工作。此时，此工作与源点不再联通，它所连的机器也不需要考虑是否因此工作购买或租用。否则，表示做工作。此时，源点可到达此工作，需考虑是将工作到机器的边割掉，表示租用机器；还是将机器到汇点的边割掉，表示买机器。

对于每个机器，从它到汇点连边，容量是购买机器的费用。

将此边割掉表示购买机器，此时，此机器不再能到达汇点，无论有多少工作因需要与此机器相连，都无需割掉工作到机器的边。否则，机器可到达汇点，需考虑放弃工作或租用机器。

对于每个需租用此机器的工作，连边工作到机器，容量为对应租金。

若没购买机器，机器一定可到达汇点；若做工作，源点一定可到达工作。此时就必须割掉工作到机器的边，表示租用机器。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Dinic {
	public:
		typedef int TYPE;
		static const int maxn = 1205 * 2, inf = 0x7f7f7f7f, maxm = inf;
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
				int &v = e.to;
				if (e.flow && h[v] + 1 == h[u]) {
					TYPE tmp = dfs(v, min(e.flow, flow));
					flow -= tmp, res += tmp;
					e.flow -= tmp, vec[v][e.rev].flow += tmp;
				}
			}
			return (res) ? (res) : (h[u] = inf, res);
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
		inline void Add_Edge(int from, int to, TYPE flow) {
			vec[from].push_back(edge(to, flow, vec[to].size()));
			vec[to].push_back(edge(from, 0, vec[from].size() - 1));
		}
		inline void Solve() {
			int N, M;
			cin >> N >> M;
			this[0] = Dinic(N + M + 5, inf, 0, N + M + 2);
			TYPE sum = 0;
			for (int i = 1; i <= N; ++i) {
				int x, t;
				cin >> x >> t;
				sum += x;
				Add_Edge(s, i, x);
				for (int j = 1; j <= t; ++j) {
					int which, cost;
					cin >> which >> cost;
					Add_Edge(i, which + N, cost);
				}
			}
			for (int i = 1; i <= M; ++i) {
				int cost;
				cin >> cost;
				Add_Edge(i + N, t, cost);
			}
			cout << sum - GetMaxFlow() << "\n";
		}
};
Dinic Main;

int main() {
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	Main.Solve();
	return 0;
}
```
