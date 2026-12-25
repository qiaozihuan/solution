前情提要：这是一个复杂度为 $O(n+m\log n)$ 的做法。

对于一道有子树操作和链查询的题目来说，最无脑的处理肯定是扔到树链剖分上去。但由于这道题的询问 $q(u,v) $ 可以转化为 $q(u,1)+q(v,1)-q(lca,1)-q(fa_{lca},1)$，所以说如果能够直接维护到根的链和，就能规避掉树链剖分。后文中我们将一个点 $x$ 到根的链和称为这个点的权值 $val_x$。

在一次修改 $x\ k$ 中，对于 $x$ 子树中的点 $y$，其权值的增加量为 $Fib_k+Fib_{k+1}+...+Fib_{k-dep_x+dep_y}$。根据一个众所周知的结论 $Fib_1+Fib_2+...+Fib_i=Fib_{i+2}-1$（数学归纳法易证），我们可以将 $\Delta val_y$ 写成 $Fib_{k-dep_x+dep_y+2}-Fib_{k+1}$。后者只和 $k$ 有关，可以直接在线段树维护区间加，而前者可以整理为 $F_{(k-dep_x+2)+dep_y}$，是对 $Fib_{dep_y}$ 进行了一次位移，并且同一次询问中位移量均相等。

对斐波那契数列的位移看似很难办，但实际上我们矩阵乘法求斐波那契数列的时候就相当于在快速位移！所以说，设斐波那契转移矩阵为 $F$，则需要做的就是给所有 $x$ 子树中的 $y$ 同时乘上 $F^{k-dep_x+2}$ 并加到权值中。这正是线段树能做到的事情，因此用线段树维护权值向量与懒标记矩阵就可以完成本题。

另外，由于常数问题，朴素的做法甚至跑不过双 $\log$。因此我们需要一点优化。首先，由于底数固定所以使用光速幂就可以规避掉快速幂的 $\log$。然后，由于下传懒标记的常数很大，可以给线段树的节点维护一个空标记表示这个点的懒标记是否为空，如果为空就可以跳过不下传。加上这些优化后跑起来的效果就不错了。

