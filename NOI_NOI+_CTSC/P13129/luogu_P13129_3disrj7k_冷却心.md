考虑放在序列上的弱化，此时需要支持前缀修改所有 $a_i \ne c$ 的位置 $i$，使其 $a_i\gets c,b_i\gets z$。发现对于 $a_i$ 是一个前缀颜色段合并，所以用两个线段树分别维护 $a_i$ 和 $b_i$，支持区间赋值。查询直接在两棵树上单点查询，修改则考虑用一个数据结构维护颜色段信息，如果和当前操作的 $c$ 同色那么不变，否则把当前段的 $b_i$ 赋值为 $z$。最后把涉及到的颜色段合并。因为是前缀修改所以直接选用栈维护颜色段信息即可。由于一次操作至多增加一个颜色段，所以总颜色段数 $O(n+q)$，总时间复杂度 $O((n+q)\log n)$。

放到树上。用树剖转化为序列问题，那么对每个重链做上述过程即可。由于单次修改重链条数 $O(\log n)$，总复杂度 $O((n+q)\log^2 n)$，常数不大直接通过。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 1e6 + 10;
int n, Q; vector<int> G[N];

#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
struct Sgt {
int tr[N << 2];
void build(int p, int l, int r) {
	if (l == r) { tr[p] = 0; return ; }
	int mid = (l + r) >> 1; tr[p] = -1; build(ls(p), l, mid), build(rs(p), mid + 1, r);
}
void pushdown(int p) { if (tr[p] != -1) tr[ls(p)] = tr[rs(p)] = tr[p], tr[p] = -1; }
void update(int p, int l, int r, int x, int y, int k) {
	if (x > r || y < l) return ;
	if (x <= l && y >= r) { tr[p] = k; return ; }
	int mid = (l + r) >> 1; pushdown(p);
	update(ls(p), l, mid, x, y, k), update(rs(p), mid + 1, r, x, y, k);
	return ;
}
int query(int p, int l, int r, int x) {
	if (l == r) return tr[p];
	int mid = (l + r) >> 1; pushdown(p);
	return (x <= mid ? query(ls(p), l, mid, x) : query(rs(p), mid + 1, r, x));
}
} sgta, sgtb;

struct Info { int l, r, c; }; vector<Info> stk[N];
int hson[N], top[N], depth[N], sz[N], fa[N], dfn[N], dfncnt;
void DFS1(int u, int f) {
	depth[u] = depth[f] + 1, sz[u] = 1, fa[u] = f;
	for (int v : G[u]) if (v != f) {
		DFS1(v, u); sz[u] += sz[v];
		if (sz[v] > sz[hson[u]]) hson[u] = v;
	}
}
void DFS2(int u, int f) {
	dfn[u] = ++ dfncnt;
	if (hson[u]) top[hson[u]] = top[u], DFS2(hson[u], u);
	for (int v : G[u]) if (v != hson[u] && v != f) top[v] = v, DFS2(v, u);
	stk[top[u]].push_back({dfn[u], dfn[u], 0});
}


void modify(int x, int c, int k) {
	while (x) {
		int t = top[x], p = dfn[x];
		while (!stk[t].empty() && stk[t].back().l <= dfn[x]) {
			auto [l, r, c0] = stk[t].back(); stk[t].pop_back(); 
			if (r <= dfn[x]) {
				if (c != c0)
					sgta.update(1, 1, n, l, r, c), sgtb.update(1, 1, n, l, r, k);
			} else {
				if (c == c0) p = r;
				else {
					sgta.update(1, 1, n, l, dfn[x], c); sgtb.update(1, 1, n, l, dfn[x], k);
					stk[t].push_back({dfn[x] + 1, r, c0});
				}
			}
		}
		stk[t].push_back({dfn[t], p, c}); x = fa[t];
	}
	return ;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n >> Q;
	for (int i = 2, u; i <= n; i ++) {
		cin >> u; G[i].push_back(u), G[u].push_back(i);
	}
	top[1] = 1; DFS1(1, 0); DFS2(1, 0); sgta.build(1, 1, n), sgtb.build(1, 1, n);
	for (int i = 1, o, x, y; i <= Q; i ++) {
		cin >> o >> x;
		if (o == 1) cin >> y, modify(x, y, i);
		else cout << sgta.query(1, 1, n, dfn[x]) << " " << sgtb.query(1, 1, n, dfn[x]) << "\n";
	}
	return 0;
}
```
