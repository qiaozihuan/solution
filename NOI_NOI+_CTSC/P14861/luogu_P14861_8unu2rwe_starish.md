$dfs$ 生成树的应用。

## 题意
给定一张连通简单无向图，将所有顶点划分成若干个集合，使每个集合均为极小的偶连通块。

## 思路

先考虑树的情况。

将一棵大小为偶数的树任意选根。若存在一个非根节点，其子树大小为偶数，那么删除它与父亲之间的边，就能将整棵树分成两个大小均为偶数的连通块。

反之，若所有非根子树大小均为奇数，则树不能被分成两个偶连通块。因为将一棵树划分成两个连通部分，一定相当于删除一条边，而删除后其中一部分必然是某个非根子树，其大小为奇数。

我们希望把原图转化为若干棵满足上述性质的树。
对原图建立 DFS 生成树，同时维护当前尚未划分部分构成的树 g。

设遇到一条非树边 $(u,v)$，其中 $u$ 是 $v$ 的祖先，且 $v$ 已经退出 DFS、尚未被划分。设当前树上 $u$ 到 $v$ 的路径为 $u=p_0,p_1,\ldots,p_k=v.$

路径上除 $u$ 外，每个仍未划分的子树大小都为奇数，否则它早已在 DFS 退出时被取出。

暂时封锁 $v$，然后从 $p_{k-1}$ 开始向上依次收集。第一次得到的部分相当于 $\operatorname{subtree}(p_{k-1})-\operatorname{subtree}(v),$ 之后得到的部分同样是两个奇数子树之差，因此大小均为偶数。

中间部分全部取出后，利用原图中的边 $(u,v)$，将 $v$ 直接接到 $u$，继续维护一棵树即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 10, INF = 1e18;
int n, m, tot, vis[N], in[N], id[N], sz[N], fa[N];
vector<int> g[N], ans[N], adj[N];
void get(int x) {
	id[x] = 1;
	ans[tot].push_back(x);
	for (int v : g[x]) if (!id[v]) get(v);
}
void dfs(int x) {
	vis[x] = in[x] = sz[x] = 1;
	for (auto v : adj[x]) {
		if (!vis[v]) {
			fa[v] = x;
			g[x].push_back(v);
			dfs(v);
			sz[x] += sz[v];
		} else if (!in[v] && !id[v]) {
			id[v] = 1;
			for (int f = fa[v]; f != x; f = fa[f]) {
				++tot;
				get(f);
			}
			fa[v] = x, id[v] = 0;
			g[x].push_back(v);
		}
	}
	//sz 只用代表奇偶性即可，不用显式维护数值
	if (sz[x] % 2 == 0) ++tot, get(x);
	in[x] = 0;
}
signed main() {
	cin >> n >> m;
	for (int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		u++, v++;
		adj[u].push_back(v);
		adj[v].push_back(u);
	}
	dfs(1);
	cout << tot << '\n';
	for (int i = 1; i <= tot; i++) {
		cout << ans[i].size();
		for (auto x : ans[i]) {
			cout << ' ' << x - 1;
		}
		cout << '\n';
	}
	return 0;
}
```
