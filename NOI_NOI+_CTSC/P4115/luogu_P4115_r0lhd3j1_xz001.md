题面：给定一棵树，边有边权，点有黑白，可以改变黑白，求最长两白点的距离。

首先我们可以建立点分树，每个结点维护其每个子树中白点的集合，如果这个点也是白点算入单独一个集合，然后将每个集合的数字加入一个新的集合，最大值就是其前两大值之和，当然要和 0 取 max，每个点维护这个东西，最后答案就是所有点。

然后这些可以用 ```set``` 维护，每个节点通往多个子树这个用个 ```map``` 就行。

然后你会发现你 TLE 了一堆：https://www.luogu.com.cn/record/233457232

发现 ```map``` 常数特大，改成 ```unordered_map``` 所有点的答案可以改成用线段树维护。

然后发现：https://www.luogu.com.cn/record/233465592

```set``` 改成 ```multiset``` https://www.luogu.com.cn/record/233752974

发现 ```multiset``` 常数还是太大，换成可删堆 https://www.luogu.com.cn/record/233758053

似乎卡不动了? 然后我们发现大概是 ```unordered_map``` 常数过大，我们发现树层数是 $\log n$ 的，每一层的数总共只有 $n$，于是我们选择改成开 $\log n$ 个可删堆，每次插入删除时改成在该点所在层的那些可删堆中操作，然后就过了，有点极限 https://www.luogu.com.cn/record/234186496

代码：

