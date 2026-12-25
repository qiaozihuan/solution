码农题。

下面简称 Alice 为 A，Bob 为 B。

首先当 $[c, d] \subseteq [a, b]$ 时此时肯定是 OK 的，直接向中间走即可。

收到上面的启发，我们想到可以让 A 尽量向左走，B 尽量向右走，直到不能再走为止，此时的区间若包含 $[c,d]$，那么就有解，否则无解。

如何计算这个最终的区间呢？我们固定 A 与 B 的交汇点，设 $L_i, R_i$ 表示 A 在 $i$，B 在 $i + 1$ 时，A 最左或最右能走到的位置。

那么，最终的区间就是 $[L_i, R_i + 1]$，相信对于左端点位置是没有疑问的，对于右端点位置为啥是 $R_i + 1$？显然，因为如果 B 不在 $R_i + 1$，那么 A 还可以向右走，$R_i$ 就还会变大。

所以，最后的最大区间就是

$$[\max_{i = a}^{b - 1} L_i, \max_{i = a}^{b - 1} R_i + 1 ].$$

对于静态区间最大值，我们直接用一个 ST 表存储即可。

现在考虑如何计算 $L_i$ 和 $R_i$。我们对每一个 $i$ 记录两个数组 $mxp_i$ 和 $mnp_i$ 分别表示 $i$ 通过跳板可以到达的最大或最小位置，所以，$i$ 仅通过 $\le 1$ 次跳板所跳到的位置就是 $[mnp_i, mxp_{i + 1} - 1]$，右端点的取值和上文的道理是相同的。那么，我们对于 $i$ 向 $[mnp_i, mxp_{i + 1} - 1]$ 的所有点连边，然后计算 $i$ 可以走到的最左或最右的点，具体的，用 Tarjan 缩点得到一个 DAG，对于 $L_i$ 和 $R_i$ 分别跑一次 DP 求解即可。

但是，我们发现，这样子连边的数量的数量级是 $O(n^2)$ 的，会直接双超。所以，考虑线段树优化建边（更详细的可以看 P5025 的题解），对于一个点 $u$，其表示的是 $[l_u, r_u]$ 的点。每次 $i$ 向区间连边就把它拆成 $\log n$ 段，然后把这个段对应的点相连即可。那么这样每次就只用连 $\log n$ 条边，总连边数就是 $O(n \log n)$ 的。

前面的步骤仍是相同的。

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
		if (x > 9) wt(x / 10);
		putchar(x % 10 + '0');
	}
	inline void wt(string s) { rep(i, 0, s.size() - 1) putchar(s[i]); }
}
using namespace OI;
const int N = 1e6 + 2;
int n, m, Q, mxv, mxp[N], mnp[N], to[N], L[N], R[N], lx[N], rx[N], deg[N];
int rmn[N][21], rmx[N][21], lc[N], rc[N], stk[N], dfn[N], low[N], scc[N], col, tim, top;
vector<int> g[N], e[N];
// L[i], R[i] 是最终的答案
// lx[i]，rx[i] 是每个节点初始时对应的区间的左右端点
// lc[i], rc[i] 是联通块一整块所对应的左右端点
void build(int u, int l, int r) {
	lx[u] = l, rx[u] = r;
	if (l == r) return to[l] = u, mxv = max(mxv, u), void();
	g[u].push_back(ls), g[u].push_back(rs); // 向儿子连边
	build(ls, l, mid), build(rs, mid + 1, r);
}
void upd(int u, int l, int r, int ql, int qr, int k) {
	if (ql <= l && r <= qr) return g[k].push_back(u);
	if (ql <= mid) upd(ls, l, mid, ql, qr, k);
	if (qr > mid) upd(rs, mid + 1, r, ql, qr, k);
}
void tarjan(int u) {
	dfn[u] = low[u] = ++tim, stk[++top] = u;
	for (int v : g[u]) 
		if (!dfn[v]) tarjan(v), low[u] = min(low[u], low[v]);
		else if (!scc[v]) low[u] = min(low[u], dfn[v]);
	if (dfn[u] <= low[u]) {
		lc[++col] = n + 1; // 先设置成极大值
		while (stk[top] != u) {
			int p = stk[top--]; scc[p] = col;
			lc[col] = min(lc[col], lx[p]);
			rc[col] = max(rc[col], rx[p]);
		}
		scc[stk[top--]] = col;
		lc[col] = min(lc[col], lx[u]);
		rc[col] = max(rc[col], rx[u]);
	}
}
inline int RMX(int l, int r) {
	int k = log2(r - l + 1);
	return max(rmx[l][k], rmx[r - (1 << k) + 1][k]);
}
inline int RMN(int l, int r) {
	int k = log2(r - l + 1);
	return min(rmn[l][k], rmn[r - (1 << k) + 1][k]);
}
signed main() {
	n = rd(), m = rd(), build(1, 1, n);
	rep(i, 1, n) mnp[i] = mxp[i] = i;
	rep(i, 1, m) {
		int x = rd(), y = rd();
		mxp[x] = max(mxp[x], y), mnp[x] = min(mnp[x], y);
	}
	rep(i, 1, n - 1) {
		int p = mnp[i], q = mxp[i + 1] - 1;
		if (p <= q) upd(1, 1, n, p, q, to[i]);
	}
	rep(i, 1, mxv) if (!dfn[i]) tarjan(i); 
	queue<int> q;
	rep(u, 1, mxv) for (int v : g[u]) 
		if (scc[u] != scc[v]) e[scc[v]].push_back(scc[u]), deg[scc[u]]++; // 反向建边，方便后面的计算
	rep(i, 1, col) if (!deg[i]) q.push(i);
	rep(i, 1, col) L[i] = lc[i], R[i] = rc[i];
	while (q.size()) {
		int u = q.front(); q.pop();
		for (int v : e[u]) {
			L[v] = min(L[v], L[u]), R[v] = max(R[v], R[u]);
			if (--deg[v] == 0) q.push(v);
		}
	}
	rep(i, 1, n) rmn[i][0] = L[scc[to[i]]], rmx[i][0] = R[scc[to[i]]];
	rep(j, 1, 20) rep(i, 1, n - (1 << j) + 1) // ST 表
		rmn[i][j] = min(rmn[i][j - 1], rmn[i + (1 << (j - 1))][j - 1]),
		rmx[i][j] = max(rmx[i][j - 1], rmx[i + (1 << (j - 1))][j - 1]);
	Q = rd();
	for (int a, b, c, d; Q--;) {
		a = rd(), b = rd(), c = rd(), d = rd();
		int xp = RMN(a, b - 1), np = RMX(a, b - 1) + 1;
		if (xp <= c && d <= np) wt("YES\n");
		else wt("NO\n");
	}
	return 0;
}
```
