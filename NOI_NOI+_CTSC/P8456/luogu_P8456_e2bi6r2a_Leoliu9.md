upd：2026.11.11，被大佬指出，补充了一点必要的证明。

---

虽然是紫题，其实题解不用这么冗长的，感觉大佬们的题解看完太耗眼睛了。

注意到任一点对在圆方树上有唯一路径，便于统计我们将其建出来。

不妨设 d 为 $1$，D 为 $2$，主要是方便用按位或统计。

同时出现 $1$ 和 $2$，非常困难。

那么正难则反，我们分类讨论只有全 $1$ 或全 $2$ 路径的点对。

- 只有全 $1$ 的路径。

  那么要求路径经过的每一个点双的组成边都只有 $1$ 边（不难反证）。
- 只有全 $2$ 路径显然是对称的。
- 既有全 $1$ 路径也有全 $2$ 路径。

  1. 那么两个点一定在一个点双中。

   > 证明：如果不在，那么其路径上的每个点双中都一定存在一条全 $1$ 路和一条全 $2$ 路，那么前一个点双走 $1$ 路，后一个点双走 $2$ 路就构造出一组反例。

  2. 这种情况存在，当且仅当点双中有且仅有两个点既连接 $1$ 边，也连接 $2$ 边。

  > 证明：首先起点和重点一定都连接了两种边。那如果有第三者或者其它节点连接了两种边呢？那么由起点经过这个第三点，再到重点，就是一条包含 $1$ 和 $2$ 的路径了，矛盾。充分性是显然的。

第三种情况可以单独处理每个点双。

前两种通过 dfs 计算每个 $1$ 边连通块和 $2$ 边连通块的大小 $sz$，点对数为 $\binom{sz}{2}$。

~没有孤立点的圆方树还是很好写的。~

难点主要在于在 tarjan 过程中记录点双的所有边。

---

给一个 hack（主要弥补原样例没有单边的缺陷）：

Input：
```
0
5 5
3 4 D
1 2 d
2 3 d
1 3 d
4 5 d
```
Output：
```
5
```

---

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 8e5+5, M = 2e6+5;
int _, n, m, dfn[N], low[N], tot, pstk[N], ptop, estk[N], etop, cnt, val[N], sb[M], used[M], ans, col[N], wvis[N], bvis[N];
vector<int> sccp[N], scce[N];
struct Edge {int u, v, col;}ed[M];
struct EdgeG {int v, w, id;};
vector<EdgeG> g[N];
struct EdgeT {int v, w;};
vector<EdgeT> t[N];

void tarjan(int u) {
	dfn[u] = low[u] = ++tot;
	pstk[++ptop] = u;
	for (auto [v, w, id] : g[u]) {
		if (!dfn[v]) {
			estk[++etop] = id;
			used[id] = 1;
			tarjan(v);
			low[u] = min(low[u], low[v]);
			if (low[v] == dfn[u]) {
				sccp[++cnt].push_back(u);
				do sccp[cnt].push_back(pstk[ptop]);
				while (pstk[ptop--] != v);
				do sb[estk[etop]] = cnt;
				while (estk[etop--] != id);
				while (estk[etop] == id)
					sb[estk[etop--]] = cnt;
			}
		}
		else {
			if (!used[id]) {
				estk[++etop] = id;
				used[id] = 1;
			}
			low[u] = min(low[u], dfn[v]);
		}
	}
}

int wdfs(int u) {
	wvis[u] = 1;
	int sz = (u <= n);
	for (auto [v, col] : t[u]) {
		if (col != 1 || wvis[v]) continue;
		sz += wdfs(v);
	}
	return sz;
}
int bdfs(int u) {
	bvis[u] = 1;
	int sz = (u <= n);
	for (auto [v, col] : t[u]) {
		if (col != 2 || bvis[v]) continue;
		sz += bdfs(v);
	}
	return sz;
}

signed main() {
	cin >> _ >> n >> m;
	for (int i = 1; i <= m; ++i) {
		int u, v, w; cin >> u >> v;
		char c; cin >> c, w = (c == 'D' ? 2 : 1);
		g[u].push_back({v, w, i});
		g[v].push_back({u, w, i});
		ed[i] = {u, v, w};
	}
	tarjan(1);
//	for (int i = 1; i <= m; ++i)
//		cout << ed[i].first << " " << ed[i].second << "  " << sb[i] << endl;
	for (int i = 1; i <= n; ++i)
		for (auto [j, w, id] : g[i])
			val[sb[id]] |= w;
	for (int i = 1; i <= cnt; ++i)
		for (int j : sccp[i]) {
			t[i+n].push_back({j, val[i]});
			t[j].push_back({i+n, val[i]});
		}
//	for (int i = 1; i <= cnt; ++i) {
//		cout << i << "  " << val[i] << endl;
//		for (int v : scc[i])
//			cout << v << " ";
//		cout << endl;
//	}
	for (int i = 1; i <= m; ++i)
		scce[sb[i]].push_back(i);
	for (int i = 1; i <= cnt; ++i) {
		if (val[i] != 3) continue;
		for (int v : sccp[i])
			col[v] = 0;
		for (int e : scce[i])
			col[ed[e].u] |= ed[e].col,
			col[ed[e].v] |= ed[e].col;
		int stcnt = 0;
		for (int v : sccp[i])
			if (col[v] == 3) stcnt++;
		if (stcnt == 2) ans++;
	}
	for (int i = 1; i <= n+cnt; ++i) {
		if (!wvis[i]) {
			int sz = wdfs(i);
			ans += sz*(sz-1)/2;
		}
		if (!bvis[i]) {
			int sz = bdfs(i);
			ans += sz*(sz-1)/2;
		}
	}
	cout << n*(n-1)/2-ans;
	return 0;
}
```
