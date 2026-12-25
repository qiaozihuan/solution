推荐理由：本文对此题采取了一种新的处理方式，使用树链剖分的思想而非树上差分，并结合主席树上的二分完成。**优势在于不要求主席树维护的信息具有可差性，劣势在于码量大，时间复杂度 $O(n \log^2 n)$。** 在题解区中仅有 @破忆 的 [题解 P2633 【Count on a tree】 - 洛谷专栏](https://www.luogu.com.cn/article/brhgwp88) 中的【解法2】有着可能与之类似的解法，但其讲解过于简单，不够详细，且未给出实现。

3 KB 做法。

我不会树上差分，但我会树链剖分！

对于树上路径问题，我们考虑树链剖分，看到区间第 $k$ 小，我们考虑在 dfn 上维护主席树。但在一般的树链剖分中，我们是将各条链的答案合并得到最终的答案，但是，这里我们要作线段树上二分（存在一种 $O(n \log^3 n)$ 的做法，但不够优）于是我们可以把代表各条链的小区间压成一个 `vector<pii>` 整体做线段树上二分，查询信息时就依次遍历差分，递归时就依次找儿子。

有兴趣的可以看看代码，有问题欢迎私信 @oymz。

```cpp
#include<bits/stdc++.h> 
#define ft first
#define sd second

using namespace std;
using pii = pair<int, int>;

const int N = 1e5 + 5;

struct Node {
	int l, r, cnt;
};

int n, m, tim, tot, last;
int a[N], sz[N], son[N], fa[N], deep[N], dfn[N], id[N], top[N], root[N];
Node t[N << 5];
vector<int> g[N], p, q;

void DFS1(int u, int f) {
	sz[u] = 1;
	fa[u] = f;
	for (int v : g[u]) {
		if (v != f) {
			deep[v] = deep[u] + 1;
			DFS1(v, u);
			sz[u] += sz[v];
			if (sz[son[u]] < sz[v]) son[u] = v;
		}
	}
	return ;
}

void DFS2(int u, int f) {
	dfn[u] = ++tim;
	id[tim] = u;
	if (son[u]) {
		top[son[u]] = top[u];
		DFS2(son[u], u);
	}
	for (int v : g[u]) {
		if (v != f && v != son[u]) {
			top[v] = v;
			DFS2(v, u);
		}
	}
	return ;
}

int Build(int u, int l, int r) {
	u = ++tot;
	if (l == r) return u;
	int mid = l + r >> 1;
	t[u].l = Build(t[u].l, l, mid);
	t[u].r = Build(t[u].r, mid + 1, r);
	t[u].cnt = t[t[u].l].cnt + t[t[u].r].cnt;
	return u;
}

int Clone(int u) {
	t[++tot].cnt = t[u].cnt;
	return tot;
}

int Update(int u, int l, int r, int x) {
	if (x < l || r < x) return u;
	int _u = u;
	u = Clone(u);
	if (l == r) {
		t[u].cnt++;
//		cout << "U " << l << ' ' << t[u].cnt << '\n';
		return u;
	}
	int mid = l + r >> 1;
	t[u].l = Update(t[_u].l, l, mid, x);
	t[u].r = Update(t[_u].r, mid + 1, r, x);
	t[u].cnt = t[t[u].l].cnt + t[t[u].r].cnt;
//	cout << "U " << l << ' ' << r << ' ' << t[u].cnt << '\n';
	return u;
}

//////////////////////////////////////////////// 重点部分

int Query(const vector<pii> &u, int l, int r, int k) {
	if (l == r) return l;
	int mid = l + r >> 1;
	int lcnt = 0;
	for (pii x : u) lcnt += t[t[x.sd].l].cnt - t[t[x.ft].l].cnt; // 查询左子树的总数量
	if (k <= lcnt) {
		vector<pii> v = u;
		for (pii &x : v) x.ft = t[x.ft].l, x.sd = t[x.sd].l; // 依次找儿子 
		return Query(v, l, mid, k);
	}
	else {
		vector<pii> v = u;
		for (pii &x : v) x.ft = t[x.ft].r, x.sd = t[x.sd].r; // 依次找儿子
		return Query(v, mid + 1, r, k - lcnt);
	}
}
 
int Query(int x, int y, int k) {
	vector<pii> u;
	while (top[x] != top[y]) {
		if (deep[top[x]] < deep[top[y]]) swap(x, y);
		u.push_back({root[dfn[top[x]] - 1], root[dfn[x]]}); // 记录小区间
		x = fa[top[x]];
	}
	if (deep[x] < deep[y]) swap(x, y);
	u.push_back({root[dfn[y] - 1], root[dfn[x]]}); // 记录小区间
	return Query(u, 1, n, k); // 整体做线段树上二分
}

////////////////////////////////////////////////

int main() {
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		p.push_back(a[i]);
	}
	q.push_back(0);
	sort(p.begin(), p.end());
	for (int x : p) {
		if (x != q.back()) q.push_back(x);
	}
	for (int i = 1; i <= n; i++) {
		a[i] = lower_bound(q.begin(), q.end(), a[i]) - q.begin();
//		cout << a[i] << ' ';
	}
//	cout << '\n';
	for (int i = 1, u, v; i < n; i++) {
		cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	deep[1] = 1;
	DFS1(1, 0);
	top[1] = 1;
	DFS2(1, 0);
//	for (int i = 1; i <= n; i++) {
//		cout << id[i] << ' ';
//	}
//	cout << '\n';
	root[0] = Build(root[0], 1, n);
	for (int i = 1; i <= n; i++) {
		root[i] = Update(root[i - 1], 1, n, a[id[i]]);
	}
	for (int i = 1, u, v, k; i <= m; i++) {
		cin >> u >> v >> k;
		u ^= last;
		cout << (last = q[Query(u, v, k)]) << '\n';
	}
	return 0;
}
```
