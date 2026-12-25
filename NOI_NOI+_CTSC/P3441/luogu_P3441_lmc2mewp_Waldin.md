由于要在树上尽可能多地覆盖节点，所以可以贪心地让路径的伊始节点和终焉节点都是树上最边缘的两个节点——度数为 $1$ 的节点。

在这种策略下，容易发现，对于所有度数为 $1$ 的节点，最多只有 $2l$ 个节点会被覆盖；此时再把所有度数为 $1$ 的节点删除，发现对于这时新产生的一批度数为 $1$ 的节点，也最多只有 $2l$ 个节点会被覆盖。如此继续往下推导，会发现一直如此……

也就是说，利用不同批次度数为 $1$ 的节点，可以对树进行分层——不同批次度数为 $1$ 的节点位于不同层，有多少批就有多少层。毫无疑问，每层被覆盖的节点数除了不会超过 $2l$ 外，肯定也不可能超过这层的节点总数，所以每层被覆盖的节点数为这层的节点数与 $2l$ 的较小值，最终答案为每层被覆盖的节点数之和。

现在考虑如何用代码实现分层。容易发现，分层的过程其实就是多起点拓扑排序（Topological Sort）的过程。

算法的总时间复杂度为 $\text O(n)$。示例代码如下，该代码为洛谷 Luogu 全站最优解：
```cpp
#include <bits/stdc++.h>
using namespace std;

#define typeof(...) __decltype(__VA_ARGS__)
constexpr size_t MAXn = 1e6;

#ifndef _getchar_nolock
#define _getchar_nolock getchar_unlocked
#endif
class FastIn_Base {
public:
	template<typename _Ty>
	FastIn_Base& operator>>(_Ty& __restrict__ int_var) noexcept {
		int c; bool f;
		if (is_signed<_Ty>::value)
			f = false;
		while (!isdigit(c = _getchar_nolock()))
			if (is_signed<_Ty>::value && c == 45)
				f = true;

		int_var = c - 48;
		while (isdigit(c = _getchar_nolock()))
			int_var = int_var * 10 + (c - 48);

		if (is_signed<_Ty>::value && f)
			int_var = -int_var;
		return *this;
	}
};
#define intIn ((FastIn_Base) {})
#define cin intIn

template<size_t MAXPNT,
	size_t MAXEDGE>
class Graph {
private:
	class Edge {
	public:
		uint32_t tail, nxt;
	};

	class Point {
	public:
		uint32_t edge, deg;
	};

	uint32_t idx;

public:
	Point pnt[MAXPNT + 1];
	Edge edges[MAXEDGE + 1];

	void addEdge(const uint32_t u, const uint32_t v) noexcept {
		++idx;
		edges[idx] = (Edge){ v, pnt[u].edge };
		pnt[u].edge = idx;
		++pnt[v].deg;
	}

	Graph(const size_t pnt_amt = MAXPNT, const size_t edg_amt = MAXEDGE) noexcept : idx(0) {
		memset(pnt, 0x00, (pnt_amt + 1) * sizeof(*pnt));
		for (Graph::Edge* i = edges + edg_amt; i > edges; (i--)->nxt = 0);
	}
};

int main(void) noexcept {
	ios::sync_with_stdio(false);

	uint32_t n, l;
	cin >> n >> l;

	Graph<MAXn, 2 * (MAXn - 1)> g(n, 2 * (n - 1));
	for (auto i = n; --i;) {
		typeof(n)a, b;
		cin >> a >> b;
		g.addEdge(a, b);
		g.addEdge(b, a);
	}

	typeof(n)cnt[MAXn + 1],  // 第 i 层的节点数
		tier[MAXn + 1];  // 第 i 号节点所属层的编号
	memset(cnt, 0x00, (n + 1) * sizeof(*cnt));
	queue<typeof(n)> q;
	bitset<MAXn + 1> vis;

	for (typeof(n)i = 1; i <= n; ++i)
		if (g.pnt[i].deg == 1) {
			vis[i] = true;
			++cnt[tier[i] = 0];
			q.push(i);
		}

	while (!q.empty()) {
		#define u (q.front())
		for (typeof(n)i = g.pnt[u].edge; i; i = g.edges[i].nxt) {
			#define v (g.edges[i].tail)
			if (!vis[v] && --g.pnt[v].deg == 1) {
				vis[v] = true;
				++cnt[tier[v] = tier[u] + 1];
				q.push(v);
			}
			#undef v
		}
		#undef u
		q.pop();
	}

	typeof(n)ans = 0;
	l *= 2;
	for (typeof(n)i = 0; cnt[i]; ++i)
		ans += min(l, cnt[i]);
	cout << ans;
	return 0;
}
```
