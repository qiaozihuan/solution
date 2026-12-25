## 前言

本文中有三棵树，一棵是原树，一棵是并查集，一棵是脑海中的经过缩点的树。我们钦定了第一棵树和第三棵树的根都是 $1$。阅读本文时应当弄清楚现在在讨论哪棵树。

## 基本思路

注意到一次操作 $1$ 会形成一个根为 $v$ 的菊花状物，且后续无论如何操作，这个菊花状物里的所有点总是在同一个菊花状物里。于是可以将一次操作 $1$ 看作一次合并操作，使用并查集（一个集合看作一个菊花，集合的根看作菊花的根），将需要合并的点都合并入点 $v$ 的集合，并在树上只保留 $v$，将并入的点删去（我们在实际上不需要这样做，只是在脑海中这样理解，就是前言中提到的第三棵树）。比如样例中，我们将 $1,3,4,5$ 缩入 $2$，新集合的根为 $2$，将 $1,3,4,5$ 从树中删去。

有一个直观的性质：元素个数大于 $1$ 的集合一定是叶子（在第三棵树中）。

还容易发现这样的合并拥有某种“距离不变性”，即：

1. 在操作到某一阶段时，如果树上两点不在同一个集合中，那么**此时**这两点的距离就等于**初始**树上两点的距离。
2. 任一时刻，一点到**其所在集合的根**的距离等于初始树上二者距离。

因此在查询时，找到 $s$ 所处集合，利用距离不变性 $1$ 可求出其与集合**外**部点的最大距离；而通过在并查集中搞一些操作，就能求 $s$ 与集合**内**点的最大距离。

## 具体实现

### 在查询时求 $s$ 到集合内点的最大距离

在并查集中，维护每个集合的根到集合内其他点距离的**最大值** $d_1$ 和**非严格次大值** $d_2$。那么：

- 如果 $s$ 为所在集合的根，那么答案就是 $d_1$；
- 如果 $s$ 不是集合的根（即已在第三棵树上删去），记它到根的距离是 $d$。
  - 若 $d = d_1$，则答案为 $d_2 + d$；
  - 若 $d \not = d_1$，则答案为 $d_1 + d$。

上面第二种情况的 $d$ 如何求？利用距离不变性 $2$，设根为 $r$，只需在原树（第一棵树）上求 $r$ 与 $s$ 的距离即可，而这仅需要树上前缀和与 LCA（我用树剖求的）。

### 在查询时求 $s$ 到集合外点的最大距离

先是预处理。

在原树上对于每个点 $x$，使用换根 dp 求出以它为树根时，它到每个儿子的子树内点的最大距离，并将它们全都塞入 $x$ 的 `multiset`。

合并时会把 `multiset` 中已经缩入集合 $x$ 内的儿子对应的值删去。这样 `multiset` 中存的始终是 $x$ 与集合外点的距离（具体见合并的实现）。

这样在查询时，找到 $s$ 所在集合的根 $r$，只需在 $r$ 的 `multiset` 中找最大值，并加上 $s$ 与 $r$ 的距离即是答案。

### 合并的实现

根据合并对象 $(u, v)$ 在第三棵树中的位置可分出下面 $4$ 种情况。

1. $v$ 已经被删去，那么此次合并不产生影响，是无效的。
2. $v$ 未被删去且是叶子，$u$ 不在集合 $v$ 中，这种情况同样是无效的。
3. $v$ 未被删去且是叶子，$u$ 在集合 $v$ 中（已删去），合并有效，且合并后整棵树变成一个菊花，缩为一点 $v$。
4. $v$ 未被删去且不是叶子，那么无论 $u$ 如何，合并总有效。

因此只需管 $3,4$。$3$ 是容易的，暴力合并所有点即可，并打上标记表示整棵树（第三棵）已经缩为一个点，后续的所有合并都是无效的，所有查询都是集合内部的。这样暴力合并只会进行一次，所以显然不会炸复杂度。

主要难点是 $4$。先考虑怎么获得需要合并的点。求出 $u, v$ 的 LCA（第一棵树上的），记为 $f$。

- 如果 $f \not = v$，那么 $u$ 不在 $v$ 的（第一棵树上）子树内，需要合并的就是 $v$ 子树中所有点。
- 如果 $f = v$，那么 $u$ 在 $v$ 的子树内，至于具体在哪一个儿子内，需要枚举 $v$ 的儿子 $w$，并求 $w$ 与 $u$ 的 LCA，如果某个 $lca(w, u) = w$，那么 $u$ 就是在 $w$ 的子树内。