```cpp
#include <bits/stdc++.h>

#define ls(x) ((x) << 1)
#define rs(x) ((x) << 1 | 1)

using namespace std;

const int N = 1e5 + 5;

int n, q, Fa[N], siz[N], dpt[N], idx, Dpt[N];

struct node {
	int l, r, maxn;
};

node t[4 * N];

int upd[N];

inline void built (const int l, const int r, const int p) {
	t[p].l = l, t[p].r = r;
	t[p].maxn = -1e9;
	if (l == r) {
		upd[l] = p;
		return;
	}
	const int mid = (l + r) >> 1;
	built (l, mid, ls(p));
	built (mid + 1, r, rs(p));
	return;
}

inline void update (const int x, register int p, const int d) {
	t[upd[x]].maxn = d;
	p = upd[x] >> 1;
	while (p) t[p].maxn = max(t[ls(p)].maxn, t[rs(p)].maxn), p >>= 1;
	return;
}

vector <pair <int, int> > g[N];

int is[N], rt;

bool ok[N];

struct tree {
	priority_queue <int> q, s;
	inline void insert (const int x) {
		q.push(x);
		return;
	}
	inline void pop (const int x) {
		s.push(q.top());
		return;
	}
	inline void erase (const int x) {
		s.push(x);
		return;
	}
	inline int size () {
		return q.size() - s.size();
	}
	inline int rbegin() {
	    while (s.size() && q.top() == s.top()) {
	    	q.pop(), s.pop();
		}
		return q.top();
	}
};

tree b[N];

tree F[21][N];

int D[21][N];

inline void dfs1 (const int u, const int fa, const int sum) {
	siz[u] = 1;
	int maxn = 0;
	for (auto j : g[u]) {
		int v = j.first;
		if (v == fa || is[v] != is[u]) continue;
		dfs1 (v, u, sum);
		siz[u] += siz[v];
		maxn = max(maxn, siz[v]);
	}
	maxn = max(maxn, sum - siz[u]);
	if (maxn <= sum / 2) rt = u;
	return;
}

inline void dfs2 (const int u, const int fa) {
	siz[u] = 1;
	D[Dpt[rt]][u] = dpt[u];
	for (auto j : g[u]) {
		int v = j.first, w = j.second;
		if (v == fa || is[v] != is[u]) continue;
		dpt[v] = dpt[u] + w;
		dfs2 (v, u);
		siz[u] += siz[v]; 
	} 
	return;
}

inline void dfs3 (const int rt1, const int rt2, const int u, const int fa) {
	F[Dpt[rt1]][rt2].insert(dpt[u]);
	for (auto j : g[u]) {
		int v = j.first;
		if (v == fa || is[v] != is[u]) continue;
		dfs3 (rt1, rt2, v, u);
	}
	is[u] = idx;
	return;
}
//
//inline void dfs4 (const int u, const int fa) {
//	for (auto j : g[u]) {
//		int v = j.first;
//		if (v == fa || is[v] != is[u]) continue;
//		dfs4 (v, u);
//	}
//	is[u] = idx;
//	return;
//} 

inline void build (register int u, const int sum, const int fa) {
	Fa[u] = fa;
	Dpt[u] = Dpt[fa] + 1;
	dpt[u] = 0;
	dfs2 (u, 0);
	b[u].insert(0);
//	cout << "KI" << u << endl;
	for (auto j : g[u]) {
		int v = j.first;
		if (v == fa || is[v] != is[u]) continue;
		dfs1 (v, u, siz[v]);
		++ idx;
		dfs3 (u, rt, v, u);
		b[u].insert(F[Dpt[u]][rt].rbegin());
//		dfs4 (v, u);
		build (rt, siz[v], u);
	}
//	for (auto j : g[u]) {
//		int v = j.first;
//		if (v == fa || is[v] != is[u]) continue;
//		++ idx;
//		
//	}
	if (b[u].size() == 1) update (u, 1, 0);
	else {
		int x = b[u].rbegin();
		b[u].erase(x);
		update (u, 1, x + b[u].rbegin());
		b[u].insert(x);
	} 
	return;
}

inline void insert (const int x) {
	register int u = Fa[x], lst = x;
	update (x, 1, -1e9);
	b[x].insert(0);
	if (b[x].size() == 1) update (x, 1, 0);
	else if (b[x].size() > 1) {
		int y = b[x].rbegin();
		b[x].erase(y);
		update (x, 1, y + b[x].rbegin());
		b[x].insert(y);
	} 
	while (u) {
		update (u, 1, -1e9);
		if (!F[Dpt[u]][lst].size() || D[Dpt[u]][x] > F[Dpt[u]][lst].rbegin()) {
			if (F[Dpt[u]][lst].size()) b[u].erase(F[Dpt[u]][lst].rbegin());
			F[Dpt[u]][lst].insert(D[Dpt[u]][x]);
			b[u].insert(F[Dpt[u]][lst].rbegin());
		} else {
			F[Dpt[u]][lst].insert(D[Dpt[u]][x]);
		}
		if (b[u].size() == 1) update (u, 1, 0);
		else if (b[u].size() > 1) {
			int x = b[u].rbegin();
			b[u].erase(x);
			update (u, 1, x + b[u].rbegin());
			b[u].insert(x);
		} 
		lst = u;
		u = Fa[u];
	}
	return;
}

inline void erase (const int x) {
	register int u = Fa[x], lst = x;
	update (x, 1, -1e9);
	b[x].erase(0);
	if (b[x].size() == 1) update (x, 1, 0);
	else if (b[x].size() > 1) {
		int y = b[x].rbegin();
		b[x].erase(y);
		update (x, 1, y + b[x].rbegin());
		b[x].insert(y);
	} 
	while (u) {
		update (u, 1, -1e9);
		if (F[Dpt[u]][lst].rbegin() == D[Dpt[u]][x]) {
			if (F[Dpt[u]][lst].size()) b[u].erase(F[Dpt[u]][lst].rbegin());
			F[Dpt[u]][lst].erase(D[Dpt[u]][x]);
			if (F[Dpt[u]][lst].size()) b[u].insert(F[Dpt[u]][lst].rbegin());
		} else {
			F[Dpt[u]][lst].erase(D[Dpt[u]][x]);
		}
		if (b[u].size() == 1) update (u, 1, 0);
		else if (b[u].size() > 1) {
			int x = b[u].rbegin();
			b[u].erase(x);
			update (u, 1, x + b[u].rbegin());
			b[u].insert(x);
		} 
		lst = u;
		u = Fa[u];
	}
	return;
}

signed main() {
	scanf("%d", &n);
	for (int i = 1, a, b, c; i < n; ++ i ) {
		scanf("%d%d%d", &a, &b, &c);
		g[a].push_back({b, c});
		g[b].push_back({a, c});
	}
	built (1, n, 1);
	dfs1 (1, 0, n);
	build (rt, n, 0);
	scanf("%d", &q);
	while (q -- ) {
		char op[2];
		scanf("%s", op);
		if (op[0] == 'C') {
			int x;
			scanf("%d", &x);
			if (ok[x]) insert(x);
			else erase(x);
			ok[x] ^= 1;
		} else {
			if (t[1].maxn != -1e9) printf("%d\n", max(0, t[1].maxn));
			else puts("They have disappeared.");
		}
	}
	return 0;
}
```