下面附上代码：
```
#include <bits/stdc++.h>
#define file(x) freopen(#x ".in", "r", stdin); freopen(#x ".out", "w", stdout);
#define int long long
#define pb push_back
#define ls (x << 1)
#define rs ((x << 1) ^ 1)
#define mid ((l + r) >> 1)
using namespace std;
constexpr int N = 1e5 + 5;
constexpr int L = 1e3;
constexpr int mod = 1e9 + 7;
int n, m, f[N], fa[N][20], dep[N], dfn[N], siz[N], plc[N], tag[N], ans[N], nowtag, idx, up, pup;
char c;
vector <int> e[N];
struct Matrix{
	int val[2][2];
	Matrix () { memset(val, 0, sizeof val); }
	Matrix operator + (const Matrix &another) const {
		Matrix ret;
		for (int i = 0; i < 2; ++i) for (int j = 0; j < 2; ++j) ret.val[i][j] = (val[i][j] + another.val[i][j]) % mod;
		return ret;
	}
	Matrix operator * (const Matrix &another) const {
		Matrix ret;
		for (int i = 0; i < 2; ++i) for (int k = 0; k < 2; ++k) for (int j = 0; j < 2; ++j) ret.val[i][j] = (ret.val[i][j] + val[i][k] * another.val[k][j]) % mod;
		return ret;
	}
	void clear() { memset(val, 0, sizeof val); }
} now, Up, pUp;
struct FastMatrix{
	Matrix bas, mat[6][L];
	void init() {
		mat[0][0].val[0][0] = mat[0][0].val[1][1] = mat[0][0].val[2][2] = 1;
		mat[1][0].val[0][0] = mat[1][0].val[1][1] = mat[1][0].val[2][2] = 1;
		mat[2][0].val[0][0] = mat[2][0].val[1][1] = mat[2][0].val[2][2] = 1;
        mat[3][0].val[0][0] = mat[3][0].val[1][1] = mat[3][0].val[2][2] = 1;
        mat[4][0].val[0][0] = mat[4][0].val[1][1] = mat[4][0].val[2][2] = 1;
        mat[5][0].val[0][0] = mat[5][0].val[1][1] = mat[5][0].val[2][2] = 1;
		for (int i = 1; i < L; ++i) mat[0][i] = mat[0][i - 1] * bas;
		mat[1][1] = mat[0][L - 1] * mat[0][1];
		for (int i = 2; i < L; ++i) mat[1][i] = mat[1][i - 1] * mat[1][1];
		mat[2][1] = mat[1][L - 1] * mat[1][1];
		for (int i = 2; i < L; ++i) mat[2][i] = mat[2][i - 1] * mat[2][1];
        mat[3][1] = mat[2][L - 1] * mat[2][1];
		for (int i = 2; i < L; ++i) mat[3][i] = mat[3][i - 1] * mat[3][1];
        mat[4][1] = mat[3][L - 1] * mat[3][1];
		for (int i = 2; i < L; ++i) mat[4][i] = mat[4][i - 1] * mat[4][1];
        mat[5][1] = mat[4][L - 1] * mat[4][1];
		for (int i = 2; i < L; ++i) mat[5][i] = mat[5][i - 1] * mat[5][1];
	}
	void pw(int x) {
		now = mat[0][x % L], x /= L;
		now = now * mat[1][x % L], x /= L;
		now = now * mat[2][x % L], x /= L;
        now = now * mat[3][x % L], x /= L;
        now = now * mat[4][x % L], x /= L;
        now = now * mat[5][x % L];
	}
} mat1, mat2;
struct Vector {
	int val[2];
	Vector () { memset(val, 0, sizeof val); }
	Vector operator + (const Vector &another) const {
		Vector ret;
		for (int i = 0; i < 2; ++i) ret.val[i] = (val[i] + another.val[i]) % mod;
		return ret;
	}
	Vector operator * (const Matrix &another) const {
		Vector ret;
		for (int i = 0; i < 2; ++i) for (int j = 0; j < 2; ++j) ret.val[i] = (ret.val[i] + val[j] * another.val[j][i]) % mod;
		return ret;

	}
};
struct Node { bool emp = true; int val, laz, bas; Vector Val, Bas; Matrix Laz; } tree[N << 2];
void pushup(int x) { tree[x].val = (tree[ls].val + tree[rs].val) % mod, tree[x].Val = tree[ls].Val + tree[rs].Val; }
void update(int x) { tree[x].val = (tree[x].val + tree[x].bas * pup) % mod, tree[x].Val = tree[x].Val + tree[x].Bas * pUp, tree[x].laz = (tree[x].laz + pup) % mod, tree[x].Laz = tree[x].Laz + pUp, tree[x].emp = false; }
void pushdown(int x) {
    if (tree[x].emp) return;
	pup = tree[x].laz, swap(pUp, tree[x].Laz), tree[x].laz = 0, tree[x].Laz.clear(), tree[x].emp = true, update(ls), update(rs);
}
void build(int l, int r, int x) {
	if (l == r) return (plc[l] = x), void();
	build(l, mid, ls);
	build(mid + 1, r, rs);
}
void push(int l, int r, int x) {
	if (l == r) return (tree[x].bas = 1), void();
	push(l, mid, ls);
	push(mid + 1, r, rs);
	tree[x].bas = tree[ls].bas + tree[rs].bas;
	tree[x].Bas = tree[ls].Bas + tree[rs].Bas;
}
void modify(int l, int r, int x, int y, int z) {
	if (y <= l && r <= z) return pup = up, memcpy(pUp.val, Up.val, sizeof Up.val), update(x);
	pushdown(x);
	if (y <= mid) modify(l, mid, ls, y, z);
	if (z > mid) modify(mid + 1, r, rs, y, z);
	pushup(x);
}
int query(int l, int r, int x, int y) {
	if (!y) return 0;
	if (l == r) return (tree[x].val + tree[x].Val.val[0]) % mod;
	pushdown(x);
	if (y <= mid) return query(l, mid, ls, y);
	return query(mid + 1, r, rs, y);
}
void dfs(int x, int z) {
	dfn[x] = ++idx, siz[x] = 1;
	for (int y : e[x]) if (y != z) fa[y][0] = x, dep[y] = dep[x] + 1, dfs(y, x), siz[x] += siz[y];
	tree[plc[dfn[x]]].Bas.val[0] = f[dep[x]];
	tree[plc[dfn[x]]].Bas.val[1] = f[dep[x] - 1];
}
int lca(int x, int y) {
	if (dep[x] < dep[y]) swap(x, y);
	for (int i = 19; ~i; --i) if (dep[fa[x][i]] >= dep[y]) x = fa[x][i];
	if (x == y) return x;
	for (int i = 19; ~i; --i) if (fa[x][i] != fa[y][i]) x = fa[x][i], y = fa[y][i];
	return fa[x][0];
}
void pw(int x) { x >= 0 ? mat1.pw(x) : mat2.pw(-x); }
int Query(int l, int r, int x, int y) {
	if (tag[y] == nowtag) return ans[y];
	tag[y] = nowtag, ans[y] = query(l, r, x, y);
	return ans[y];
}
signed main() {
	cin.tie(0) -> sync_with_stdio(false);
	memset(tag, -1, sizeof tag);
	mat1.bas.val[0][0] = mat1.bas.val[0][1] = mat1.bas.val[1][0] = 1;
	mat2.bas.val[0][1] = mat2.bas.val[1][0] = 1, mat2.bas.val[1][1] = -1;
	mat1.init(), mat2.init();
	cin >> n >> m;
	f[1] = 1;
	for (int i = 2; i <= n; ++i) f[i] = (f[i - 2] + f[i - 1]) % mod;
	for (int i = 2, x, y; i <= n; ++i) cin >> x >> y, e[x].pb(y), e[y].pb(x);
	build(1, n, 1), dep[1] = 1, dfs(1, 0), push(1, n, 1);
	for (int j = 1; j <= 19; ++j) for (int i = 1; i <= n; ++i) fa[i][j] = fa[fa[i][j - 1]][j - 1];
    for (int i = 1, x, y; i <= m; ++i) {
		cin >> c >> x >> y;
		if (c == 'U') {
			nowtag = i;
			pw(y + 1), up = (mod - now.val[1][0]) % mod;
			pw(y - dep[x] + 2), swap(Up, now);
			modify(1, n, 1, dfn[x], dfn[x] + siz[x] - 1);
		}
		if (c == 'Q') {
			int l = lca(x, y);
			cout << (Query(1, n, 1, dfn[x]) + Query(1, n, 1, dfn[y]) - Query(1, n, 1, dfn[l]) - Query(1, n, 1, dfn[fa[l][0]]) + mod + mod) % mod  << '\n';
		}
	}
}
```
