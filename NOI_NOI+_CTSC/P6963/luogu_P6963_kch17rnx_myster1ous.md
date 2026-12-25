## Problem Statement

给定一颗 $n$ 个节点的树，给定 $f$ 个树上的路径，判断这 $f$ 个路径是否两两之间互不相交或其一包含另一个。

## Solution

我们考虑将加入一个路径看成一个操作，每加入一个路径就判断当前是否已经不合法了，如果是直接输出 `No` 结束，否则继续加入下一个路径。

*如何判断此路径是否和已经加入的其他路径相交但不包含？*

我们定义一个点的颜色是这个点属于的路径的编号，一开始所有点的颜色都为 $0$。

如果没有加入过当前路径的子集，那么我们只需判断这条路径上是否有两个点的颜色不同（这可以 $\mathcal{O}(\log^2 n)$ 地求出），如果这条路径上的所有点的颜色都相同，那么这条路径属于以下两种情况之一：

- 这条路径属于另一个路径的子集。
- 这条路径上的所有点都没有被其他路径经过。

如果这个路径和另一条路径相交但不包含，那么这条路径上的点的颜色必然有不同，否则必然属于以上两种情况之一，所以如果颜色有不同直接输出 `No` 结束。

但是考虑如果之前已经加入的路径是当前路径的子集，那么上述算法会判断出错，因此我们可以直接按照路径的长度排序，这样可以保证在加入一个路径的时候，该路径一定没有子集已经加入（除非有两个完全相同的路径）。

所以总结一下，算法的流程如下：

- 将所有的路径按照路径长度排序，优先处理更长的序列。
- 对于每一个路径：
  - 首先判断它是否和已经加入的路径相交，这个命题等价于判断这个路径上点的颜色是否都相同。如果不相同输出 `No` 并结束。
  - 否则，我们直接将路径上的节点的颜色染为这个路径的编号。
- 加入了所有序列都没有发生矛盾，输出 `Yes`。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long

constexpr int maxn = 200010;
constexpr int inf = 1145141919810LL;

// We need to make a tree-decomposition that supports:
// -- Tree query, if all the nodes in a link was the same, returns the value
// --             else returns -1
//
// -- Tree modification, modify all the nodes in a link to the same value

// First of all, we need a segmentree that supports:
// -- Ranged query, if all the nodes in a range was the same, returns the value
// -- 				else returns -1
//
// -- Ranged modification, modify all the nodes in a range to the same value

using sametype = int; // -1 -> not the same, inf -> nothing
					  // other -> all the same to the 'other'
using tagtype = int; // inf -> no tag, other -> have tag the same to the 'other'
					  
sametype merge(sametype a, sametype b) {
	if (a == inf) return b;
	if (b == inf) return a;
	if (a == -1 || b == -1) return -1;
	return (a == b ? a : -1);
}

struct segmentree {
	// A segmentree that supports ranged query same, ranged modification to same value
	// In the question, only use this segmentree with dfn value! (in tree decomposition)
	int l, r, mid;
	segmentree *son[2];
	sametype sameval;
	tagtype settag;
	
	segmentree(int L, int R) {
		l = L, r = R, mid = (l + r) / 2;
		settag = inf;
		if (l == r) {
			son[0] = son[1] = nullptr;
			sameval = 0; // All the same to the zero
		} else {
			son[0] = new segmentree(l, mid);
			son[1] = new segmentree(mid + 1, r);
			sameval = merge(son[0]->sameval, son[1]->sameval);
		}
	}
	
	void pushdown() {
		if (settag != inf) {
			son[0]->settag = settag;
			son[0]->sameval = settag;
			son[1]->settag = settag;
			son[1]->sameval = settag;
			settag = inf;
		}
	}
	
	sametype query(int L, int R) {
		if (L > R) std::swap(L, R);
//		std::cout << "Querying [" << L << ", " << R << "] in node (" << l << ", " << r << ")" << std::endl;
		if (L <= l && r <= R){
			return sameval;
		} else {
			pushdown();
			sametype ans = inf;
			if (L <= mid) ans = merge(ans, son[0]->query(L, R));
			if (mid < R)  ans = merge(ans, son[1]->query(L, R));
			return ans;
		}
	}
	
