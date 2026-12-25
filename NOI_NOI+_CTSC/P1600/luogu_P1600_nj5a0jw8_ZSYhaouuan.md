题目概括意思为：有 $m$ 个玩家，在大小为 $n$ 的树上跑步，有起点和终点。每个点上有一个观察员，有一个观察时间。求每一个观察员在当前节点的观察时间所能观察到的人数。

题目还是比较容易理解的。

那我们如何去做呢？

首先我们要弄清玩家的跑步路线是什么。在树上，有起点和终点，我们很容易想到最近公共祖先。

具体来讲，路径就是从起点到最近公共祖先到终点的过程。

很明显可以分成两个部分：起点到最近公共祖先，最近公共祖先到终点。这个我们一会再讲。

先看观察员。很明显，就这个数据范围，我们不可能模拟的，那该怎么做呢？

刚刚提到有两个部分，我们先从第一部分分析：即起点到最近公共祖先，这一段路径和观察员能观察到的位置有什么关系？

就可以借着样例，画棵树，然后研究。可以看出来：观察员的深度加上观察员的观察时间的值为玩家起点深度，那么就可以被观察到。

然后再观察第二部分：最近公共祖先到终点。

照葫芦画瓢，仍然可以研究深度和时间的关系：观察员的深度减上观察员的观察时间的值为玩家起点深度，可以观察到。

注意：两者唯一区别就是加和减。

那么，只要把第一部分和第二部分的满足数量加起来，就是最终答案了。

由于我们不需要明确知道每个玩家的起点深度和观察员观察时间：事实上，只需要知道他们的和和差即可，然后计数。

这就用桶计数即可！这样就无需遍历所有的玩家信息，效率大大提升。

不过仍需要注意，编码时，要注意桶的标记的挂上去，一定要记得取下来！！！

所以，这是一道最近公共祖先，树上差分，桶计数的一道题，要注意的细节还蛮多的。

代码如下：


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll maxn = 3e5+10;
vector<ll> add1[maxn], add2[maxn], era1[maxn], era2[maxn];
ll m1[2 * maxn], m2[2 * maxn];
vector<ll> G[maxn];
ll n, m;
ll ans[maxn], w[maxn], dep[maxn], fa[maxn][25];
void dfs(ll u, ll f, ll d) {
	dep[u] = d;
	fa[u][0] = f;
	for (ll i = 1; i <= 22; i++) {
		fa[u][i] = fa[fa[u][i - 1]][i - 1];
	}
	for (auto y : G[u]) {
		if (y != f) dfs(y, u, d + 1);
	}
	return;
}
ll lca(ll x, ll y) {
	if (dep[x] < dep[y]) swap(x, y);
	for (ll i = 20; i >= 0; i--) {
		if (dep[x] - (1 << i) >= dep[y]) x = fa[x][i];
	}
	if (x == y) return x;
	for (ll i = 20; i >= 0; i--) {
		if (fa[x][i] != fa[y][i]) x = fa[x][i], y = fa[y][i];
	}
	return fa[x][0];
}
void dfs2(ll u, ll f) {
	ll t1 = m1[dep[u] + w[u]], t2 = m2[dep[u] - w[u] + maxn];
	for (auto v : G[u]) if (v != f) dfs2(v, u);
	for (auto &a1 : add1[u]) m1[a1]++;
	for (auto &a2 : add2[u]) m2[a2 + maxn]++;
	ans[u] += m1[dep[u] + w[u]] - t1 + m2[dep[u] - w[u] + maxn] - t2;
	for (auto &e1 : era1[u]) m1[e1]--;
	for (auto &e2 : era2[u]) m2[e2 + maxn]--;
	return;
}
int main() {
	cin >> n >> m;
	for (ll i = 1; i <= n - 1; i++) {
		ll u, v;
		cin >> u >> v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	for (ll i = 1; i <= n; i++) cin >> w[i];
	dfs(1, 0, 1);
	for (ll i = 1; i <= m; i++) {
		ll u, v;
		cin >> u >> v;
		ll p = lca(u, v);
		ll dis = dep[u] - dep[p] + dep[v] - dep[p];
		add1[u].push_back(dep[u]);
		era1[p].push_back(dep[u]);
		add2[v].push_back(dep[v] - dis);
		era2[p].push_back(dep[v] - dis);
		if (dep[p] + w[p] == dep[u]) ans[p]--;
	}
	dfs2(1, 0);
	for (ll i = 1; i <= n; i++) cout << ans[i] << " ";
	return 0;
}
```

总结：考思维含量的题，但最近公共祖先部分都是模板。
