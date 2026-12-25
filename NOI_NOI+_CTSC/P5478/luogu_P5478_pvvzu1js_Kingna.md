树链剖分。考虑如何维护前 $K$ 大数。

因为 $K$ 很小，则对于每个线段树节点，用 `multiset` 维护前 $K$ 大值。合并左右子节点时，也只需要保留最大的 $K$ 个值，具体实现可用归并排序。

树链剖分时，也只需要仿照线段树合并所有重链。总复杂度 $O(nk\log^2n)$。

注意事项：在函数中传 `multiset` 时记得加指针。

```cpp
//#pragma GCC optimize(2)
//#pragma GCC optimize(3)

#include <bits/stdc++.h>
using namespace std;

#define ls p << 1
#define rs p << 1 | 1
//#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 4e4 + 5;
int n, m, Q, K, nw[N], dep[N], son[N], sz[N], fat[N], top[N], id[N], idx;
vector<int> G[N]; 
vector<int> a[N];

int read() {
	char c = ' ';
	int f = 1, x = 0;
	while (c < '0' || c > '9') {
		if (c == '-') f = -1;
		c = getchar();
	}
	while (c >= '0' && c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * f;
}

void wr(int x) {
	if (x < 0) {
		x = -x; putchar('-');
	}
	if (x > 9) wr(x / 10);
	putchar(x % 10 + '0');
}

struct tt {
	int f, p; // 武力值，居住地 
}ed[N];

struct edge {
	int l, r;
	multiset<int> s;
}tree[N * 4];

inline void push_up(auto& p, multiset<int>& lson, multiset<int>& rson) {
	p.clear();
	int cnt = 0;
	if (lson.size() == 0 && rson.size() == 0) return;
	if (lson.size() == 0) {
		auto it3 = rson.end();
		it3--;
		while (cnt <= K) {
			p.insert(*it3);
			if (it3 == rson.begin()) break;
			it3--;
			cnt++;
		}
		return; 
	}
	if (rson.size() == 0) {
		auto it4 = lson.end();
		it4--;
		while (cnt <= K) {
			p.insert(*it4);
			if (it4 == lson.begin()) break;
			it4--;
			cnt++;
		}
		return;
	}
	auto it = lson.end(), it2 = rson.end();
	it--, it2--;
	int flg = 0, flg1 = 0;
	do {
		if ((*it) >= (*it2)) {
			p.insert(*it);
			cnt++;
			if (it == lson.begin()) {
				flg = 1;
				break;
			}
			if (cnt > K) break;
			it--;
		}
		else {
			p.insert(*it2);
			cnt++;
			if (it2 == rson.begin()) {
				flg1 = 1;
				break;
			}
			if (cnt > K) break;
			it2--;
		}
	} while (cnt <= K);
	do {
		if (flg) break;
		p.insert(*it);
		cnt++; 
		if (it == lson.begin()) break;
		if (cnt > K) break;
		it--;
	} while (cnt <= K);
	do {
		if (flg1) break;
		p.insert(*it2);
		cnt++;
		if (it2 == rson.begin()) break;
		if (cnt > K) break;
		it2--;
	} while (cnt <= K);
}

void build(int p, int l, int r) {
	tree[p].l = l, tree[p].r = r; 
	if (l == r)  {
		for (auto v : a[nw[l]]) {
			tree[p].s.insert(v);
		}
		return;
	}
	int mid = (l + r) >> 1;
	build(ls, l, mid);
	build(rs, mid + 1, r);
	push_up(tree[p].s, tree[ls].s, tree[rs].s);
}

void modify_e(int p, int x, int v) {
	if (tree[p].s.find(v) != tree[p].s.end()) {
		tree[p].s.erase(tree[p].s.find(v));
	}
	if (tree[p].l == tree[p].r) {
		return;
	}
	int mid = (tree[p].l + tree[p].r) >> 1;
	if (x <= mid) modify_e(ls, x, v);
	else modify_e(rs, x, v);
	push_up(tree[p].s, tree[ls].s, tree[rs].s);
}

void modify_a(int p, int x, int v) {
	if (tree[p].l == tree[p].r) {
		tree[p].s.insert(v);
		return;
	}
	int mid = (tree[p].l + tree[p].r) >> 1;
	if (x <= mid) modify_a(ls, x, v);
	else modify_a(rs, x, v);
	push_up(tree[p].s, tree[ls].s, tree[rs].s);
}

multiset<int> tmpr;

multiset<int> query(int p, int l, int r) {
	if (l > tree[p].r || r < tree[p].l) return tmpr;
	if (l <= tree[p].l && tree[p].r <= r) {
		return tree[p].s;
	}
	auto x = query(ls, l, r), y = query(rs, l, r);
	multiset<int> res;
	if (x.size() == 0) return y;
	if (y.size() == 0) return x;
	push_up(res, x, y);
	return res;
}

void dfs(int u, int fa, int depth) {
	sz[u] = 1; fat[u] = fa; dep[u] = depth;
	for (auto v : G[u]) {
		if (v == fa) continue;
		dfs(v, u, depth + 1);
		sz[u] += sz[v];
		if (sz[v] > sz[son[u]]) son[u] = v;
	}
}

void dfs2(int u, int fa, int t) {
	top[u] = t; id[u] = ++idx; nw[idx] = u;
	if (son[u]) dfs2(son[u], u, t);
	for (auto v : G[u]) {
		if (v == fa || v == son[u]) continue;
		dfs2(v, u, v); 
	}
}

auto query_path(int x, int y) {
	multiset<int> ans;
	while (top[x] != top[y]) {
		if (dep[top[x]] > dep[top[y]]) {
			auto se = query(1, id[top[x]], id[x]);
			auto tmp = ans;
			push_up(ans, tmp, se);
			x = fat[top[x]];
		}
		else {
			auto se = query(1, id[top[y]], id[y]);
			auto tmp = ans;
			push_up(ans, tmp, se);
			y = fat[top[y]];
		}
	}
	if (dep[x] > dep[y]) {
		auto se = query(1, id[y], id[x]);
			auto tmp = ans;
		push_up(ans, tmp, se);
	}
	else {
		auto se = query(1, id[x], id[y]);
			auto tmp = ans;
		push_up(ans, tmp, se);
	}
	return ans;
}


signed main() {
	cin >> n;
	_for(i, 1, n - 1) {
		int u, v;
		u = read(), v = read();
		G[u].push_back(v);
		G[v].push_back(u);
	}
	cin >> m;
	_for(i, 1, m) ed[i].f = read(),ed[i].p = read(), a[ed[i].p].push_back(ed[i].f);
	dfs(1, 0, 1);
	dfs2(1, 0, 1);
	cin >> Q >> K;
	build(1, 1, n);
	_for(cas, 1, Q) {
		int op, x, y;
		op = read(), x = read(), y = read();
		if (op == 1) {
			auto res = query_path(x, y);
			if (res.size() == 0) puts("-1");
			else {
				auto it = --res.end();
				int cnt = 1;
				while (cnt <= K) {
					cnt++;
					wr(*it);
					putchar(' ');
					if (it == res.begin()) break;
					it--;
				}
				puts("");
			}
		}
		if (op == 2) {
			modify_e(1, id[ed[x].p], ed[x].f);
			ed[x].p = y;
			modify_a(1, id[ed[x].p], ed[x].f);
		}
		if (op == 3) {
			modify_e(1, id[ed[x].p], ed[x].f);
			ed[x].f = y;
			modify_a(1, id[ed[x].p], ed[x].f);
		}
	}
}
```
