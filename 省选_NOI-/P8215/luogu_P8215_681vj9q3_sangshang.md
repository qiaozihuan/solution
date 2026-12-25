# Description

有 $n$ 个分组，每个分组有两人。每个人可选择愿意合作或不愿意合作，分别产生 $c_i$ 和 $d_i$ 的不满。若第 $i$ 人选愿意，但队友不愿意，又会产生 $e_i$ 的不满。只有两人都选愿意时，才能选择合作或不合作，否则只能不合作。

有 $m$ 个喜欢关系。如 $A$ 喜欢 $B$。如果 $A$ 没有和队友合作，且 $B$ 选择了“愿意”，$A$ 会有略微沮丧，产生 $a_i$ 的不满；如果 $A$ 表决了“不愿意”，但 $B$ 成功与队友合作，那么 $A$ 会羡慕嫉妒恨并产生 $b_i$ 的不满。

求最小不满总和。

# Solution

这题可以说是大多是网络流建模套路的综合。考虑最小割模型。做之前建议先做[小 M 的作物](https://www.luogu.com.cn/problem/P1361)。

为表示愿意或不愿意这种二选一的关系，使用“串联电路”。从源点向代表第 $i$ 人的点连一条容量为 $d_i$ 的边，将其割掉表示让第 $i$ 人选不愿意。从代表第 $i$ 人的点向汇点连一条容量为 $c_i$ 的边，将其割掉表示愿意。两条边必须且只会割掉其中一条边。

第 $i$ 人选择愿意时，源点可以到达代表他的点；选择不愿意时，代表他的点可到达汇点。据此性质，从代表第 $i$ 人的点向代表他的队友的点连一条容量为 $e_i$ 的边，表示他选愿意，但队友不愿意时多产生的不满。

现在的问题就是设计一种“开关”，表示是否合作。因为只有两人都愿意才能选择合作或不合作，否则只能不合作。所以对于第 $i$ 队，虚拟一个点，从此点向代表本队的两人的点分别连一条容量为 $+\infty$ 的边。从源点向此虚拟的点连一条容量为 $+\infty$ 的边，从此虚拟点向汇点连一条容量为 $+\infty$ 的边。注意，这里的 $+\infty$ 并不是绝对的无限，是可计算的，不过比题目中的数据规模大很多。这样，虽然一定要割掉两条容量为 $+\infty$ 中的一条，但不论在任意情况下，只要割掉其中一条就够了，又因为两边容量一样，所以并不影响求出最优解，只需要最后输出答案时减去此费用即可，这是本题建模比较新颖的一点。只有当本队两人都愿意时，才可选择割掉从虚拟点到汇点的边，表示合作，或割掉从源点到虚拟点的边，表示不合作；否则只能割掉从源点到虚拟点的边，表示不合作。

注意，要再虚拟一点，夹在表示是否合作的点与汇点的连边上，后面有关合作的边都与此点相连，为的是防止有关合作的边影响到代表队员的点，导致求出错误答案。

对于一个喜欢关系，$A$ 喜欢 $B$，当 $A$ 没有和队友合作时，代表合作的点可以到达汇点；当 $B$ 选择愿意时，源点可以到达代表 $B$ 的点。因此，从代表 $B$ 的点向 $A$ 所在分组代合作的点连容量为 $a_i$ 的边。同理，$B$ 成功合作时，源点可以到达 $B$ 所在分组代表合作的点，$A$ 选不愿意时，代表 $A$ 的点可以到达汇点。所以从 $B$ 所在分组代表合作的点，向代表 $A$ 的点连容量为 $b_i$ 的边。

最后求出的最小割，减去 $+\infty \times n$ 就是实际最小不满。记得开 `long long`。

# C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Dinic {
	public:
		typedef long long TYPE;
		static const int maxn = 5000 * 5, inf = 0x7f7f7f7f, maxm = inf;
		class edge {
			public:
				int to, rev;
				TYPE flow;
				edge(int to, TYPE flow, int rev): to(to), flow(flow), rev(rev) {}
				edge() {}
		};
		std::vector<edge>vec[maxn];
		int h[maxn], cur[maxn], n, m, s, t;
		Dinic(int n, int m, int s, int t): n(n), m(m), s(s), t(t),
			h({0}), cur({0}) {}
		Dinic() {}
		inline bool bfs() {
			std::memset(h, inf, sizeof(h));
			h[t] = 0;
			std::memset(cur, 0, sizeof(cur));
			int q[maxn], front = 0, back = -1;
			std::memset(q, 0, sizeof(q));
			for (q[++back] = t; front <= back;) {
				int u = q[front++];
				for (edge &e : vec[u]) {
					int v = (e.to);
					if (vec[v][e.rev].flow && h[v] == inf) {
						h[v] = h[u] + 1;
						q[++back] = v;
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
			int sz = vec[u].size();
			for (int &i = cur[u]; i < sz && flow; ++i) {
				edge &e = vec[u][i];
				int v = e.to;
				if (e.flow && h[v] + 1 == h[u]) {
					TYPE Preflow = dfs(v, std::min(e.flow, flow));
					flow -= Preflow, res += Preflow;
					e.flow -= Preflow, vec[v][e.rev].flow += Preflow;
				}
			}
			return res;
		}
		inline TYPE GetMaxFlow() {
			TYPE res = 0;
			while (bfs()) {
				TYPE Preflow = 0;
				while ((Preflow = dfs(s, inf))) {
					res += Preflow;
				}
			}
			return res;
		}
		inline void Add_Edge(int from, int to, TYPE flow) {
			vec[from].push_back(edge(to, flow, vec[to].size()));
			vec[to].push_back(edge(from, 0, vec[from].size() - 1));
		}
		inline void Solve() {
#define id(a,CLASS) (a+(CLASS)*(N))
#define Which(a) ((a-1)/2+1)
			int N, M;
			scanf("%d%d", &N, &M);
			this[0] = Dinic((N << 2) + 2, inf, 0, (N << 2) + 1);
			for (int i = 1; i <= (N << 1); ++i) {
				int c, d, e;
				scanf("%d%d%d", &c, &d, &e);
				Add_Edge(id(Which(i), !(i & 1)), t, c);
				Add_Edge(s, id(Which(i), !(i & 1)), d);
				Add_Edge(id(Which(i), !(i & 1)), id(Which(i), (i & 1)), e);
			}
			for (int i = 1; i <= N; ++i) {
				Add_Edge(s, id(i, 2), inf);
				Add_Edge(id(i, 3), t, inf);
				Add_Edge(id(i, 2), id(i, 3), inf);
				Add_Edge(id(i, 2), id(i, 0), inf);
				Add_Edge(id(i, 2), id(i, 1), inf);
			}
			for (int i = 1; i <= M; ++i) {
				int A, B, a, b;
				scanf("%d%d%d%d", &A, &B, &a, &b);
				Add_Edge(id(Which(B), !(B & 1)), id(Which(A), 3), a);
				Add_Edge(id(Which(B), 3), id(Which(A), !(A & 1)), b);
			}
			printf("%lld\n", GetMaxFlow() - (long long)inf * N);
		}
};
Dinic Main;

int main() {
	Main.Solve();
	return 0;
}
```