合并时从 $v$ 开始暴力 dfs 到每个点（在第三棵树上），注意不要走到 $u$ 所在的子树中，将扫到的每个点都合并入 $v$，用并查集维护即可，对于 $v$ 的 `multiset`，将除了 $u$ 所在子树的儿子的值全都删去。由于每个点最多被 dfs 到 $1$ 次（因为一但搜索到就合并入其它点，后面不会再扫到了），所以这样依旧是 $O(n)$ 的。

至于上面关于 $f$ 的讨论的第二种情况，我们枚举了 $v$ 的儿子，实际上就是枚举边 $(v, w)$。对于每条边，我们最多枚举到两次。因为只有有效合并 $4$ 时才会进行枚举，而不妨设第一次枚举到该边是在枚举 $v$ 的儿子，如果 $u$ 不在 $w$ 的子树中，那么该边会被合并，然后就再也不会被枚举到了。如果 $u$ 在 $w$ 的子树中，那么这一次不会被合并，但是下一次的有效合并 $4$ 一定是在枚举 $w$ 的儿子，如果该边被合并了那么后面不会再枚举到了，如果仍未合并那么此时 $v, w$ 都是叶子，后面也不会有合并 $4$ 了。因此一条边 $(v, w)$ 最多枚举到 $2$ 次，因此这样枚举的总复杂度也是 $O(n)$。

