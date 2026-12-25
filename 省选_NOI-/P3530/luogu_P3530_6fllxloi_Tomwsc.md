喵！

考虑先用差分约束进行刻画，图论建模。此时，观察建出来的图，发现限制一必然会构成强连通分量，限制二所连出的只能为单向边且边权为 $0$。因此，得到一个结论：强连通分量之间的边权只能为 $0$。基于此结论，各个强连通分量之间的答案便成为互不影响的了。

考虑 Tarjan 然后对于单独的强连通分量求出答案。因为在同一个强连通分量中，任意两点可以相互到达，且边权为 $1,-1,0$ 三种，所以答案即为任意两点的最短路径再加一。因为初始 $dis$ 等于 $0$ 且差分约束跑出来的答案是最大值。Floyed 求解这部分即可。

::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;
using ull = unsigned long long;
using uint = unsigned int;
using i128 = __int128;

using PII = pair<int, int>;
using PLL = pair<ll, ll>;

#define fi first
#define se second

#define rep(i, j, k) for (int i = (j); i < (k); i++)
#define rrep(i, j, k) for (int i = (j); i > (k); i--)
#define _rep(i, j, k, l) for (int i = (j); i < k; i += l)
#define _rrep(i, j, k, l) for (int i = (j); i > k; i -= l)
#define __rep(i, j, k) for (int i = (j); i <= (k); i++)
#define __rrep(i, j, k) for (int i = (j); i >= (k); i--)
#define ___rep(i, j, k, l) for (int i = (j); i <= k; i += l)
#define ___rrep(i, j, k, l) for (int i = (j); i >= k; i -= l) 

constexpr ll inf = (1ll << 62);
constexpr int N = 605;

template <typename T> void chkmax(T& a, T b) { a = max(a, b); }
template <typename T> void chkmin(T& a, T b) { a = min(a, b); }

int n, m1, m2, mapp[N][N], dis[N][N], tot, sc, dfn[N], low[N];
bool instack[N];
stack<int> st;
vector<vector<int>> scc(N), adj(N);

void Tarjan(int u) {
	dfn[u] = low[u] = ++tot;
	instack[u] = true;
	st.push(u);
	for (auto v : adj[u]) {
		if (!dfn[v]) {
			Tarjan(v);
			chkmin(low[u], low[v]);
		} else if (instack[v]) {
			chkmin(low[u], dfn[v]);
		}
	}
	if (dfn[u] == low[u]) {
		++sc;
		while (st.top() != u) {
			scc[sc].emplace_back(st.top());
			instack[st.top()] = false;
			st.pop();
		}
		scc[sc].emplace_back(u);
		instack[u] = false;
		st.pop();
	}
}

void solve() {
	cin >> n >> m1 >> m2;
	__rep(i, 1, n) {
		__rep(j, 1, n) {
			mapp[i][j] = INT_MAX;
		}
	}
	__rep(i, 1, n) mapp[i][i] = 0;
	rep(i, 0, m1) {
		int u, v;
		cin >> u >> v;
		adj[u].emplace_back(v);
		adj[v].emplace_back(u);
		chkmin(mapp[v][u], -1);
		chkmin(mapp[u][v], 1);
	}
	rep(i, 0, m2) {
		int u, v;
		cin >> u >> v;
		adj[v].emplace_back(u);
		chkmin(mapp[v][u], 0);
	}
	__rep(i, 1, n) {
		if (!dfn[i]) {
			Tarjan(i);
		}
	}
	int ans = 0;
	__rep(i, 1, sc) {
		for (auto u : scc[i]) {
			for (auto v : scc[i]) {
				dis[u][v] = mapp[u][v];
			}
		}
		for (auto k : scc[i]) for (auto u : scc[i]) for (auto v : scc[i]) {
			if (dis[u][k] == INT_MAX || dis[k][v] == INT_MAX) continue;
			chkmin(dis[u][v], dis[u][k] + dis[k][v]);
		}
		for (auto u : scc[i]) {
			if (dis[u][u] < 0) {
				cout << "NIE\n";
				return;
			}
		}
		int maxn = 0;
		for (auto u : scc[i]) for (auto v : scc[i]) {
			chkmax(maxn, dis[u][v]);
		}
		ans += maxn + 1;
	}
	cout << ans << "\n";
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int t = 1;
	// cin >> t;
	while (t--) {
		solve();
	}
	return 0;
}
```
::::
