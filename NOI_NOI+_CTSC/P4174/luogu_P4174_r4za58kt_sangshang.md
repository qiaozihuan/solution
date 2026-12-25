# Description

有 $n$ 个中转站，$m$ 个用户。

每个中转站都有一个使用费用 $P_i$。每个中转站要么建造，花费 $P_i$ 的钱；要么不建造，不花费。

每个用户，有三个属性 $A_i,B_i,C_i$。如果要满足他的要求，$A_i,B_i$ 这两个中转站就必须建造，同时，满足他可获得 $C_i$ 的钱。

# Solution

看到用户对中转站的依赖关系，可以想到最大权闭合子图。

将题目化成如下形式：

>有 $n+m$ 个物品，分成 $A,B$ 两类。$A$ 类价值为负，同时没有它所依赖的物品；$B$ 类价值为正，同时每个 $B$ 物品依赖两个 $A$ 物品。价值是指选择物品对总价值的影响。依赖是指：若 $a$ 依赖 $b$，若想选择 $a$ 必须带上 $b$。

这很明显是最大权闭合子图模板。

最大权闭合子图的定义：

>对于图 $G=(V,E)$，选出一个子图，$G'=(V',E'),V'\in V,E'\in E$，并且对于子图中的任意一点，都无法走出子图，则称 $G'$ 是 $G$ 的闭合子图。闭合子图中，点的权值和最大的就是最大权闭合子图。

题目中依赖关系很符合最大权闭合子图的定义。“*无法走出闭合子图*”就表示所依赖的点也一定被选中。

使用网络流求解。

>对于一个点 $u$，若权值 $val_u$ 为正，连边 $(s,u,val_u)$，（三元组分别表示起点，终点，容量）,并用一个 $sum$ 累记权值为正的点的权值和。否则连边 $(u,t,|val_u|)$。对于 $u$ 依赖 $v$，连边 $(u,v,+\infty)$。答案就是 $sum-$ 最大流（最小割）。

思考一下为什么这么做。对于点 $u$，若源点可到达 $u$，则表示选 $u$。考虑先将所有权值为正的点都选了，它们都是源点可到达的，应连边源点到它们，容量为价值。如果要废弃 $u$，应割掉源点到 $u$ 的边，同时，获得价值少了 $val_u$。对于依赖关系 $u\to v$，连边 $(u,v,+\infty)$。这样如果 $u$ 被选，即源点可到达 $u$，那 $v$ 源点也可到达，即 $v$ 也一定要选。若 $u$ 价值为负，连边 $(u,t,|val_u|)$。若被选了，即源点可到达 $u$，那必须割掉 $u\to t$ 的边，总价值 $-|val_u|$。最后，$sum$ 减最小割就是答案。

# Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Dinic {
	public:
		typedef int TYPE;
		static const int maxn = 55005, inf = 0x7f7f7f7f, maxm = inf;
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
						que[++back] = v;
						h[v] = h[u] + 1;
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
					TYPE tmp = dfs(v, min(flow, e.flow));
					flow -= tmp, res += tmp;
					e.flow -= tmp, vec[v][e.rev].flow += tmp;
				}
			}
			return res ? res : (h[u] = inf, res);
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
			this[0] = Dinic(N + M + 3, inf, 0, N + M + 2);
			TYPE sum = 0;
			for (int i = 1; i <= N; ++i) {
				int cost;
				cin >> cost;
				Add_Edge(i + M, t, cost);
			}
			for (int i = 1; i <= M; ++i) {
				int u, v, val;
				cin >> u >> v >> val;
				sum += val;
				Add_Edge(i, u + M, inf);
				Add_Edge(i, v + M, inf);
				Add_Edge(s, i, val);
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
