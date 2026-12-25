不难把题意转化为需要维护合法的 $x$ 的集合，然后是集合运算的表达式求值，根据一贯的套路，用值域线段树维护每个数在不在集合里，于是要完成若干区间赋 `0/1`，区间翻转操作。

分析一下表达式树怎么建，`'|', '&', '^'` 的儿子是下一个，`'!'` 的儿子可以是自己，也可以是 `"()"`（当然想办法去除掉重复的，不过有些麻烦），`"()"` 的儿子可以是任意一个“IOI 函数”，`"[]"` 是独立的。

对于相邻的运算优先级相同的**极长**表达式，考虑把它们串在一起，然后后缀计算（`'!'` 计算的需要）。

我们令 `expression(P)` 返回一个最高规则至少为 `P` 的表达式的节点编号，写出来就是这样：

```cpp
struct Node {
	int op, nxt, son;
	Node() = default;
	Node(int x, int y, int z) {
		op = x, nxt = y, son = z;
	}
} t[N];
inline int newnode(int x, int y, int z) {
	static int idx = 0;
	int p = ++idx;
	t[p] = Node(x, y, z);
	return p;
}
inline int getint() {
	int res = 0;
	char ch = s[ptr];
	while (isdigit(ch))
		res = res * 10 + ch - '0', ch = s[++ptr];
	return res;
}
inline int expression(const int P) {
	int p;
	if (P == 1) {
		ptr++, p = newnode(P, getint(), 0), ptr++;
	} else if (P == 2) {
		if (s[ptr] == '(') {
			ptr++, p = expression(6), ptr++;
		} else
			p = expression(P - 1);
	} else if (P == 3) {
		if (s[ptr] == '!')
			ptr++, p = newnode(P, expression(P), 0);
		else
			p = expression(P - 1);
	} else {
		p = expression(P - 1);
		while (ptr <= n && s[ptr] == "&^|"[P - 4])
			ptr++, p = newnode(P, p, expression(P - 1));
	}
	return p;
}
```

然后在表达式树上 dfs 和线段树操作，有两种搞法，我们规定 $n$ 是不同的数的大小，上界就十万多种，一种是启发式合并，每次把轻儿子里面的值的序列搞出来，然后把它们构成的连续段的取值转移到重儿子上面，是 $O(n\log^2n+q\log n)$ 的。

