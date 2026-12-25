## Solution

这显然是一道重链剖分的题，但是求的是多条链，而且不能重复。对于并集，有如下两种思考方向。

#### Version 1

思考难度更高，代码量较小。

题目数据范围中说的是 $k \le 5$，那么考虑从这里下手，先把所有剖分出来的重链的 dfs 序存下来，去重之后再往数据结构里面修改（这里选择线段树）。

去重操作的话，可以先对重链排个序，然后维护当前修改到哪个区间，如下两种情况：

- 如果下一个区间与当前维护区间没有交集了，就把当前维护区间丢进数据结构，去维护下一个区间。

- 如果下一个区间与当前维护区间还有交集，就合并，使当前维护区间包含下一个区间。

```cpp
std::sort(edge.begin(), edge.end());
auto [l, r] = edge[0];

for (int i = 1; i < edge.size(); i++) {
	auto [st, ed] = edge[i];
	if (st > r) ans += sgtree.query(1, 1, n, l, r), ans %= mod, l = st, r = ed;
	else r = std::max(r, ed);
}
ans += sgtree.query(1, 1, n, l, r), ans %= mod;
```
![](https://cdn.luogu.com.cn/upload/image_hosting/8mhcksxt.png)

以这张图作为例子：

- 初始时，$l = 1$，$r = 5$，没有修改。
- $i = 2$ 时，此时这个 $[2, 7]$ 的区间与 $[l, r]$ 有交集，右端点向右扩展，$r \gets 7$。
- $i = 3$ 时，下一个 $[8, 14]$ 的区间与 $[l, r]$ 没有交集，可以进行区间 $[l, r]$ 的修改，放弃当前值，进行下一段连续区间，$l \gets 8$，$r \gets 14$。
- $i = 4$ 时，下一个 $[9, 12]$ 的区间与 $[l, r]$ 有交集，但是前者包含于后者，所以不动，与 $i = 2$ 时的情况综合来看，即 $r \gets \max(r, 12)$。

#### Version 2

思维难度极低，代码的话需要会可持久化。同机房大佬一眼看出来的解法。

既然说是不能重复计算，那么就可以在查询完一条链的时候，将这条链上的数都赋值为 $0$，这样就算计算重复了也不会算多。到下一次查询或修改就访问之前的版本就可以了。这种算法常数可能会大一点。

需要注意的一点是，你不能每次查询都存一遍副本，存一次副本时间复杂度是线性的，也就是 $O(n)$。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <stack>
#include <utility>
#define mid (l + r >> 1)
#define ls (root << 1)
#define rs (root << 1 | 1)
#define lson ls, l, mid
#define rson rs, mid + 1, r

const int MAXN = 2e5 + 10, mod = 2147483648;
using ll = long long int;
using PII = std::pair <int, int>;

int n, Q, cnt;
int fa[MAXN], sz[MAXN], a[MAXN], ra[MAXN], dfn[MAXN], topf[MAXN], son[MAXN], dep[MAXN];

std::vector <int> g[MAXN];
std::vector <PII> edge;

struct segment_tree {
	std::vector <ll> tr, add, vis;
	std::stack <int> cnt;
	
	segment_tree (int l = 0) : tr(l << 2), vis(l << 2), add(l << 2) {}
	
	void push_down (int root, int l, int r) {
		tr[root] += add[root] * (r - l + 1) % mod, tr[root] %= mod;
		if (l != r) {
			add[ls] += add[root], add[rs] += add[root];
			add[ls] %= mod, add[rs] %= mod;
		}
		add[root] = 0;
	}
	
	void push_up (int root, int l, int r) {
		push_down(lson); push_down(rson);
		tr[root] = (tr[ls] + tr[rs]) % mod;
	}
	
	void build (int root, int l, int r) {
		if (l == r) {
			tr[root] = ra[l];
			return;
		}
		build(lson);
		build(rson);
		push_up(root, l, r);
	}
	
	void update (int root, int l, int r, int ql, int qr, int v) {
		push_down(root, l, r);
		
		if (ql <= l && r <= qr) {
			add[root] += v;
			add[root] %= mod;
			return;
		}
		
		if (ql <= mid) update(lson, ql, qr, v);
		if (qr > mid) update(rson, ql, qr, v);
		push_up(root, l, r);
	}
	
	ll query (int root, int l, int r, int ql, int qr) {
		push_down(root, l, r);
		
		if (ql <= l && r <= qr)
			return tr[root];
		else if (qr <= mid) return query(lson, ql, qr);
		else if (ql > mid) return query(rson, ql, qr);
		else return (query(lson, ql, qr) + query(rson, ql, qr)) % mod;
	}
};

void dfs1 (int u, int f) {
	dep[u] = dep[f] + 1, fa[u] = f, sz[u]++;
	for (int v : g[u]) {
		if (v == f) continue;
		dfs1(v, u);
		sz[u] += sz[v];
		
		if (sz[v] > sz[son[u]])
			son[u] = v;
	}
}

void dfs2 (int u, int f, int tf) {
	topf[u] = tf, dfn[u] = ++cnt, ra[cnt] = a[u];
	
	if (son[u])
		dfs2(son[u], u, tf);
	for (int v : g[u]) {
		if (v == f || v == son[u]) continue;
		dfs2(v, u, v);
	}
}

int main () {
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);std::cout.tie(nullptr);
	
	std::cin >> n;
	
	for (int i = 1; i < n; i++) {
		int u, v; std::cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	
	dfs1(1, 0);
	dfs2(1, 0, 1);
	
	segment_tree sgtree(n + 1);
	sgtree.build(1, 1, n);
	
	std::cin >> Q;
	
	while (Q--) {
		int op; std::cin >> op;
		
		if (op == 0) {
			int u, delta; std::cin >> u >> delta;
			sgtree.update(1, 1, n, dfn[u], dfn[u] + sz[u] - 1, delta);
		}
		else {
			int k; std::cin >> k;
			
			ll ans = 0; edge.clear();
			
			for (int i = 1; i <= k; i++) {
				int u, v; std::cin >> u >> v;
				while (topf[u] != topf[v]) {
					int tu = topf[u], tv = topf[v];
					if (dep[tu] < dep[tv]) {
						std::swap(tu, tv);
						std::swap(u, v);
					}
					edge.push_back({dfn[tu], dfn[u]});
					u = fa[tu];
				}
				
				if (dep[u] < dep[v])
					std::swap(u, v);
				edge.push_back({dfn[v], dfn[u]});
			}
			
			std::sort(edge.begin(), edge.end());
			auto [l, r] = edge[0];
			
			for (int i = 1; i < edge.size(); i++) {
				auto [st, ed] = edge[i];
				if (st > r) ans += sgtree.query(1, 1, n, l, r), ans %= mod, l = st, r = ed;
				else r = std::max(r, ed);
			}
			ans += sgtree.query(1, 1, n, l, r), ans %= mod;
			
			std::cout << ans << '\n';
		}
	}
	
	return 0;
}
```

第二种就是树链剖分板子改个可持久化就行了。
