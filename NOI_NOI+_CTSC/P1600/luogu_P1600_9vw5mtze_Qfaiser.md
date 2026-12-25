## solution

一道经典的树上问题，用 LCA 加树上差分加桶解决，据说弄懂了这题，树上差分加桶的题就没什么问题了。

我们统计每个观察员观察到的玩家，这个玩家是可以差分的。对于一个玩家要从 $u$ 到 $v$，可以把它拆成两段分开做，即 $u$ 到它们的 LCA 和 LCA 到 $v$。

先考虑前一段。可以把路径差分成 $1$ 个人从 $u$ 到根，$-1$ 个人从 LCA 的父亲走到根，降低问题的自由度。

这样每个观察员只能观察到子树内上来的玩家。记 $dep_i$ 表示结点 $i$ 的深度。对于两个节点 $i$ 和 $j$，当 $i$ 在 $j$ 的子树内，且能遇到，即满足 $s_i+dep_j-dep_i=w_j$，简化一下 $s_i-dep_i=w_j+dep_j$ 时，$i$ 才对 $j$ 有贡献。问题就转化成查子树内有多少结点的 $s_i-dep_i$ 等于 $w_j+dep_j$。

这个问题我们开个桶，对于树上的任何一个起点和终点，把其产生的贡献放在桶里面，回溯到子树根的时候再到桶里面查询结果。

对于 LCA 到 $v$ 这部分，看成从 $v$ 走到 LCA，每次时间减一，类似的差分再推个式子即可。

注意，如果路径起点或终点刚好为 LCA 且 LCA 处是可观察到运动员的，那么我们在上行统计过程中和下行统计过程中都会对该LCA产生贡献，这样就重复计数一次，要减掉。还有，我们数组下标可能为负，所以我们加上一个大数，相当于数组右移了一段。

更多细节可以参考[这里](https://www.cnblogs.com/lfyzoi/p/10221884.html)。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5;
vector<int> e[N], add1[N], add2[N], era1[N], era2[N];
int n, m, ans[N], w[N], dep[N], fa[N][25], b1[N*2], b2[N*2];
void dfs (int u, int F) {
	dep[u]=dep[F]+1;
	fa[u][0]=F;
	for (int i=1; i<=22; ++i)
		fa[u][i]=fa[fa[u][i-1]][i-1];
	for (int i:e[u])
		if (i!=F)
			dfs(i, u);
}
int lca (int x, int y) {
	if (dep[x]<dep[y])
		swap(x, y);
	for (int i=20, d=dep[x]-dep[y]; i>=0; --i)
		if ((d>>i)&1)
			x=fa[x][i];
	if (x==y)
		return x;
	for (int i=20; i>=0; --i)
		if (fa[x][i]!=fa[y][i])
			x=fa[x][i],
			y=fa[y][i];
	return fa[x][0];
}
void dfs2 (int u, int F) {
	int t1=b1[dep[u]+w[u]], t2=b2[dep[u]-w[u]+N];
	for (int i:e[u]) if (i!=F) dfs2(i, u);
	for (int i:add1[u]) b1[i]++;
	for (int i:add2[u]) b2[i+N]++;
	ans[u]+=b1[dep[u]+w[u]]-t1+b2[dep[u]-w[u]+N]-t2;
	for (int i:era1[u]) b1[i]--;
	for (int i:era2[u]) b2[i+N]--;
}
int main() {
	cin >> n >> m;
	for (int i=1, u, v; i<n; ++i)
		cin >> u >> v,
		e[u].push_back(v),
		e[v].push_back(u);
	for (int i=1; i<=n; ++i)
		cin >> w[i];
	dfs(1, 0);
	for (int u, v, Lca, dis; m--; ) 
		cin >> u >> v,
		Lca=lca(u, v), 
		dis=dep[u]+dep[v]-dep[Lca]*2,
		add1[u].push_back(dep[u]),
		era1[Lca].push_back(dep[u]),
		add2[v].push_back(dep[v]-dis),
		era2[Lca].push_back(dep[v]-dis),
		ans[Lca]-=(dep[Lca]+w[Lca]==dep[u]);
	dfs2(1, 0);
	for (int i=1; i<=n; ++i) 
		cout << ans[i] << ' ';
	return 0;
}
```