	void modification(int L, int R, int set) {
		if (L > R) std::swap(L, R);
		if (L <= l && r <= R) {
			sameval = set, settag = set;
		} else {
			pushdown();
			if (L <= mid) son[0]->modification(L, R, set);
			if (mid < R)  son[1]->modification(L, R, set);
			sameval = merge(son[0]->sameval, son[1]->sameval);
		}
	}
};

int n, f, u, v;
std::vector<int> graph[maxn];

struct tree { // The tree decomposition
	int depth[maxn], father[maxn], size[maxn], heavy[maxn];
	int dfn[maxn], top[maxn], total;
	segmentree *seg;

	void dfsbuild(int now, int de, int fa) {
		depth[now] = de, father[now] = fa;
		size[now] = 1;
		for (auto to : graph[now])
			if (to != fa) {
				dfsbuild(to, de + 1, now);
				size[now] += size[to];
				if (!heavy[now] || size[heavy[now]] < size[to]) heavy[now] = to;
			}
	}
	
	void dfschain(int now, int chain) {
		top[now] = chain;
		dfn[now] = ++total;
		if (!heavy[now]) return;
		dfschain(heavy[now], chain);
		for (auto to : graph[now])
			if (to != father[now] && to != heavy[now])
				dfschain(to, to);
	}

	void init() {
		total = 0, seg = new segmentree(1, n);
		dfsbuild(1, 1, -1);
		dfschain(1, 1);
	}
	
	int lca(int u, int v) {
		while (top[u] != top[v]) {
			if (depth[top[u]] < depth[top[v]]) std::swap(u, v);
			u = father[top[u]];
		}
		return (depth[u] < depth[v] ? u : v);
	}
	
	int query(int u, int v) {
//		std::cout << "Starting to query (" << u << " -> " << v << ")" << std::endl;
		sametype ans = inf;
		while (top[u] != top[v]) {
			if (depth[top[u]] < depth[top[v]]) std::swap(u, v);
			ans = merge(ans, seg->query(dfn[top[u]], dfn[u]));
			u = father[top[u]];
		}
		if (depth[u] < depth[v]) std::swap(u, v);
		ans = merge(ans, seg->query(dfn[v], dfn[u]));
//		std::cout << "Result of querying (" << u << ", " << v << ") is " << ans << std::endl;
		return ans;
	}
	
	void modify(int u, int v, int set) {
		while (top[u] != top[v]) {
			if (depth[top[u]] < depth[top[v]]) std::swap(u, v);
			seg->modification(dfn[top[u]], dfn[u], set);
			u = father[top[u]];
		}
		if (depth[u] < depth[v]) std::swap(u, v);
		seg->modification(dfn[v], dfn[u], set);
//		std::cout << "Modified [" << u << ", " << v << "] with " << set << std::endl;
	}
} tre;

struct path {
	int u, v, lca, length;
	path(int l=0, int r=0) { u = l, v = r; }
} p[maxn];

signed main() {
	
	std::cin >> n >> f;
	
	for (int i = 1; i < n; i++) {
		std::cin >> u >> v;
		graph[u].emplace_back(v);
		graph[v].emplace_back(u);
	}
	
	for (int i = 1; i <= f; i++) std::cin >> p[i].u >> p[i].v;
	
	tre.init();
	
	for (int i = 1; i <= f; i++) {
		p[i].lca = tre.lca(p[i].u, p[i].v);
		p[i].length = tre.depth[p[i].u] + tre.depth[p[i].v] - tre.depth[p[i].lca] - tre.depth[p[i].lca] + 1;
	}
	
	std::sort(p + 1, p + f + 1, [] (const path& a, const path& b) { return a.length > b.length; });
	// Sort it by length, we don't want short ones first.
//	std::cout << "Completed initialization!\n";
	for (int i = 1; i <= f; i++) {
		int u = p[i].u, v = p[i].v;
		sametype res = tre.query(u, v);
		if (res == -1) {
			std::cout << "No\n";
			return 0;
		} else tre.modify(u, v, i);
	}
	
	std::cout << "Yes\n";
	return 0;
}
```
