第一问不详细讲了，缩点后跑拓扑排序即可。

提供第二问一种或许更加好想的思路（不过最终的做法是类似的）：

首先考虑如果是一个外向树怎么做。

一种思路是叶子全部连根，易证答案不可能小于这个方案，但是这会导致有些节点之间有两条路径。

问题出在一个非根节点内可能有两个叶子，如果它们都连出这个子树，则会造成这个点到它父亲有不止一条路径。

因此一个子树内至多连出去一条边，多余的边就连向这个子树的根（或者更深的节点）即可，修改后并未改变操作次数（仍是叶子节点个数），因此正确性显然。

接着考虑有连通块怎么做，观察样例可以发现，如果一个节点到根的路径上存在两个节点属于同一个强连通分量，则这个节点不能连到深度浅于它们的节点，否则会导致有节点之间的路径数超过一（分类讨论即可证明满足此条件就能合法，读者自证不难）。

基于如上性质，我们发现我们一定会贪心的连接深度尽可能小的节点（所有限制都是限制深度小于等于某值，而如果合法的话，换到祖先一定不劣）。

于是就做完了，你做一遍 dfs，对于每个节点，限制一下它内部只能有一个节点连到深度小于它的节点，如果一个节点是一个强连通分量中深度最浅的，且它的子树内没有点连向了更浅的节点，则这个点必然要连出，然后还要满足上一段的限制即可。

哦，对了，在此做法中 dfs 序和深度是等价的，因此我为了方便实现用了 dfs 序。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using un = unsigned;
using ll = long long;
using ull = unsigned long long;
using db = double;
using ldb = long double;
using lll = __int128;
using ulll = unsigned __int128;

const int N = 1e5 + 5;
int n, m, r, fa[N], tot, dfn[N], low[N], mn[N], ins[N], top, stk[N], cnt[N], id, bl[N], in[N];
vector<int> e[N], g[N];
#define pii pair<int, int>
#define fir first
#define sec second
vector<pii> ans;

void tarjan(int u) {
	low[u] = dfn[u] = ++tot;
	stk[++top] = u;
	ins[u] = 1;
	for (int v : e[u])
		if (!dfn[v]) {
			fa[v] = u;
			tarjan(v);
			low[u] = min(low[u], low[v]);
		} else if (ins[v]) low[u] = min(low[u], dfn[v]);
	if (low[u] == dfn[u]) {
		++id;
		do {
			bl[stk[top]] = id;
			ins[stk[top]] = 0;
			--top;
			++cnt[id];
		} while (stk[top + 1] != u);
	}
}

void solve(int u, int lim) {
	dfn[u] = ++tot;
	int f = e[u].empty();
	for (int v : e[u])
		if (!dfn[v]) {
			solve(v, lim);
			if (mn[v] < dfn[u]) lim = dfn[u];
			mn[u] = min(mn[u], mn[v]);
			if (bl[v] == bl[u]) f = 1;
		}
	f &= mn[u] >= dfn[u];
	if (f && fa[u] && bl[u] != bl[fa[u]]) {
		int t = fa[u];
		while (fa[t] && dfn[fa[t]] >= lim && bl[t] != bl[fa[t]]) t = fa[t];
		mn[u] = dfn[t];
		ans.push_back({ u, t });
	}
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m >> r;
	for (int i = 1, u, v; i <= m; ++i) {
		cin >> u >> v;
		e[u].push_back(v);
	}
	tarjan(r);
	memset(dfn, 0, sizeof dfn);
	memset(mn, 63, sizeof mn);
	solve(r, 1);
	for (int u = 1; u <= n; ++u)
		for (int v : e[u]) {
			if (bl[v] != bl[u]) {
				g[bl[v]].push_back(bl[u]);
				++in[bl[u]];
			}
		}
	queue<int> q;
	for (int i = 1; i <= id; ++i)
		if (!in[i])
		 	q.push(i);
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (int v : g[u]) {
			cnt[v] += cnt[u];
			if (!--in[v]) q.push(v);
		}
	}
	for (int i = 1; i <= n; ++i) cout << cnt[bl[i]] << ' ';
	cout << '\n';
	cout << ans.size() << '\n';
	for (auto it : ans) cout << it.fir << ' ' << it.sec << '\n';
	return 0;
}
```
:::