另一种考虑直接线段树合并，一次区间覆盖至多产生 $O(\log n)$ 个节点，由于我们所有的区间取反操作要么是对一棵线段树的根操作（即 `'!'`），要么是对两个至少有一个是全 `0/1` 连续段的区间合并（即 `'^'`），所以复杂度还是对的，合并过程中产生的空节点都是全 `0`，对复杂度也没影响，复杂度 $O((n+q)\log n)$。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mkp make_pair
typedef long long ll;
typedef unsigned long long ull;
using namespace std;
template<typename T> inline bool chkmin(T &x, const T &y) {
	return (y < x) && (x = y, true);
}
template<typename T> inline bool chkmax(T &x, const T &y) {
	return (x < y) && (x = y, true);
}
constexpr int N = 1e6 + 5, LG = 30;
int n, q, ptr = 1, m = 0, stk[N * LG], top, all[N], ctag[N * LG], rtag[N * LG], val[N * LG], ls[N * LG], rs[N * LG], rt[N];
char s[N];
struct Node {
	int op, nxt, son;
	Node() = default;
	Node(int x, int y, int z) {
		op = x, nxt = y, son = z;
	}
} t[N];
inline int newnode(int x, int y, int z) {
	static int idx = 0;
	int p = ++idx;
	t[p] = Node(x, y, z);
	return p;
}
inline int getint() {
	int res = 0;
	char ch = s[ptr];
	while (isdigit(ch))
		res = res * 10 + ch - '0', ch = s[++ptr];
//	cerr << res << '\n';
	all[++m] = res;
	return res;
}
inline int expression(const int P) {
//	cerr << ptr << ' ' << s[ptr] << ' ' << P << '\n';
	int p;
	if (P == 1) {
		ptr++, p = newnode(P, getint(), 0), ptr++;
	} else if (P == 2) {
		if (s[ptr] == '(') {
			ptr++, p = expression(6), ptr++;
		} else
			p = expression(P - 1);
	} else if (P == 3) {
		if (s[ptr] == '!')
			ptr++, p = newnode(P, expression(P), 0);
		else
			p = expression(P - 1);
	} else {
		p = expression(P - 1);
		while (ptr <= n && s[ptr] == "&^|"[P - 4])
			ptr++, p = newnode(P, p, expression(P - 1));
	}
	return p;
}
inline int alloc() {
	static int idx = 0;
	int p = top ? stk[top--] : ++idx;
	ls[p] = rs[p] = rtag[p] = val[p] = 0;
	ctag[p] = 0;
	return p;
}
inline void pushcov(int p, int c) {
	ctag[p] = val[p] = c;
	rtag[p] = 0;
}
inline void pushrev(int p) {
	if (ctag[p] != -1)
		ctag[p] ^= 1;
	else
		rtag[p] ^= 1;
	val[p] ^= 1;
}
inline void pushdown(int p) {
	if (!ls[p])
		ls[p] = alloc();
	if (!rs[p])
		rs[p] = alloc();
	if (ctag[p] != -1) {
		pushcov(ls[p], ctag[p]), pushcov(rs[p], ctag[p]);
		ctag[p] = -1;
	}
	if (rtag[p]) {
		pushrev(ls[p]), pushrev(rs[p]);
		rtag[p] = 0;
	}
}
inline void assign(int &p, int l, int r, int L, int R, int k) {
//	cerr << "ass\n";
	if (!p)
		p = alloc();
	if (L <= l && r <= R) {
		pushcov(p, k);
		return;
	}
	int mid = (0u + l + r) >> 1;
	pushdown(p);
	if (L <= mid)
		assign(ls[p], l, mid, L, R, k);
	if (R > mid)
		assign(rs[p], mid + 1, r, L, R, k);
}
inline void clr(int p) {
//	return;
	stk[++top] = p;
	if (ls[p])
		clr(ls[p]);
	if (rs[p])
		clr(rs[p]);
}
inline int merge(int u, int v, int l, int r, int op) {
//	assert(u != 0 && v != 0);
//	cerr << u << ' ' << v << ' ' << l << ' ' << r << ' ' << op << ' ' << "mrg\n";
	if (ctag[u] != -1) {
		if (ctag[u] == 0) {
			clr(op == 4 ? v : u);
			return op == 4 ? u : v;
		} else {
			clr(u);
			if (op == 4)
				return v;
			if (op == 5)
				return (pushrev(v), v);
			if (op == 6)
				return (pushcov(v, 1), v);
		}
	}
	if (ctag[v] != -1) {
		if (ctag[v] == 0) {
			clr(op == 4 ? u : v);
			return op == 4 ? v : u;
		} else {
			clr(v);
			if (op == 4)
				return u;
			if (op == 5)
				return (pushrev(u), u);
			if (op == 6)
				return (pushcov(u, 1), u);
		}
	}
	if (l == r) {
		stk[++top] = v;
		if (op == 4)
			val[u] &= val[v];
		if (op == 5)
			val[u] ^= val[v];
		if (op == 6)
			val[u] |= val[v];
		return u;
	}
	pushdown(u), pushdown(v);
	int mid = (l + r) >> 1;
	ls[u] = merge(ls[u], ls[v], l, mid, op), rs[u] = merge(rs[u], rs[v], mid + 1, r, op);
	stk[++top] = v;
	return u;
}
inline int query(int p, int l, int r, int x) {
	if (!p)
		return 0;
	if (l == r)
		return val[p];
	pushdown(p);
	int mid = (l + r) >> 1;
	if (x <= mid)
		return query(ls[p], l, mid, x);
	return query(rs[p], mid + 1, r, x);
}
inline void dfs(int u) {
	stack<Node> rev;
	for (int i = u; i; i = t[i].nxt) {
		rev.push(t[i]);
		int v = t[i].son;
		if (v)
			dfs(v);
		if (t[i].op == 1)
			break;
	}
	rt[u] = alloc();
	while (!rev.empty()) {
		auto [op, val, v] = rev.top();
		rev.pop();
		if (op == 1) {
			assign(rt[u], 1, m, lower_bound(all + 1, all + m + 1, val) - all, m, 1);
		} else if (op == 3) {
			if (!rt[u])
				rt[u] = alloc();
			pushrev(rt[u]);
		} else {
			rt[u] = merge(rt[u], rt[v], 1, m, op);
		}
	}
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
		cin >> s[i];
	int root = expression(6);
	vector<int> qry(q + 1);
	for (int i = 1; i <= q; i++) {
		cin >> qry[i];
		all[++m] = qry[i];
	}
	sort(all + 1, all + m + 1);
	m = unique(all + 1, all + m + 1) - all - 1;
	dfs(root);
	for (int i = 1; i <= q; i++)
		cout << (query(rt[root], 1, m, lower_bound(all + 1, all + m + 1, qry[i]) - all) ? "True" : "False") << '\n';
	return 0;
}
```
