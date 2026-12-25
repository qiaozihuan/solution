细胞：驻波恩偶挨批膜你赛不会做蓝题。

观察到一个性质：走到某个点 $u$ 时所有权值大于 $h_u$ 的点都已经被删除。

然后考虑 dp，记 $f_u$ 表示当前在点 $u$，继续往后走直到最后最多能走多少条边，转移是 trivial 的，枚举下一步移动到的点 $v$，$f_u \gets f_v + \mathrm{dist}(u,v)$，要求点 $v$ 能从 $u$ 只经过权值不大于 $h_u$ 的节点到达，换言之，能转移到 $u$ 的节点是删掉权值大于等于 $u$ 的点后 $u$ 所在的连通块。权值从小往大枚举点转移，相当于每次把一个点从删除恢复，合并若干个连通块。时间复杂度 $\mathcal O(n^2)$。

发现这个 dp 难以优化了。考察其过程，发现按照点权排序之后不停合并连通块，转移形成一个类似 kruskal 重构树的形态，具体而言，把点权从小往大排序，依次枚举，合并当前点周围的若干个连通块，并在新树上以它作为这几个连通块新树上的根的父亲。那么 dp 的转移相当于从根不停往下跳子孙，我们的 dp 转移式 $f_u \gets f_v + \mathrm{dist}(u,v)$ 在新树上即为要求 $v$ 是 $u$ 的祖先。我们考察一条祖孙链上从上往下三个点 $v_0,v_1,u$，注意到 $u$ 从 $v_1$ 转移一定不劣于从 $v_0$ 转移，证明是简单的，因为原树上显然有 $\mathrm{dist}(v_0,v_1)+\mathrm{dist}(v_1,u) \ge \mathrm{dist}(v_0,u)$。所以可以直接丢弃 dp，一个点 $u$ 的 $f$ 值一定是不停跳父亲转移得到的，可以 DFS 一遍求出，然后做完了，只需要并查集和 LCA，这里使用树剖，时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 2e5 + 10;
int n, pos[N], H[N]; vector<int> G[N], vec[N];

int dfn[N], top[N], depth[N], pa[N], dfntot = 0, sz[N], hson[N];
void DFS1(int u, int f) {
	depth[u] = depth[f] + 1; pa[u] = f; sz[u] = 1;
	for (int v : G[u]) if (v != f) {
		DFS1(v, u); sz[u] += sz[v]; if (sz[v] > sz[hson[u]]) hson[u] = v;
	} return ;
}
void DFS2(int u, int f) { dfn[u] = ++ dfntot;
	if (hson[u]) { top[hson[u]] = top[u]; DFS2(hson[u], u); }
	for (int v : G[u]) if (v != f && v != hson[u]) {
		top[v] = v; DFS2(v, u);
	} return ;
}
int LCA(int u, int v) {
	while (top[u] != top[v]) {
		if (depth[top[u]] < depth[top[v]]) swap(u, v);
		u = pa[top[u]];
	} return (depth[u] < depth[v] ? u : v);
}
int dist(int u, int v) { return depth[u] + depth[v] - 2 * depth[LCA(u, v)]; }
int fa[N]; int Find(int x) { return (fa[x] == x ? x : fa[x] = Find(fa[x])); };

LL Ans = 0;
void DFS3(int u, LL res) {
	Ans = max(Ans, res); for (int v : vec[u]) DFS3(v, res + dist(u, v));
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i ++) cin >> H[i], pos[H[i]] = i, fa[i] = i; 
	for (int i = 1, u, v; i < n; i ++) cin >> u >> v, G[u].push_back(v), G[v].push_back(u);
	top[1] = 1; DFS1(1, 0); DFS2(1, 0);
	for (int i = 1; i <= n; i ++) {
		for (int v : G[pos[i]]) if (H[v] < i) 
			vec[pos[i]].push_back(Find(v)), fa[Find(v)] = pos[i]; 
	} DFS3(Find(1), 0); cout << Ans << "\n";
	return 0;
}
```
