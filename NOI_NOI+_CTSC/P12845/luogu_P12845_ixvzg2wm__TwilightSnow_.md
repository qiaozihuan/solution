类似的题：[\[KOI 2026 #2\] 杂技](https://www.luogu.com.cn/problem/P17198)、[\[SNOI2017\] 炸弹](https://www.luogu.com.cn/problem/P5025)。

很好的题，就是码量有点大。

将所有炸弹按坐标从小到大排序并从 $1$ 开始编号，对于每个炸弹，我们二分找出它能引爆的炸弹并连边，然后缩点，在缩完点的图上连边（原来的跨越两个连通块的边要连上），那么需要引爆的炸弹数就是入度为 $0$ 的连通块的个数。

显然会 TLE，考虑线段树优化建边，具体来说，我们用线段树上的一个点 $u$ 表示其管辖范围 $[l_u, r_u]$ 内的所有点，对于每一个 $u$，向它的左右儿子连边。那么，对于一个点，若其要向 $[l_u,r_u]$ 连边，那么只需要向 $u$ 连边即可。那么一个点最多向 $\log n$ 个点连边，总时间复杂度 $O(n\log n)$。

但是这显然是错误的（对于样例会输出 $1$），让我们来想想为什么？显然，一个连通块可以引爆必须要满足它包含了炸弹，但是，由于我们新建出来了很多点，所以会导致有的连通块是不含任何炸弹的！而我们尝试引爆它们，就会导致答案错误。

那怎么办？我们用一个数组 $mk$ 标记该连通块是否包含炸弹，同时，用 $vis$ 数组标记该连通块之前是否已经有炸弹被引爆了（如果有这个连通块就不用引爆了），跑一遍拓扑排序计算答案即可。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= (int)t; i++)
#define pre(i, s, t) for (int i = s; i >= (int)t; i--)
#define ls u << 1
#define rs u << 1 | 1
#define mid (((l) + (r)) >> 1)
namespace OI {
#ifdef _WIN32
#define getchar _getchar_nolock
#define putchar _putchar_nolock
#else 
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif
	inline int rd() {
		int x = 0, f = 1; char c = getchar();
		while (!isdigit(c)) { if (c == '-') f = -1; c = getchar(); }
		while (isdigit(c)) x = x * 10 + c - '0', c = getchar();
		return x * f;
	}
	inline void wt(int x) {
		if (x < 0) putchar('-'), x = -x;
		if (x == 0) return putchar('0'), void();
		string str;
		while (x) str.push_back(x % 10 + '0'), x /= 10;
		reverse(begin(str), end(str));
		for (char &c : str) putchar(c);
	}
	inline void wt(string str) { for (char &c : str) putchar(c); }
}
using namespace OI;
const int N = 8e5 + 10;
int n, tot, mk[N], st[N], vis[N], deg[N], to[N], dfn[N], low[N], stk[N], scc[N], tim, top, col;
vector<int> g[N], e[N], vec;
struct node { int p, l, r; } bm[N];
// mk[i]标记连通块i是否包含炸弹
// st[i]标记该点是否是炸弹
// vis[i]标记连通块之前是否有连通块已经引爆
// bm[i]记录每个炸弹的信息
// g[i]为线段树优化建边的图，e[i]为新图
// to[i]表示i对应的线段树中的编号
inline bool cmp(node &x, node &y) { return x.p < y.p; }
void build(int u, int l, int r) {
	if (l == r) return to[l] = u, tot = max(tot, u), void();
	g[u].push_back(ls), g[u].push_back(rs);
	build(ls, l, mid), build(rs, mid + 1, r);
}
void upd(int u, int l, int r, int ql, int qr, int x) {
	if (ql <= l && r <= qr) return g[x].push_back(u);
	if (ql <= mid) upd(ls, l, mid, ql, qr, x);
	if (qr > mid) upd(rs, mid + 1, r, ql, qr, x);
}
void tarjan(int u) {
	dfn[u] = low[u] = ++tim, stk[++top] = u;
	for (int v : g[u]) 
		if (!dfn[v]) tarjan(v), low[u] = min(low[u], low[v]);
		else if (!scc[v]) low[u] = min(low[u], dfn[v]);
	if (dfn[u] == low[u]) {
		col++;
		while (stk[top] != u) scc[stk[top]] = col, mk[col] |= st[stk[top--]];
		scc[stk[top]] = col, mk[col] |= st[stk[top--]];
	}
}
signed main() {
	n = rd(), build(1, 1, n); int res = 0;
	rep(i, 1, n) {
		int p = rd(), l = rd(), r = rd();
		bm[i] = {p, p - l, p + r};
		vec.push_back(p);
	}
	sort(bm + 1, bm + n + 1, cmp);
	sort(begin(vec), end(vec));
	rep(i, 1, n) {
		st[to[i]] = 1;
		int L = lower_bound(begin(vec), end(vec), bm[i].l) - begin(vec) + 1,
			R = upper_bound(begin(vec), end(vec), bm[i].r) - begin(vec);
		upd(1, 1, n, L, R, to[i]);
	}
	rep(i, 1, tot) if (!dfn[i]) tarjan(i);
	rep(u, 1, tot) for (int v : g[u]) 
		if (scc[u] != scc[v]) deg[scc[v]]++, e[scc[u]].push_back(scc[v]);
	queue<int> q;
	rep(i, 1, col) if (!deg[i]) q.push(i);
	while (q.size()) {
		int u = q.front(); q.pop();
		if (mk[u] && !vis[u]) { // 满足引爆条件
			res++;
			for (int v : e[u]) vis[v] = 1;
		} else if (vis[u]) for (int v : e[u]) vis[v] = 1;
		for (int v : e[u]) if (--deg[v] == 0) q.push(v); 
	}
	return wt(res), 0;
}
```
:::
