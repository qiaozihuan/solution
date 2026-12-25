题意：给定一棵树，每个点有颜色，$q$ 次询问问满足 $u$ 的颜色是 $r_1$，$v$ 的颜色是 $r_2$，且 $u$ 是 $v$ 的祖先的点对 $(u,v)$ 有多少对。

看到颜色出现次数总数是 $n$ 考虑根号分治。

对于出现次数超过 $B$ 的只有 $O(\frac{n}{B})$ 种，我们可以暴力预处理它们的答案，要处理 $x$ 作为某一参数的答案是简单的：对于每种颜色，要处理 $r_1=x$ 时的答案，是问它们的祖先里有多少个 $x$，这个可以作根到它的前缀和，一次 DFS 解决；若要处理 $r_2=x$ 的询问，则是问子树里有多少个 $x$，这个也可以一次 DFS，复杂度 $O(\frac{n^2}{B})$。

对于出现次数不超过 $B$ 的颜色，我们直接暴力做就好了，由于 $r_1,r_2$ 的次数都不超过 $B$，其实是 $B$ 个询问 $B$ 个点的一维数点，注意每次询问重新排序是 $O(qB\log B)$ 的，事实上可以提前排好序，这样就可以 $O(qB)$。

由于 $O(n)=O(q)$，我们取 $B=\sqrt n$ 可以做到 $O(n\sqrt n)$ 的复杂度。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mkp make_pair
using namespace std;
typedef long long ll;
typedef long double lf;
const int N = 2e5 + 5, B = 449, inf = 0x3f3f3f3f;
template<typename T> inline bool chkmax(T &x, const T &y) {
	return (x < y) && (x = y, true);
}
template<typename T> inline bool chkmin(T &x, const T &y) {
	return (y < x) && (x = y, true);
}
int n, m, q, c[N], idx, dfn[N], rdfn[N], siz[N], hvy[N], sum;
int ans1[B][25005], ans2[B][25005];
vector<int> col[N], g[N];
vector<pair<int, int>> qr[N];
inline void dfs(int u, int rt) {
	static int ord = 0;
	dfn[u] = ++ord;
	for (int v : g[u])
		if (v != rt)
			dfs(v, u);
	rdfn[u] = ord;
}
inline void dfs1(int u, int rt, int cl) {
	ans1[idx][c[u]] += sum;
	sum += (c[u] == cl);
	for (int v : g[u])
		if (v != rt)
			dfs1(v, u, cl);
	sum -= (c[u] == cl);
}
inline void dfs2(int u, int rt, int cl) {
	siz[u] = 0;
	for (int v : g[u]) {
		if (v != rt) {
			dfs2(v, u, cl);
			siz[u] += siz[v];
		}
	}
	ans2[idx][c[u]] += siz[u];
	siz[u] += (c[u] == cl);
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin >> n >> m >> q;
	for (int i = 1, fa; i <= n; i++) {
		if (i > 1) {
			cin >> fa;
			g[fa].pb(i);
		}
		cin >> c[i], col[c[i]].pb(i);
	}
	dfs(1, 0);
	for (int i = 1; i <= m; i++) {
		if (col[i].size() > B) {
			hvy[i] = ++idx;
			dfs1(1, 0, i), dfs2(1, 0, i);
		} else {
			for (int j : col[i])
				qr[i].pb(dfn[j] - 1, -1), qr[i].pb(rdfn[j], 1);
			sort(qr[i].begin(), qr[i].end()), sort(col[i].begin(), col[i].end(), [&](int i, int j) -> bool { return dfn[i] < dfn[j]; });
		}
	}
	while (q--) {
		int r1, r2;
		cin >> r1 >> r2;
		if (hvy[r1])
			cout << ans1[hvy[r1]][r2] << endl;
		else if (hvy[r2])
			cout << ans2[hvy[r2]][r1] << endl;
		else {
			int res = 0, i = -1;
			for (auto [x, op] : qr[r1]) {
				while (i + 1 < col[r2].size() && dfn[col[r2][i + 1]] <= x)
					i++;
				res += op * (i + 1);
			}
			cout << res << endl;
		}
	}
	return 0;
}
```