:::info[4.53kB 优秀史山代码，欢迎查锅]
```cpp
#include <bits/stdc++.h>
#define pll pair <ll, ll>
using namespace std;

typedef long long ll;
const int N = 5e5 + 5;
const ll INF = 0x3f3f3f3f3f3f3f3f;
struct edge{
	int v;
	ll w;
};
int n, Q, fa[N], cs[N], dep[N], siz[N], son[N], top[N];
ll sum[N];
pll f[N], g[N];
bool isl[N];//是否是叶子
vector <edge> G[N];
multiset <ll> rs[N];

namespace dsu{ //并查集
	int fa[N];
	pll d[N];
	int getfa(int x){
		if(x == fa[x]) return x;
		return fa[x] = getfa(fa[x]);
	}
}

namespace TCP{ //树剖板子
	void dfs1(int u){
		dep[u] = dep[fa[u]] + 1;
		siz[u] = 1;
		for(edge e : G[u]){
			if(e.v == fa[u]) continue;
			sum[e.v] = sum[u] + e.w;
			dfs1(e.v);
			siz[u] += siz[e.v];
			if(!son[u] || siz[e.v] > siz[son[u]]) son[u] = e.v;
		}
	}
	void dfs2(int u, int tp){
		top[u] = tp;
		if(son[u]) dfs2(son[u], tp);
		for(edge e : G[u]){
			if(e.v == fa[u] || e.v == son[u]) continue;
			dfs2(e.v, e.v);
		}
	}
	int lca(int u, int v){
		while(top[u] != top[v]){
			if(dep[top[u]] < dep[top[v]]) swap(u, v);
			u = fa[top[u]];
		}
		return dep[u] > dep[v] ? v : u;
	}
	ll dis(int u, int v){
		int t = lca(u, v);
		return sum[u] + sum[v] - 2ll * sum[t];
	}
}

pll mer(pll a, pll b){
	ll x[5] = {a.first, a.second, b.first, b.second};
	sort(x, x + 4);
	return make_pair(x[3], x[2]);
}
//下面的 dfs1, dfs2 是换根 dp
void dfs1(int u, int F){
	fa[u] = F;
	for(edge e : G[u]){
		if(e.v == F) continue;
		dfs1(e.v, u);
		ll t1 = e.w + f[e.v].first, t2 = e.w + f[e.v].second;
		f[u] = mer(make_pair(t1, t2), f[u]);
	}
}
void dfs2(int u){
	vector <edge> son;
	vector <pll> pre;
	for(edge e : G[u]){
		int v = e.v;
		ll w = e.w;
		if(v == fa[u]) continue;
		son.emplace_back(e);
		if(!cs[u]) pre.emplace_back(make_pair(f[v].first + w, f[v].second + w));
		else if(cs[u] > 0) pre.emplace_back(mer(pre[cs[u] - 1], make_pair(f[v].first + w, f[v].second + w)));
		cs[u]++;
	}
	if(!cs[u]) return isl[u] = 1, void();
	if(cs[u] == 1){
		for(edge e : G[u]){
			if(e.v == fa[u]) continue;
			g[e.v] = make_pair(g[u].first + e.w, g[u].second + e.w);
			dfs2(e.v);
		}
		return;
	}
	vector <pll> suf(cs[u]);
	suf[cs[u] - 1] = make_pair(f[son[cs[u] - 1].v].first + son[cs[u] - 1].w, f[son[cs[u] - 1].v].second + son[cs[u] - 1].w);
	for(int i = cs[u] - 2; i >= 0; i--)
		suf[i] = mer(suf[i + 1], make_pair(f[son[i].v].first + son[i].w, f[son[i].v].second + son[i].w));
	int now = 0;
	for(edge e : G[u]){
		int v = e.v;
		ll w = e.w;
		if(v == fa[u]) continue;
		pll tmp;
		if(!now) tmp = suf[1];
		else if(now == cs[u] - 1) tmp = pre[now - 1];
		else tmp = mer(pre[now - 1], suf[now + 1]);
		g[v] = mer(make_pair(tmp.first + w, tmp.second + w), make_pair(g[u].first + w, g[u].second + w));
		dfs2(v);
		now++;
	}
}
void dfsm(int u, int rt, ll s, int lst){ //合并
	dsu::fa[u] = rt;
	dsu::d[rt] = mer(dsu::d[rt], make_pair(dsu::d[u].first + s, dsu::d[u].second + s));
	for(edge e : G[u]){
		int v = e.v;
		ll w = e.w;
		if(v == lst || dsu::getfa(v) != v) continue; //我认为此处 if 中的第二个判断时必要的，保证了删去的点不会二次访问。但是加上甚至比不加更慢了
		if(rt == u){
			if(v == fa[u]) rs[u].erase(g[u].first);
			else rs[u].erase(f[v].first + w);
		}
		dfsm(v, rt, s + e.w, u);
	}
}

int main(){

	ios :: sync_with_stdio(false);
	cin >> n;
	for(int i = 1, u, v, w; i < n; i++){
		cin >> u >> v >> w;
		G[u].emplace_back((edge){v, w});
		G[v].emplace_back((edge){u, w});
	}
	for(int i = 1; i <= n; i++){
		dsu::fa[i] = i, dsu::d[i] = make_pair(0, -INF);
		f[i] = g[i] = make_pair(0, -INF);
	}
	dfs1(1, 0);
	dfs2(1);
	TCP::dfs1(1);
	TCP::dfs2(1, 1);
	for(int i = 1; i <= n; i++){
		for(edge e : G[i]){
			int v = e.v;
			if(v != fa[i]) rs[i].insert(f[v].first + e.w);
			else rs[i].insert(g[i].first);
		}
	}
	cin >> Q;
	int opt, x, y;
	bool isf = 0;
	ll f1, f2;
	while(Q--){
		cin >> opt >> x;
		if(opt == 1){
			cin >> y;
			if(isf) continue;
			int r = dsu::getfa(y);
			if(isl[r]){
				if(r != y) continue;
				if(dsu::getfa(x) != r) continue;
				isf = 1;
				for(int i = 1; i <= n; i++) dsu::fa[i] = y;
				f1 = mer(f[y], g[y]).first, f2 = mer(f[y], g[y]).second;
				continue;
			}
			if(TCP::lca(x, y) != y) dfsm(y, y, 0, fa[y]);
			else{
				int p = -1;
				for(edge e : G[y]){
					int v = e.v;
					if(v == fa[y]) continue;
					if(TCP::lca(v, x) == v){
						p = v;
						break;
					}
				}
				dfsm(y, y, 0, p);
			}
			isl[y] = 1;
		}
		else{
			if(isf){
				ll d = TCP::dis(x, dsu::getfa(x));
				if(d == f1) cout << d + f2 << '\n';
				else cout << d + f1 << '\n';
				continue;
			}
			int r = dsu::getfa(x);
			ll ans = 0;
			if(r == x) ans = max(ans, dsu::d[r].first);
			else{
				ll tmp = TCP::dis(r, x);
				if(dsu::d[r].first == tmp) ans = max(ans, dsu::d[r].second + tmp);
				else ans = max(ans, dsu::d[r].first + tmp);
			}
			auto it = rs[x].end();
			it--;
			ans = max(ans, *it);
			cout << ans << '\n';
		}
	}

	return 0;
}
```
:::

## 一些说明

写完本文发现好像完全不用 `multiset`。

另外，换根 dp 的 `dfs2` 时，要采用前后缀合并的方式，因为最大值、次大值运算显然不支持撤销。

感觉数据可能比较水，复杂度有小问题的貌似也不好卡，并且细节上小错误也卡不掉。因此欢迎前来鞭打我的代码。

看不懂的欢迎评论区问，觉得方法不好的欢迎喷。
