# 动态树 + 矩阵乘法
~~题意够简单了不说了。~~

求最大带权独立集就是不能选相邻两个点，求最大权值和。

用 $f_{u,0}$ 表示 $u$ 子树内且不选 $u$ 的最大带权独立集权值和，$f_{u,1}$ 表示 $u$ 子树内且选 $u$ 的最大带权独立集权值和。

显然有 $f_{u,0}=\sum_v \max(f_{v,0},f_{v,1}),f_{u,1}=\sum_v f_{v,0}$，$v$ 是 $u$ 的儿子。

暴力显然就是直接改点权，然后把 $u$ 到根路径上的答案更新一下，时间复杂度 $O(nm)$。

可以发现时间复杂度高是因为更新路径需要 $O(n)$，那怎么优化呢？动态树有一个技巧可以通过 `splay(x)` 把 $x$ 转到根，然后 $O(1)$ 更新这个点，这样的时间复杂度是 $O(\log n)$。

用矩阵乘法维护 DP 值，矩阵 $f_u$ 表示以 $u$ 为根的 splay 的答案，$voidf_u$ 表示以 $u$ 为根的 splay 不包含实儿子的答案，因为 `access` 的时候会更改虚儿子，需要更新 $voidf$，$f$ 就不用了，都是这棵子树内的，只是改了一下虚儿子。

`access` 的时候，加入虚儿子就把代价加上，然后把以前的虚儿子的代价减去即可。注意矩阵有的地方表示的一样，得同时修改。
### 踩坑记录
如果你 TLE 最后一个点，加上快读，不要用 `long long`。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc getchar
#define pc putchar
#endif
inline int read() {
	int res = 0;
	bool f = false;
	char ch = gc();
	while (!isdigit(ch)) {
		if (ch == '-') f = !f;
		ch = gc();
	}
	while (isdigit(ch)) res = (res << 3) + (res << 1) + (ch ^ 48), ch = gc();
	if (f) return -res;
	return res;
}
inline void write(int x) {
	string s = to_string(x);
	for (char ch : s) pc(ch);
}
const int N = 1e6 + 5, inf = 1e9;
struct matrix {
	int a[2][2] = { {-inf, -inf}, {-inf, -inf} };
	/*
	f0表示不选u，f1表示选u，-inf为不合法的位置
	|f0   f0|
	|f1 -inf|
	*/
	inline friend matrix operator * (matrix x, matrix y) {
		matrix res;
		for (int i = 0; i < 2; i++) for (int j = 0; j < 2; j++) for (int k = 0; k < 2; k++) res.a[i][j] = max(res.a[i][j], x.a[i][k] + y.a[k][j]);
		return res;
	}
};
struct LinkCutTree { int ch[2], fa; matrix f, voidf; } tree[N];
int a[N], n, m, f[N][2];
vector <int> e[N];
inline void pushup(int u) {
	tree[u].f = tree[u].voidf;
	if (tree[u].ch[0]) tree[u].f = tree[tree[u].ch[0]].f * tree[u].f;
	if (tree[u].ch[1]) tree[u].f = tree[u].f * tree[tree[u].ch[1]].f;
}
inline bool isroot(int u) { return u != tree[tree[u].fa].ch[0] && u != tree[tree[u].fa].ch[1]; }
inline int Get(int u) { return u == tree[tree[u].fa].ch[1]; }
inline void rotate(int u) {
	int y = tree[u].fa, z = tree[y].fa, chk = Get(u);
	if (!isroot(y)) tree[z].ch[Get(y)] = u;
	tree[y].ch[chk] = tree[u].ch[chk ^ 1];
	if (tree[u].ch[chk ^ 1]) tree[tree[u].ch[chk ^ 1]].fa = y;
	tree[u].ch[chk ^ 1] = y, tree[y].fa = u, tree[u].fa = z, pushup(y), pushup(u);
}
inline void splay(int u) {
	while (!isroot(u)) {
		int y = tree[u].fa;
		if (!isroot(y))
			if (Get(u) == Get(y)) rotate(y);
			else rotate(u);
		rotate(u);
	}
}
inline void access(int u) {
	for (int y = 0; u; y = u, u = tree[u].fa) {
		splay(u);
		if (tree[u].ch[1]) tree[u].voidf.a[0][0] += max(tree[tree[u].ch[1]].f.a[0][0], tree[tree[u].ch[1]].f.a[1][0]), tree[u].voidf.a[1][0] += tree[tree[u].ch[1]].f.a[0][0];
		if (y) tree[u].voidf.a[0][0] -= max(tree[y].f.a[0][0], tree[y].f.a[1][0]), tree[u].voidf.a[1][0] -= tree[y].f.a[0][0];
		tree[u].ch[1] = y, tree[u].voidf.a[0][1] = tree[u].voidf.a[0][0], pushup(u);
	}
}
void dfs(int u, int fa) {
	tree[u].fa = fa, f[u][1] = a[u];
	for (int v : e[u]) {
		if (v == fa) continue;
		dfs(v, u), f[u][1] += f[v][0], f[u][0] += max(f[v][0], f[v][1]);
	}
	tree[u].voidf.a[0][0] = tree[u].voidf.a[0][1] = tree[u].f.a[0][0] = tree[u].f.a[0][1] = f[u][0], tree[u].voidf.a[1][0] = tree[u].f.a[1][0] = f[u][1];
}
signed main() {
	ios::sync_with_stdio(false), in.tie(nullptr), out.tie(nullptr);
	n = read(), m = read();
	for (int i = 1; i <= n; i++) a[i] = read();
	for (int i = 1; i < n; i++) {
		int u = read(), v = read();
		e[u].push_back(v), e[v].push_back(u);
	}
	dfs(1, 0);
	int ans = 0;
	while (m--) {
		int x = read(), y = read();
		x ^= ans, access(x), splay(x), tree[x].voidf.a[1][0] += -a[x] + y, a[x] = y, pushup(x), ans = max(tree[x].f.a[0][0], tree[x].f.a[1][0]);
		write(ans), pc('\n');
	}
	return 0;
}
```
