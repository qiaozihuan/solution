简单题，记录一下这个套路。

------------

考虑离线下来扫描线，按 $l$ 从大到小排序，则我们需要查询有多少个点满足在 $r$ 处可以取到。

不妨进行一个容斥：$\forall l \leq i \leq r$，将 $c_i$ 到根的链染色，则答案为被染色的点数减去 $\operatorname{depth}_{\operatorname{LCA}_{i = l}^r c_i} - 1$。

考虑在扫到 $i$ 时通过树链剖分 + ODT 对 $c_i$ 到根染成 $i$ 这种颜色并用一棵 BIT 维护每种颜色的出现次数，则前者我们可以在 BIT 上查询被染成的颜色 $\leq r$ 的点数；后者上线段树处理区间 LCA 即可。

时间复杂度为 $O(n + m \log^2 n + q \log n \log m)$。

------------

注意到我们事实上并不需要真的去实现一个 ODT：在每条重链上的操作相当于一次前缀赋值，于是我们可以用 vector 从深到浅地维护连续段。这样会更好写，常数也会小很多。

------------

代码：
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <cstdio>

using namespace std;

namespace BIT {
	int tree[100007];
	
	inline int lowbit(int x){
		return x & (-x);
	}
	
	inline void add(int n, int x, int k){
		while (x <= n){
			tree[x] += k;
			x += lowbit(x);
		}
	}
	
	inline int get_sum(int x){
		int ans = 0;
		while (x > 0){
			ans += tree[x];
			x -= lowbit(x);
		}
		return ans;
	}
}

int fa[100007], depth[100007], top[100007], c[100007];

inline int lca(int u, int v){
	if (u == 0) return v;
	if (v == 0) return u;
	while (top[u] != top[v]){
		if (depth[top[u]] < depth[top[v]]) swap(u, v);
		u = fa[top[u]];
	}
	return depth[u] < depth[v] ? u : v;
}

namespace SegmentTree {
	typedef struct {
		int l;
		int r;
		int lca;
	} Node;
	
	Node tree[400007];
	
	inline void update(int x){
		tree[x].lca = lca(tree[x * 2].lca, tree[x * 2 + 1].lca);
	}
	
	void build(int x, int l, int r){
		tree[x].l = l;
		tree[x].r = r;
		if (l == r){
			tree[x].lca = c[l];
			return;
		}
		int mid = (l + r) >> 1;
		build(x * 2, l, mid);
		build(x * 2 + 1, mid + 1, r);
		update(x);
	}
	
	int get_lca(int x, int l, int r){
		if (l <= tree[x].l && tree[x].r <= r) return tree[x].lca;
		int mid = (tree[x].l + tree[x].r) >> 1, ans = 0;
		if (l <= mid) ans = get_lca(x * 2, l, r);
		if (r > mid) ans = lca(ans, get_lca(x * 2 + 1, l, r));
		return ans;
	}
}

typedef struct {
	int nxt;
	int end;
} Edge;

typedef struct {
	int id;
	int l;
	int r;
} Query;

typedef struct Segment_tag {
	int down;
	int color;
	Segment_tag(){}
	Segment_tag(int down_, int color_){
		down = down_;
		color = color_;
	}
} Segment;

int cnt = 0;
int head[100007], size[100007], hs[100007], in[100007], bottom[100007], out[100007], ans[100007];
Edge edge[200007];
Query query[100007];
vector<Segment> v[100007];

bool operator <(const Query a, const Query b){
	return a.l > b.l;
}

inline void add_edge(int start, int end){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
}

void dfs1(int u, int father){
	fa[u] = father;
	depth[u] = depth[father] + 1;
	size[u] = 1;
	for (register int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		if (x != father){
			dfs1(x, u);
			size[u] += size[x];
			if (hs[u] == 0 || size[hs[u]] < size[x]) hs[u] = x;
		}
	}
}

void dfs2(int u, int cur_top, int &id){
	in[u] = ++id;
	top[u] = cur_top;
	if (hs[u] == 0){
		bottom[cur_top] = u;
	} else {
		dfs2(hs[u], cur_top, id);
		for (register int i = head[u]; i != 0; i = edge[i].nxt){
			int x = edge[i].end;
			if (x != fa[u] && x != hs[u]) dfs2(x, x, id);
		}
	}
	out[u] = id;
}

inline void update(int u, int color, int n){
	while (u != 0){
		int pre = depth[top[u]] - 1;
		Segment cur;
		while (true){
			cur = v[top[u]].back();
			if (depth[u] <= depth[cur.down]) break;
			v[top[u]].pop_back();
			if (cur.color != 0) BIT::add(n, cur.color, -(depth[cur.down] - pre));
			pre = depth[cur.down];
		}
		if (cur.color != 0) BIT::add(n, cur.color, -(depth[u] - pre));
		if (cur.down == u) v[top[u]].pop_back();
		BIT::add(n, color, depth[u] - depth[top[u]] + 1);
		v[top[u]].push_back(Segment(u, color));
		u = fa[top[u]];
	}
}

int main(){
	int n, m, q, id = 0;
	scanf("%d %d %d", &n, &m, &q);
	for (register int i = 1; i < n; i++){
		int a, b;
		scanf("%d %d", &a, &b);
		add_edge(a, b);
		add_edge(b, a);
	}
	dfs1(1, 0);
	dfs2(1, 1, id);
	for (register int i = 1; i <= n; i++){
		if (top[i] == i) v[i].push_back(Segment(bottom[i], 0));
	}
	for (register int i = 1; i <= m; i++){
		scanf("%d", &c[i]);
	}
	SegmentTree::build(1, 1, m);
	for (register int i = 1; i <= q; i++){
		scanf("%d %d", &query[i].l, &query[i].r);
		query[i].id = i;
	}
	sort(query + 1, query + q + 1);
	for (register int i = m, j = 1; i >= 1; i--){
		update(c[i], i, m);
		while (j <= q && query[j].l == i){
			ans[query[j].id] = BIT::get_sum(query[j].r) - (depth[SegmentTree::get_lca(1, i, query[j].r)] - 1);
			j++;
		}
	}
	for (register int i = 1; i <= q; i++){
		cout << ans[i] << endl;
	}
	return 0;
}
```
