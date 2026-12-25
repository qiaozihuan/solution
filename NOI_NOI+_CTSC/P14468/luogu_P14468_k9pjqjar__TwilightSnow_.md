DDP 模版题（好吧其实是弱化版）。

记得当时模拟赛的时候出了这道题，想到了树剖，可惜那个时候不会 DDP，留到现在才写。

先提前说一嘴：矩阵乘法时方向非常重要，一定要弄清楚再写代码，不然你就会像我一样调试 3h。

先想想序列上怎么做，设 $f_{i, j}$ 表示前 $i$ 个点中红点个数减蓝点个数为 $j$ 时的最大价值（$-2 \le j \le 2$，实现的时候偏移一下即可）。

分讨一下，很容易得到转移方程式：

- 当 $-2 < j < 2$ 时，$f_{i,j} = \max(f_{i - 1,j - 1} + c_i, f_{i - 1, j + 1} + p_i)$。
- 当 $j = -2$ 时，$f_{i,j} = f_{i - 1,j + 1} + p_i$。
- 当 $j = 2$ 时，$f_{i, j} = f_{i - 1, j - 1} + c_i$。

树上怎么做？也是相似的，把 $\operatorname{path}(u,v)$ 抽出来做就可以了。

但是，但是，每次查询 $O(len)$（$len$ 为路径长度）的啊，这不直接 T 飞了？有没有一种方式可以优化转移的速度呢？诶还真有，那就是矩阵！我们尝试把一次转移刻画成一次矩阵乘法，这样，只需要预处理或用线段树维护矩阵乘积就可以了！

显然，这是一个 $(\max, +)$ 的矩阵，我们想要得到的答案向量为

$$
\begin{pmatrix} f_{u, 0} \\ f_{u, 1} \\ f_{u,2} \\ f_{u,3} \\ f_{u,4} \end{pmatrix}
$$

初始时，其为

$$
\begin{pmatrix} -\infty \\ -\infty \\ 0 \\ -\infty \\ -\infty \end{pmatrix}
$$

那么，易得转移矩阵

$$
\begin{pmatrix} -\infty & p_u & -\infty & -\infty & -\infty \\ c_u & -\infty & p_u & -\infty & -\infty \\ -\infty & c_u & -\infty & p_u & -\infty \\ -\infty & -\infty & c_u & -\infty & p_u \\ -\infty & -\infty & -\infty & c_u & -\infty \end{pmatrix}
$$

设这个矩阵为 $M_u$，答案向量为 $res_u$，那么，一次转移就可以描述成 $res_u = M_v \times res_v$。

所以，设从 $u$ 到 $v$ 这条路径上的点为 $s_k, s_{k - 1}, \dots s_1$，最终的答案向量就是

$$
\prod_{i = 1}^k M_{s_i} \times res_u.
$$

用两棵线段树维护即可（一棵维护从浅到深的矩阵乘积，一棵维护从深到浅的矩阵乘积，因为矩阵乘法不满足交换律），时间复杂度 $O(k^3(n + q) \log^2 n)$（其实极限数据不太能过，~~但是我们树剖常数小啊~~！就算你按 DDP 加强版的方法卡，我仍然可以对每一个链开一颗线段树处理，~~依旧卡不到~~）。

后话：其实这道题可以用倍增做到 $O(k^3(n + q) \log n)$ 的，而且代码要简短很多，但是当时我没想那么多就直接按 DDP 的做了（~~谁懂这种绝望感~~），倍增做法就留给读者思考了。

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
const int N = 1e5 + 2, INF = 1e16;
int n, m, f[N][5], c[N], p[N], dfn[N], to[N], top[N], dep[N], fa[N], sz[N], son[N], tim;
vector<int> g[N];
struct mat {
	int a[5][5], r, c;
	mat() { r = c = 0; rep(i, 0, 4) rep(j, 0, 4) a[i][j] = -INF; }
	mat(int _r, int _c) { r = _r, c = _c; rep(i, 0, 4) rep(j, 0, 4) a[i][j] = -INF; }
	inline int& operator()(int x, int y) { return a[x][y]; }
	inline mat operator*(mat b) {
		mat res(r, b.c);
		rep(i, 0, r) rep(j, 0, c) rep(k, 0, b.c)
			res(i, k) = max(res(i, k), a[i][j] + b(j, k));
		return res;
	}
} t[2][N << 2], mt[N], val[N];
void dfs1(int u, int fat) {
	dep[u] = dep[fa[u] = fat] + 1, sz[u] = 1;
	val[u].r = 4, val[u](2, 0) = 0;
	mt[u].r = mt[u].c = 4;
	rep(i, 1, 4) mt[u](i, i - 1) = c[u];
	rep(i, 1, 4) mt[u](i - 1, i) = p[u];
	for (int v : g[u]) if (v != fat) 
		dfs1(v, u), sz[u] += sz[v], (sz[son[u]] < sz[v]) && (son[u] = v);
}
void dfs2(int u, int tp) {
	to[dfn[u] = ++tim] = u, top[u] = tp;
	if (son[u]) dfs2(son[u], tp);
	for (int v : g[u]) if (v != fa[u] && v != son[u]) dfs2(v, v);
}
inline mat ml(mat x, mat y, int op) { return op ? y * x : x * y; }
void build(int u, int l, int r) {
	if (l == r) return t[0][u] = t[1][u] = mt[to[l]], void();
	build(ls, l, mid), build(rs, mid + 1, r);
	t[0][u] = t[0][ls] * t[0][rs], t[1][u] = t[1][rs] * t[1][ls];
}
mat qry(int u, int l, int r, int ql, int qr, int op) {
	if (ql <= l && r <= qr) return t[op][u];
	if (qr <= mid) return qry(ls, l, mid, ql, qr, op);
	if (ql > mid) return qry(rs, mid + 1, r, ql, qr, op);
	return ml(qry(ls, l, mid, ql, qr, op), qry(rs, mid + 1, r, ql, qr, op), op);
}
int DP(int u, int v) {
	int x = 0, y = 1, st = u;
	mat res[2]; res[0].r = res[1].r = res[0].c = res[1].c = 4;
	rep(i, 0, 1) rep(j, 0, 4) res[i](j, j) = 0;
	while (top[u] != top[v]) {
		if (dep[top[u]] < dep[top[v]]) swap(u, v), swap(x, y);
		if (!x) res[x] = qry(1, 1, n, dfn[top[u]], dfn[u], x) * res[x];
		else res[x] = res[x] * qry(1, 1, n, dfn[top[u]], dfn[u], x);
		u = fa[top[u]];
	} 
	if (dep[u] < dep[v]) swap(u, v), swap(x, y);
	if (!x) res[x] = qry(1, 1, n, dfn[v], dfn[u], x) * res[x];
	else res[x] = res[x] * qry(1, 1, n, dfn[v], dfn[u], x);
	mat dp = res[1] * res[0] * val[st]; int ans = -INF;
	rep(i, 0, 4) ans = max(ans, dp(i, 0));
	return ans;
}
signed main() {
	n = rd(), m = rd();
	rep(i, 1, n) c[i] = rd();
	rep(i, 1, n) p[i] = rd();
	rep(i, 1, n - 1) {
		int u = rd(), v = rd();
		g[u].push_back(v), g[v].push_back(u);
	}
	dfs1(1, 0), dfs2(1, 1), build(1, 1, n);
	for (int u, v; m--;) {
		u = rd(), v = rd();
		wt(DP(u, v)), wt("\n");
	}
	return 0;
}
```
