做法：圆方树上动态规划。

我们先建好圆方树。设 $f_{u, 0/1}$ 表示自己或自己父亲的圆点选的情况下 $u$ 子树的最大独立集。如果 $u$ 是圆点，则 $f_{u, k} = \sum_{v \in son_u}f_{v, k}$。最难的是处理方点的情况。

先讨论 $f_{u, 0}$。则代表其儿子，也就是环上除了 $u$ 的父亲的点都没有额外的限制。我们把这些点按照环上的顺序拿出来，问题就转化成序列问题，具体可见折叠框。

::::info[问题]
我们在把点拿出来之后，可以选一些点，另外的不选。变成序列之后，就变成有一个二元组序列 $(a_i, b_i)$，可以选一些不相邻的位置价值加上 $a_i$，剩下的价值加上 $b_i$，求价值的最大值。可以用简单动态规划解决。具体来说，我们设 $g_{i, 0/1}$ 为到 $i$ 位置为止，当前位置选或不选的最大价值。有 $g_{i, 0} = \max\{g_{i - 1, 1}, g_{i - 1, 0}\} + b_i$ 且 $g_{i, 1} = g_{i - 1, 0} + a_i$。在本题中 $a_i = f_{v, 1}$ 且 $b_i = f_{v, 0}$，$v$ 为 $u$ 的某一个儿子。
::::

对于 $f_{u, 1}$，说明 $u$ 的父亲强制选。把儿子都拿出来后强制不选第一个和最后一个儿子，其余同上。

::::success[代码]
```cpp
#include <bits/stdc++.h> 
using namespace std;
const int N = 2e5 + 7;
struct graph {
	int head[N] = {0}, ver[N << 1], nxt[N << 1], tot = 1;
	void add(int u, int v) {
		ver[++ tot] = v, nxt[tot] = head[u], head[u] = tot;
		ver[++ tot] = u, nxt[tot] = head[v], head[v] = tot;
	} 
}g1, g2;
int n, m, dfn[N], low[N], cnt, cnt1, st[N], tp, f[N][2], g[N][2];
vector<int> cl[N];
void tarjan(int u) {
	dfn[u] = low[u] = ++ cnt;
	st[++ tp] = u;
	for(int i = g1.head[u]; i; i = g1.nxt[i]) {
		int v = g1.ver[i];
		if(!dfn[v]) {
			tarjan(v); low[u] = min(low[u], low[v]);
			if(dfn[u] == low[v]) {
				cnt1 ++;
				for(int x = 0; x != v; tp --) {
					x = st[tp];
					cl[cnt1].push_back(x);
					g2.add(x, cnt1);
				}
				g2.add(cnt1, u);
			}
		} else low[u] = min(low[u], dfn[v]);
	}
}
void dfs(int u, int fa) {
	if(u <= n) f[u][1] ++;
	for(int i = g2.head[u]; i; i = g2.nxt[i]) {
		int v = g2.ver[i];
		if(v == fa) continue;
		dfs(v, u);
		if(u <= n) f[u][1] += f[v][1], f[u][0] += f[v][0];
	}
	if(u <= n) return ;
	for(int i = 0; i < cl[u].size(); i ++) {
		if(i) {
			g[i][1] = g[i - 1][0] + f[cl[u][i]][1];
			g[i][0] = max(g[i - 1][1], g[i - 1][0]) + f[cl[u][i]][0]; 
		} else g[i][1] = f[cl[u][i]][1], g[i][0] = f[cl[u][i]][0];
	}
	f[u][0] = max(g[cl[u].size() - 1][0], g[cl[u].size() - 1][1]);
	g[0][1] = -1e9;
	for(int i = 1; i < cl[u].size() - 1; i ++) {
		g[i][1] = g[i - 1][0] + f[cl[u][i]][1];
		g[i][0] = max(g[i - 1][1], g[i - 1][0]) + f[cl[u][i]][0]; 
	}
	f[u][1] = max(g[cl[u].size() - 2][0], g[cl[u].size() - 2][1]) + f[cl[u].back()][0];
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	cnt1 = n;
	for(int i = 1; i <= m; i ++) {
		int u, v; cin >> u >> v;
		g1.add(u, v);
	}
	int ans = 0;
	for(int u = 1; u <= n; u ++) 
		if(!dfn[u]) {
			tarjan(u), dfs(u, 0);
			tp --;
			ans += max(f[u][0], f[u][1]);
		}
	cout << ans;
	return 0;
}
```
::::
