唐诗树剖板子题。

操作一即维护区间加法，线段树板子。询问先树剖把路径分成 $O(k\log n)$ 个 dfn 区间，那么就是：维护一个 01 列，支持区间覆盖 $1$，全局查询为 $1$ 的位置的操作一带权和。这个可以在线段树上每个节点维护这个节点是否被覆盖过了，每次区间操作的时候如果当前节点以及被覆盖过了就直接推出，然后就是区间和。每次询问完需要把修改过的结点全部撤销。值得注意的是模数是 $2^{31}$ 所以 `unsigned int` 要把最高位去掉。

时间复杂度 $O(qk\log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define uint unsigned int
using namespace std;
const int N = 2e5 + 10;
int n, Q; vector<int> G[N];

int depth[N], fa[N], top[N], hson[N], sz[N], dfn[N], dfncnt;
void DFS1(int u, int f) {
	fa[u] = f; depth[u] = depth[f] + 1; sz[u] = 1;
	for (int v : G[u]) if (v != f) {
		DFS1(v, u); sz[u] += sz[v]; if (sz[v] > sz[hson[u]]) hson[u] = v;
	}
}
void DFS2(int u, int f) {
	dfn[u] = ++ dfncnt; if (hson[u]) { top[hson[u]] = top[u]; DFS2(hson[u], u); }
	for (int v : G[u]) if (v != f && v != hson[u]) top[v] = v, DFS2(v, u);
}

#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
uint trs[N << 2], tag[N << 2], trr[N << 2]; bool trc[N << 2]; int stk[N << 2], tp;
void f(int p, int l, int r, uint k) { trs[p] += (uint)(r - l + 1) * k; tag[p] += k; }
void pushdown(int p, int l, int r) {
	int mid = (l + r) >> 1; f(ls(p), l, mid, tag[p]); f(rs(p), mid + 1, r, tag[p]); tag[p] = 0;
}
void update1(int p, int l, int r, int x, int y, uint k) {
	if (x > r || y < l) return ;
	if (x <= l && y >= r) { f(p, l, r, k); return ; }
	int mid = (l + r) >> 1; pushdown(p, l, r);
	update1(ls(p), l, mid, x, y, k); update1(rs(p), mid + 1, r, x, y, k);
	trs[p] = trs[ls(p)] + trs[rs(p)]; return ;
}
void update2(int p, int l, int r, int x, int y) {
	if (x > r || y < l || trc[p]) return ;
	stk[++ tp] = p;
	if (x <= l && y >= r) { trc[p] = 1; trr[p] = trs[p]; return ; }
	int mid = (l + r) >> 1; pushdown(p, l, r);
	update2(ls(p), l, mid, x, y); update2(rs(p), mid + 1, r, x, y);
	trr[p] = trr[ls(p)] + trr[rs(p)]; return ;
}
void modify(int u, int v) {
	while (top[u] != top[v]) {
		if (depth[top[u]] < depth[top[v]]) swap(u, v);
		update2(1, 1, n, dfn[top[u]], dfn[u]); u = fa[top[u]];
	} if (depth[u] < depth[v]) swap(u, v);
	update2(1, 1, n, dfn[v], dfn[u]); return ;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1, u, v; i < n; i ++) {
		cin >> u >> v; G[u].push_back(v); G[v].push_back(u);
	} top[1] = 1; DFS1(1, 0); DFS2(1, 0);
	int opt, u, v, k; cin >> Q;
	while (Q --) {
		cin >> opt;
		if (!opt) { cin >> u >> v; update1(1, 1, n, dfn[u], dfn[u] + sz[u] - 1, v); }
		else {
			cin >> k;
			while (k --) { cin >> u >> v; modify(u, v); }
			cout << (trr[1] << 1 >> 1) << "\n";
			while (tp) { trr[stk[tp]] = 0; trc[stk[tp]] = false; tp --; }
		}
	}
	return 0;
}
```
