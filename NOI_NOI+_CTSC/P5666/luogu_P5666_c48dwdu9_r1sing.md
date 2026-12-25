### 前言
我的这个做法，相对其他大佬的题解显得过于普通，但是其十分简单易懂（但是代码十分的长和难调）。
### 分类讨论
由于这道题需要将每条边都断开，且要求出断开后形成的两棵子树，在下面的这棵子树可以在根节点所在的重链上倍增求出，此处不在过多叙述。\
但是上面这棵子树无法直接求得，但是可以对去掉的子树的所在位置进行分类讨论，这里可以给它分为 $3$ 类。\
以下称 $u$ 为去掉的子树的根，$cnt_x$ 为以 $x$ 为根的子树的节点个数，$hson_u$ 为 $u$ 的重儿子，$cson_u$ 为 $u$ 的次重儿子。
### 1.$u$ 在根节点的重链上
  对于这种情况，重链的形态很有可能发生变化，也就是某些节点的次重儿子（即子树大小第二大的儿子）变为了重儿子。对于发生变化的所有重儿子我们只需关心其深度最小的那个，根据重儿子的定义可得，点 $x$ 发生变化当且仅当 $cnt_{hson_x} - cnt_{cson_x} < cnt_u$ 那么我们对 $cnt_{hson_x} - cnt_{cson_x}$ 也进行倍增，找到沿着重儿子往下走 $2^i$ 的这个式子的最小值，即可求出深度最小的发生变化的点，下文暂称其为 $x$。\
  然后我们将新的重链分为两部分，第一部分由根到 $x$，第二部分由 $cson_x$ 到重链的结尾，我们先用重心的性质判断其在哪个部分（注意：此时的重心可能是 $x$ 与 $cson_x$ 需提前特判），然后用倍增求出重心。\
  对于这种情况的一个例子：
  ![](https://cdn.luogu.com.cn/upload/image_hosting/chzuxcco.png)
#### 正确性
对于变化的点 $x$ 只有它的重儿子和自己的节点个数吃到了删子树的贡献，而他的次重儿子没有吃到贡献，则以它的次重儿子为根的子树的节点个数没有发生变化，则它的重儿子没有发生变化，即可以直接利用预处理的倍增数组来计算重心。
### 2.$u$ 在以根节点的重儿子为根的子树里，且不在根节点的重链上
同样的这种情况下，重链也有可能发生形态变化，需要用同样的方法求出变化点，总体上与第一种一样，但是你需要算出根到哪个点的节点个数需要减少，此时可以借助重链，将 $u$ 跳到根节点的重链上，即可算出需要减少的部分。\
对于这种情况的例子：\
1.某些点的重儿子没有发生变化\
![](https://cdn.luogu.com.cn/upload/image_hosting/8nqch2ql.png)
2.某些点的重儿子发生了变化\
![](https://cdn.luogu.com.cn/upload/image_hosting/6nkeh0qk.png)
### 3.$u$ 不在以根节点重儿子为根的子树里
这种情况下，只有根节点的节点个数需要改变，说明它的重链的形态没有变化，直接利用倍增求出重心即可。
对于这种情况的例子：
![](https://cdn.luogu.com.cn/upload/image_hosting/5zhbm990.png)
### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const ll MAXN = 3e5 + 5;
ll n;
vector <ll> adj[MAXN];																					// 邻接表	
ll siz[MAXN]; 																							// 节点大小
ll dep[MAXN];																							// 深度
ll f[22][MAXN]; 																						// 倍增重儿子
ll cs[MAXN];    																						// 次重儿子
ll fa[MAXN];																							// 父亲
ll f2[22][MAXN];																						// 倍增重儿子与次重儿子的节点数的差
vector <pair <ll, ll>> edge;																			// 这棵树的所有边
bool vis[MAXN];																							// vis_i 表示 i 是否在 1 的重儿子的子树中 
ll top[MAXN];																							// 所在重链的链顶
void dfs_init(ll u, ll Fa) {																			// 预处理重儿子、深度、大小
	ll hs = 0, Cs = 0;
	siz[u] = 1;
	fa[u] = Fa;
	dep[u] = dep[Fa] + 1;
	for(ll it:adj[u]) {
		if(it == Fa)
			continue;
		dfs_init(it, u);
		if(siz[hs] < siz[it])
			Cs = hs, hs = it;
		else if(siz[Cs] < siz[it])
			Cs = it;
		siz[u] += siz[it];
	}
	f[0][u] = hs;
	cs[u] = Cs;
	f2[0][u] = Cs > 0 ? siz[hs] - siz[Cs] : 1e18;
	return ;
}
void dfs_top(ll u, ll tp) {																				// 预处理链顶
	top[u] = tp;
	if(f[0][u])
		dfs_top(f[0][u], tp);
	for(ll it:adj[u]) {
		if(it == fa[u] || it == f[0][u])
			continue;
		dfs_top(it, it);
	}
	return ;
}
void dfs_all(ll u, ll Fa) {																				// 预处理 vis
	if(u <= 1)
		return ;
	vis[u] = 1;
	for(ll it:adj[u]) {
		if(it == Fa)
			continue;
		dfs_all(it, u);
	}
}
ll find_point(ll x) {																					// 在 x 的祖先中找到一个深度最大且链为 1 的点
	while(top[x] != 1) {
		x = top[x];
		x = fa[x];
	}
	return x;
}
bool chk_1st(ll u, ll v, ll usub, ll vsub, ll ssub) { 
	return max(siz[f[0][v]] - ssub, siz[u] - usub - siz[v] + vsub) <= (siz[u] - usub) / 2;
}
bool chk_2nd(ll u, ll v, ll usub, ll vsub, ll sid) { 
	return max(siz[sid], siz[u] - usub - siz[v] + vsub) <= (siz[u] - usub) / 2;
}
ll query(ll u) {																						// 查询以 u 为根的子树的重心
	ll tmp = u;
	for(int i = 19; i >= 0; i--)
		if(f[i][u] && siz[f[i][u]] * 2 >= siz[tmp])
			u = f[i][u];
	return chk_1st(tmp, u, 0, 0, 0) * u + chk_1st(tmp, fa[u], 0, 0, 0) * fa[u];
}
ll query2(ll v) {																						// 查询删边之后的另一部分的重心
	if(!vis[v]) {
		ll tmp = 1;
		for(int i = 19; i >= 0; i--)
			if(f[i][tmp] && siz[f[i][tmp]] * 2 >= siz[1] - siz[v])
				tmp = f[i][tmp];
		return chk_1st(1, tmp, siz[v], 0, 0) * tmp + chk_1st(1, fa[tmp], siz[v], 0, 0) * fa[tmp];
	}
	if(top[v] != 1) {
		ll tmp = 1, fp = find_point(v);
		ll x = 1;
		for(int i = 19; i >= 0; i--)
			if(f2[i][x] >= siz[v])
				x = f[i][x];
		if(dep[x] >= dep[fp] || !x)
		{
			for(int i = 19; i >= 0; i--)
				if(f[i][tmp] && (siz[f[i][tmp]] - (dep[fp] >= dep[f[i][tmp]]) * siz[v]) * 2 >= siz[1] - siz[v])
					tmp = f[i][tmp];
			if(dep[tmp] == dep[fp]) 
				return chk_1st(1, tmp, siz[v], siz[v], 0) * tmp + chk_1st(1, fa[tmp], siz[v], siz[v], siz[v]) * fa[tmp];
			if(dep[tmp] > dep[fp])
				return chk_1st(1, tmp, siz[v], 0, 0) * tmp + chk_1st(1, fa[tmp], siz[v], 0, 0) * fa[tmp];
			return chk_1st(1, tmp, siz[v], siz[v], siz[v]) * tmp + chk_1st(1, fa[tmp], siz[v], siz[v], siz[v]) * fa[tmp];
		}
		if(chk_2nd(1, x, siz[v], siz[v], cs[x])) {
			if(chk_1st(1, cs[x], siz[v], 0, 0))
				return x + cs[x];
			return x + chk_1st(1, fa[x], siz[v], siz[v], siz[v]) * fa[x];
		}
		if((siz[x] - siz[v]) * 2 >= siz[1] - siz[v]) {
			ll now = cs[x];
			for(int i = 19; i >= 0; i--)
				if(f[i][now] && siz[f[i][now]] * 2 >= siz[1] - siz[v])
					now = f[i][now];
			return chk_1st(1, now, siz[v], 0, 0) * now + chk_1st(1, fa[now], siz[v], 0, 0) * fa[now];
		}
		ll now = 1;
		for(int i = 19; i >= 0; i--)
			if(f[i][now] && (siz[f[i][now]] - siz[v]) * 2 >= siz[1] - siz[v])
				now = f[i][now];
		return chk_1st(1, now, siz[v], siz[v], siz[v]) * now + chk_1st(1, fa[now], siz[v], siz[v], siz[v]) * fa[now];
	}
	ll x = 1;
	for(int i = 19; i >= 0; i--)
		if(f2[i][x] >= siz[v])
			x = f[i][x];
	if(chk_2nd(1, x, siz[v], siz[v], cs[x]))
	{
		if(chk_1st(1, cs[x], siz[v], 0, 0))
			return x + cs[x];
		return x + chk_1st(1, fa[x], siz[v], siz[v], siz[v]) * fa[x];
	}
	if((siz[x] - siz[v]) * 2  >= siz[1] - siz[v]) {
		ll now = cs[x];
		for(int i = 19; i >= 0; i--)
			if(f[i][now] && siz[f[i][now]] * 2 >= siz[1] - siz[v])
				now = f[i][now];
		return chk_1st(1, now, siz[v], 0, 0) * now + chk_1st(1, fa[now], siz[v], 0, 0) * fa[now];
	}
	ll now = 1;
	for(int i = 19; i >= 0; i--)
		if(f[i][now] && (siz[f[i][now]] - siz[v]) * 2 >= siz[1] - siz[v])
			now = f[i][now];
	return chk_1st(1, now, siz[v], siz[v], siz[v]) * now + chk_1st(1, fa[now], siz[v], siz[v], siz[v]) * fa[now];
}
void work() {
	cin >> n;
	// 清空数组
	for(int i = 1; i <= n; i++)
		adj[i].clear();
	memset(f, 0, sizeof f);
	memset(cs, 0, sizeof cs);
	memset(fa, 0, sizeof fa);
	memset(vis, 0, sizeof vis);
	memset(dep, 0, sizeof dep);
	memset(siz, 0, sizeof siz);
	edge.clear();
	for(int i = 1; i < n; i++) {
		ll u, v;
		cin >> u >> v;
		adj[u].push_back(v);
		adj[v].push_back(u);
		edge.push_back({u, v});
	}
	dfs_init(1, 1);
	dfs_top(1, 1);
	dfs_all(f[0][1], f[0][1]);
	// 处理倍增数组
	fa[1] = 0;
	for(int i = 1; i < 20; i++) {
		for(int j = 1; j <= n; j++)
			f[i][j] = f[i - 1][f[i - 1][j]];
	}
	for(int i = 1; i < 20; i++) {
		for(int j = 1; j <= n; j++)
			f2[i][j] = min(f2[i - 1][j], f2[i - 1][f[i - 1][j]]);
	}
	ll ans = 0;
	for(pair <ll, ll> it:edge) {
		ll u = it.first, v = it.second;
		if(dep[u] > dep[v])
			swap(u, v);
		ll tx = query(v), ty = query2(v);
		ans += tx;
		ans += ty;
	}
	cout << ans << "\n";
	return ;
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);     cout.tie(0);
	ll t;
	cin >> t;
	while(t--) {
		work();
	}
	return 0;
}
```

### ALL LAST
综上即可通过本题，但是这种方法相对其它办法来说细节很多，在调试方面可能有些困难。
