# 思路

首先看到字典序，肯定贪心。直接按初始边的顺序枚举边 $e$，有两种情况：

* $e \in R$：肯定直接放当前能放的最小值。

* $e \notin R$：很明显你需要用尽一切办法让它更小。下面详细讲解。

考虑什么情况下可以让 $e$ 小于最小生成树中的一些边。假设 $e$ 连接了 $u$ 和 $v$，如果 $u$ 和 $v$ 已经连通了，那么则可在 $e$ 放置当前可以放置的最小值。但什么时候 $u$ 和 $v$ 连通呢？$u$ 和 $v$ 都在最小生成树上，而树上两点之间是唯一的，如果在树上 $u$ 和 $v$ 之间所有边都已经填过了，那么就可以填 $e$ 了，如果 $u \sim v$ 之间还有边没填，直接填上，因为只有这样才能保证 $e$ 最小，填 $u \sim v$ 之间的边时直接按原序从小到大填即可。

考虑怎么实现，很明显每次直接暴力访问 $u \sim v$ 是不行的，我们可以延迟处理，把这些边放到最后处理，然后只需要求 $u \sim v$ 之间的边权和即可，直接上树剖。然后再考虑怎么延迟处理这些边，这些边是按填值顺序分组填入的，而我们每次填数也是按从小到大的顺序，于是可以在线段树里多维护当前边是在哪一组，就是区间取 $\min$，最后在排一下序处理就行了。

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn = 3e5 + 5, inf = INT_MAX;

int n, m, p[maxn], ans[maxn];

bool in_mst[maxn], vis[maxn];

struct Edge {
	int u, v;
} e[maxn];

struct mst_edge {
	int key1, key2;
	
	bool operator< (const mst_edge &tmp) const {
		if(key1 == tmp.key1) return key2 < tmp.key2;
		return key1 < tmp.key1;
	}
} me[maxn];

int head[maxn], ecnt;

struct EDGE {
	int nxt, to;
} edge[maxn << 1];

inline void add(int from, int to) {
	edge[++ecnt].nxt = head[from];
	head[from] = ecnt;
	edge[ecnt].to = to;
}

struct segment_tree {
	struct node {
		int val, minn;
		
		node operator+ (const node &tmp) const {
			return (node){val + tmp.val, min(minn, tmp.minn)};
		}
	} tr[maxn << 2];
	
	int tag[maxn << 2];
	
	inline int ls(int p) { return p << 1; }
	inline int rs(int p) { return p << 1 | 1; }
	inline void push_up(int p) { tr[p] = tr[ls(p)] + tr[rs(p)]; }
	inline void change(int p, int k) { tr[p].val = 0, tr[p].minn = min(tr[p].minn, k), tag[p] = min(tag[p], k); }
	
	inline void push_down(int p) {
		if(tag[p] != inf) {
			change(ls(p), tag[p]), change(rs(p), tag[p]);
			tag[p] = inf;
		}
	}
	
	void build(int p, int l, int r) {
		tag[p] = inf;
		if(l == r) return (void)(tr[p] = {1, inf});
		int mid = (l + r) >> 1;
		build(ls(p), l, mid), build(rs(p), mid + 1, r);
		push_up(p);
	}
	
	void update(int l, int r, int p, int pl, int pr, int k) {
		if(l <= pl && pr <= r) return change(p, k);
		push_down(p);
		int mid = (pl + pr) >> 1;
		if(l <= mid) update(l, r, ls(p), pl, mid, k);
		if(mid < r) update(l, r, rs(p), mid + 1, pr, k);
		push_up(p);
	}
	
	int qry_val(int l, int r, int p, int pl, int pr) {
		if(l <= pl && pr <= r) return tr[p].val;
		push_down(p);
		int mid = (pl + pr) >> 1, res = 0;
		if(l <= mid) res += qry_val(l, r, ls(p), pl, mid);
		if(mid < r) res += qry_val(l, r, rs(p), mid + 1, pr);
		return res;
	}
	
	int qry_min(int id, int p, int l, int r) {
		if(l == r) return tr[p].minn;
		push_down(p);
		int mid = (l + r) >> 1;
		if(id <= mid) return qry_min(id, ls(p), l, mid);
		else return qry_min(id, rs(p), mid + 1, r);
	}
} sgt;

struct tree_cutting {
	int tim, fa[maxn], son[maxn], dep[maxn], siz[maxn], dfn[maxn], top[maxn];
	
	void dfs1(int x, int father) {
		fa[x] = father, siz[x] = 1, dep[x] = dep[father] + 1;
		int maxson = -1;
		for(int i = head[x]; i; i = edge[i].nxt) {
			int to = edge[i].to;
			if(to == father) continue;
			dfs1(to, x);
			siz[x] += siz[to];
			if(siz[to] > maxson) maxson = siz[to], son[x] = to;
		}
	}
	
	void dfs2(int x, int topf) {
		dfn[x] = ++tim, top[x] = topf;
		if(son[x]) dfs2(son[x], topf);
		for(int i = head[x]; i; i = edge[i].nxt) {
			int to = edge[i].to;
			if(to != fa[x] && to != son[x]) dfs2(to, to);
		}
	}
	
	void update(int x, int y, int k) {
		while(top[x] != top[y]) {
			if(dep[top[x]] < dep[top[y]]) swap(x, y);
			sgt.update(dfn[top[x]], dfn[x], 1, 1, n, k);
			x = fa[top[x]];
		}
		if(dep[x] > dep[y]) swap(x, y);
		sgt.update(dfn[x] + 1, dfn[y], 1, 1, n, k);
	}
	
	int qry(int x, int y) {
		int res = 0;
		while(top[x] != top[y]) {
			if(dep[top[x]] < dep[top[y]]) swap(x, y);
			res += sgt.qry_val(dfn[top[x]], dfn[x], 1, 1, n);
			x = fa[top[x]];
		}
		if(dep[x] > dep[y]) swap(x, y);
		res += sgt.qry_val(dfn[x] + 1, dfn[y], 1, 1, n);
		return res;
	}
} tc;

int main() {
	cin >> n >> m;
	for(int i = 1; i <= m; i++) cin >> e[i].u >> e[i].v;
	for(int i = 1; i < n; i++) {
		cin >> p[i];
		me[i].key2 = p[i];
		in_mst[p[i]] = 1;
		int u = e[p[i]].u, v = e[p[i]].v;
		add(u, v), add(v, u);
	}
	tc.dfs1(1, 0), tc.dfs2(1, 1), sgt.build(1, 1, n);
	int now = 1;
	for(int i = 1; i <= m; i++) {
		int u = e[i].u, v = e[i].v;
		if(in_mst[i]) {
			if(tc.qry(u, v)) {
				ans[i] = now, vis[now++] = 1;
				tc.update(u, v, inf);
			}
		}
		else {
			now += tc.qry(u, v);
			ans[i] = now, vis[now++] = 1;
			tc.update(u, v, i);
		}
	}
	for(int i = 1; i < n; i++) {
		int u = e[p[i]].u, v = e[p[i]].v;
		if(tc.dep[u] < tc.dep[v]) swap(u, v);
		me[i].key1 = sgt.qry_min(tc.dfn[u], 1, 1, n);
	}
	sort(me + 1, me + n);
	now = 1;
	for(int i = 1; i < n; i++) {
		if(ans[me[i].key2]) continue;
		while(vis[now]) now++;
		ans[me[i].key2] = now;
		vis[now] = 1;
	}
	for(int i = 1; i <= m; i++) cout << ans[i] << " ";
	return 0;
}
```
