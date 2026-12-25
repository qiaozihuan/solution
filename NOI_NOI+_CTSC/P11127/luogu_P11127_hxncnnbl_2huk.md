考虑 $u$ 前面有哪些点。

- 当 $x_u=1$ 时，$u$ 的左右子树都在它前面。否则当 $x_u=0$ 时，$u$ 的左子树会在它前面。
- 对于 $u$ 的所有祖先 $p$，如果 $u$ 在 $p$ 的右子树里，那么 $p$ 的左子树都在它前面。
- 对于 $u$ 的所有祖先 $p$，如果 $u$ 在 $p$ 的右子树中，那么当 $x_p=-1/0$ 时，$u$ 会在它前面。否则如果 $u$ 在 $p$ 的左子树中，那么当 $x_p=-1$ 时，$u$ 会在它前面。

前两种是容易处理的。对于第三种，两种 $p$ 的计算方法是类似的，现在只考虑计算“$u$ 在 $p$ 的右子树中且 $x_p=-1/0$”的 $p$ 数量。

考虑分块。先考虑整块怎么修改。如果这次操作把整块推平成了 $1$，那么查询时的答案就是 $0$。否则如果推平成了 $-1/0$，那么只需要快速查询这个块内有多少 $u$ 的祖先且 $u$ 在它的右子树中，也就是忽略 $x$ 的限制。这个东西可以预处理。每个块预处理一个 $b_{1 \dots n}$，初始全 $0$，然后枚举块内每个点 $i$，将 $i$ 的右子树对应的 dfs 序区间加一。

散块怎么修改？先把每个点的 $x$ 求出来，然后用类似预处理时的方法，每个块维护一个 $a_{1 \dots n}$ 表示这个块**没有 tag 时**每个点的合法祖先数量。散块重构前将 $a$ 清空，然后枚举整个块，对 $x=-1/0$ 的点做区间加。

查询时，如果所在块的标记是 $-1/0$ 就输出 $b$ 的值，如果标记是 $1$ 就输出 $0$，如果标记为空就输出 $a$ 的值。

$b$ 是静态的，单点求值是 $\mathcal O(1)$。但是这个 $a$ 总共区间加了 $\mathcal O(n^{1.5})$ 次，单点查了 $\mathcal O(n^{1.5})$ 次（每次查询时需要遍历所有块），上个树状数组的话最后复杂度会带 $\log$，不知道能不能过。

所以我们考虑不对每个块分别维护 $a$，而是全局维护一个 $a$，这个 $a$ 表示所有那些 tag 为空的块的 $a$ 的和。散块修改照样做，整块修改时，如果一个块原来是空 tag，我们直接枚举整个块，然后减去它对 $a$ 的贡献。这样复杂度是正确的，因为一次区间推平最多新产生 $\mathcal O(1)$ 个原本相同后来不全相同的块（类似 ODT）。这样单点查询降到了 $\mathcal O(n)$ 次，分块维护 $a$ 即可。

总复杂度 $\mathcal O(n \sqrt n)$。

这个题也是非常牛逼啊，连整块也暴力修改，然后通过均摊保证复杂度，十分震撼。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10, B = sqrt(N), M = N / B + 5;

int n, q, l[N], r[N], fa[N], sz[N], sum[N], L[N], R[N], id[N], tag[N], c[N], dl[N], dr[N], ts;
int b1[M][N], b2[M][N];

void dfs(int u) {
	dl[u] = ++ ts, sz[u] = 1;
	if (l[u]) sum[l[u]] = sum[u], dfs(l[u]), sz[u] += sz[l[u]];
	if (r[u]) sum[r[u]] = sum[u] + sz[l[u]], dfs(r[u]), sz[u] += sz[r[u]];
	dr[u] = ts;
}

struct DS {
	int a[N], sum[M];
	
	void modify(int l, int r, int d) {
		a[l] += d, sum[id[l]] += d;
		if (r < n) a[r + 1] -= d, sum[id[r + 1]] -= d;
	}
	
	int query(int x) {
		int res = 0;
		for (int i = 1; i < id[x]; ++ i ) res += sum[i];
		for (int i = L[id[x]]; i <= x; ++ i ) res += a[i];
		return res;
	}
}a1, a2;

void clear(int x) {
	if (tag[x] == -2) {
		for (int i = L[x]; i <= R[x]; ++ i ) {
			if (r[i] && (c[i] == -1 || c[i] == 0)) a1.modify(dl[r[i]], dr[r[i]], -1);
			if (l[i] && c[i] == -1) a2.modify(dl[l[i]], dr[l[i]], -1);
		}
	} else {
		for (int i = L[x]; i <= R[x]; ++ i ) c[i] = tag[x];
	}
	tag[x] = -2;
}

void build(int x) {
	assert(tag[x] == -2);
	for (int i = L[x]; i <= R[x]; ++ i ) {
		if (r[i] && (c[i] == -1 || c[i] == 0)) a1.modify(dl[r[i]], dr[r[i]], 1);
		if (l[i] && c[i] == -1) a2.modify(dl[l[i]], dr[l[i]], 1);
	}
}

void solve(int l, int r, int x) {
	if (id[l] == id[r]) {
		clear(id[l]);
		for (int i = l; i <= r; ++ i ) c[i] = x;
		build(id[l]);
	} else {
		clear(id[l]);
		for (int i = l; i <= R[id[l]]; ++ i ) c[i] = x;
		build(id[l]);
		
		for (int i = id[l] + 1; i < id[r]; ++ i ) {
			if (tag[i] == -2) {
				clear(i);
			}
			tag[i] = x;
		}
		
		clear(id[r]);
		for (int i = L[id[r]]; i <= r; ++ i ) c[i] = x;
		build(id[r]);
	}
}

int color(int x) {
	return tag[id[x]] == -2 ? c[x] : tag[id[x]];
}

int query(int x) {
	int res = a1.query(dl[x]) + a2.query(dl[x]);
	for (int i = 1; i <= id[n]; ++ i ) {
		const int c = tag[i];
		if (c == -1 || c == 0) res += b1[i][dl[x]];
		if (c == -1) res += b2[i][dl[x]];
	}
	return res;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; ++ i ) {
		cin >> l[i] >> r[i];
		fa[l[i]] = fa[r[i]] = i;
		id[i] = (i + B - 1) / B, L[id[i]] = L[id[i]] ?: i, R[id[i]] = i;
		c[i] = -1;
	}
	fa[0] = 0, dfs(1);
	for (int i = 1; i <= id[n]; ++ i ) {
		tag[i] = -2;
		for (int j = L[i]; j <= R[i]; ++ j ) {
			if (r[j]) {
				b1[i][dl[r[j]]] ++, b1[i][dr[r[j]] + 1] -- ;
				a1.modify(dl[r[j]], dr[r[j]], 1);
			}
			if (l[j]) {
				b2[i][dl[l[j]]] ++, b2[i][dr[l[j]] + 1] -- ;
				a2.modify(dl[l[j]], dr[l[j]], 1);
			}
		}
		for (int j = 1; j <= n; ++ j ) b1[i][j] += b1[i][j - 1], b2[i][j] += b2[i][j - 1];
	}
	while (q -- ) {
		int op, x;
		cin >> op;
		if (op == 1) {
			int l, r;
			cin >> l >> r >> x;
			solve(l, r, x);
		} else {
			cin >> x;
			int col = color(x), res = sum[x] + query(x) + 1;
			if (col == 1) res += sz[l[x]] + sz[r[x]];
			else if (col == 0) res += sz[l[x]];
			cout << res << '\n';
		}
	}
	return 0;
}
```
