板完了。

一个点 $u$ 一步能到达的范围为一个连通块，其边界要么为原图边界，要么权值 $>w_u+L$。

因此考虑建立原图的大根笛卡尔重构树，具体地说，从小到大加入点，加入一个点 $u$ 时将其相邻的那些连通块的最大值点的父亲设为它。

这样点 $u$ 一步能跳到的范围为其最浅的权值 $\le w_u+L$ 的祖先 $\text{top}_u$ 的子树，因此 $u$ 跳到 $v$ 的最小步数即为 $u$ 通过跳 $\text{top}_u$ 使得 $v\in\text{subtree}(u)$ 的最小步数，可以直接用倍增求解。

注意 $w_0$ 需要设得足够大。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 3e5 + 5, dx[] = {1, 0, -1, 0}, dy[] = {0, 1, 0, -1};
int n, m, t, L, q, a[N], Fa[N], fa[N], Log[N], dep[N], tot, dfn[N], mxd[N], to[N][19], top[N][19];
basic_string<int> G[N];
struct point { int id, x, y, w; } b[N];
int get(int x) { return x == Fa[x] ? x : Fa[x] = get(Fa[x]); }
void merge(int x, int f) { Fa[x = get(x)] = f; if (x != f) fa[x] = f, G[f] += x; }
void dfs(int u) {
	dep[u] = dep[fa[u]] + 1, dfn[u] = ++tot, to[u][0] = fa[u];
	for (int i = 1, _ = Log[dep[u]]; i <= _; i++) to[u][i] = to[to[u][i - 1]][i - 1];
	int x = u; for (int i = Log[dep[u]]; ~i; i--) if (a[to[x][i]] <= a[u] + L) x = to[x][i];
	top[u][0] = x; for (int i = 1, _ = Log[t]; i <= _; i++) top[u][i] = top[top[u][i - 1]][i - 1];
	for (int v : G[u]) dfs(v); mxd[u] = tot;
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m >> L, a[0] = INT_MAX;
	for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++) cin >> a[++t], b[t] = {t, i, j, a[t]};
	sort(b + 1, b + 1 + t, [](const point &a, const point &b) { return a.w < b.w; });
	for (int i = 1; i <= t; i++) {
		Fa[b[i].id] = b[i].id;
		for (int j = 0; j < 4; j++) {
			int X = b[i].x + dx[j], Y = b[i].y + dy[j], id = (X - 1) * m + Y;
			if (X >= 1 && X <= n && Y >= 1 && Y <= m && Fa[id]) merge(id, b[i].id);
		}
	}
	for (int i = 1; i <= t; i++) sort(G[i].begin(), G[i].end()), G[i].erase(unique(G[i].begin(), G[i].end()), G[i].end());
	for (int i = 2; i <= t; i++) Log[i] = Log[i >> 1] + 1;
	int rt = 0; for (int i = 1; i <= t; i++) if (!fa[i]) { rt = i; break; } assert(rt), dfs(rt);
	cin >> q; while (q--) {
		int x1, y1, x2, y2; cin >> x1 >> y1 >> x2 >> y2;
		int u = (x1 - 1) * m + y1, v = (x2 - 1) * m + y2, ans = 0;
		for (int i = Log[t]; ~i; i--) if (dfn[v] < dfn[top[u][i]] || mxd[top[u][i]] < dfn[v]) u = top[u][i], ans |= 1 << i;
		u = top[u][0], cout << (dfn[u] <= dfn[v] && dfn[v] <= mxd[u] ? ans + 1 : -1) << '\n';
	}
}
```
