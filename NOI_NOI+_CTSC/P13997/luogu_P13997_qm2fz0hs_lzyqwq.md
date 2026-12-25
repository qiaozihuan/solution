::::info[题意]


雫给你一棵 $n$ 个节点的树，节点编号为 $1 \sim n$，第 $i$ 个点有点权 $a_i$。

她向你提出了 $q$ 个问题，每次给出两个节点 $x, y$，设 $p_i$ 为 $x$ 到 $y$ 路径上的第 $i$ 个点（下标从 $0$ 开始），你需要求出：

$$
\bigoplus_{i = 0}^{\mathrm{dis}(x, y)} (a_{p_i} + i)
$$

$n,q\le 2\times 10^5$。

::::

将路径拆成 $x\rightsquigarrow \operatorname{LCA}(x,y)$ 和 $\text{LCA}(x,y)\rightsquigarrow y$ 两部分，稍微推一下可以发现我们实际上要求这样一个东西：

> 记点 $u$ 的深度为 $d_u$，权值为 $v_u$，每次询问给定 $k$，求一条路径上的点的 $v_u+k$ 的异或和。

拆位，考虑每一位对询问的贡献，记当前这一位为 $2^w$，容易发现 $2^{w+1}$ 及以上的位不会对答案的 $2^w$ 这一位产生贡献，因此去掉这部分，值域就被缩小到了 $[0,2^{w+1})$。我们相当于要求 $2^w$ 这一位上 $1$ 的个数，考虑怎样的两个数加起来会使得 $2^w$ 这一位为 $1$。显然，其最高位要么为 $2^{w+1}$，要么为 $2^w$，因此要满足 $v_u+k\in[2^w,2^{w+1}-1)\cup [2^{w+1}+2^w,2^{w+2})$。问题转化成链上数点，差分成根链，扫描线 + BIT 维护根链信息即可。事实上，我们只关心 $1$ 个数的奇偶性，所以 BIT 维护前缀异或和即可。

认为 $n,q$ 同阶，时间复杂度 $\mathcal{O}\left(n\log ^2 n\right)$，空间复杂度 $\mathcal{O}(n)$，常数巨大。

::::success[不保证每次提交都能通过的代码]
```cpp
#include <bits/stdc++.h>
#define eb emplace_back
using namespace std; const int N = 200005, L = 1 << 20;
int n, q, a[N], t[N], d[N], s[N], h[N], f[N], ans[N], b[2][N], c[2][N];
basic_string<int> g[N];
struct QR { int x, y, v, i; }; basic_string<QR> m[2];
struct Q2 { int x, y, l, r, i; }; basic_string<Q2> Q[N];
struct BIT {
	int a[L + 1];
	void U(int x, int v) { for (; x <= L; x += x & -x) a[x] ^= v; }
	int Q(int x) { int r = 0; for (; x; x -= x & -x) r ^= a[x]; return r; }
	int Q(int l, int r) { return Q(r) ^ Q(l - 1); }
} T[2];
void dfs(int u) {
	s[u] = 1; b[0][u] = a[u] - d[u] + L; b[1][u] = a[u] + d[u];
	for (int v : g[u])
		if (v != f[u]) {
			d[v] = d[u] + 1; f[v] = u; dfs(v);
			s[u] += s[v]; if (s[v] > s[h[u]]) h[u] = v;
		}
}
void DFS(int u, int p) {
	t[u] = p; if (h[u]) DFS(h[u], p);
	for (int v : g[u]) if (v != f[u] && v != h[u]) DFS(v, v);
}
int lca(int x, int y) {
	for (; t[x] != t[y]; x = f[t[x]]) if (d[t[x]] < d[t[y]]) swap(x, y);
	return d[x] < d[y] ? x : y;
}
void Dfs(int u, int w, int _) {
	T[_].U(c[_][u] + 1, 1);
	for (auto [x, y, l, r, i] : Q[u])
		ans[i] ^= (T[_].Q(x, y) ^ T[_].Q(l, r)) << w;
	for (int v : g[u]) if (v != f[u]) Dfs(v, w, _);
	T[_].U(c[_][u] + 1, 1);
}
void lzyqwq(int k) {
	int O = (1 << k + 1) - 1;
	for (int i = 1; i <= n; ++i)
		for (int j = 0; j <= 1; ++j) c[j][i] = b[j][i] & O;
	for (int _ = 0, w; _ <= 1; ++_) {
		for (int i = 0; i <= n; ++i) Q[i].clear();
		for (auto [x, y, v, i] : m[_])
			w = v & O, 
			Q[x] += Q2{max(1, (O + 1 >> 1) - w + 1), O + 1 - w,
			              O + 2 + (O + 1 >> 1) - w, (O + 1 << 1) - w, i},
			Q[y] += Q2{max(1, (O + 1 >> 1) - w + 1), O + 1 - w,
				       O + 2 + (O + 1 >> 1) - w, (O + 1 << 1) - w, i};
		Dfs(1, k, _);
	}
}
int main() {
	scanf("%d%d", &n, &q); for (int i = 1; i <= n; ++i) scanf("%d", &a[i]);
	for (int i = 1, u, v; i < n; ++i)
		scanf("%d%d", &u, &v), g[u] += v, g[v] += u;
	dfs(1); DFS(1, 1);
	for (int i = 1, x, y, l; i <= q; ++i)
		scanf("%d%d", &x, &y), l = lca(x, y), ans[i] = a[l] + d[x] - d[l],
		m[0] += QR{x, f[l], d[x], i},
		m[1] += QR{y, f[l], d[x] - (d[l] << 1) + L, i};
	for (int i = 18; i >= 0; --i) lzyqwq(i);
	for (int i = 1; i <= q; ++i) printf("%d\n", ans[i]); return 0;
}
```
::::
