**[P1600 [NOIP2016 提高组] 天天爱跑步](https://www.luogu.com.cn/problem/P1600)**

扫描线选手秒了。

> - 给出 $n$ 个点的树和 $m$ 条路径，每个点有参数 $w_i$，对于每个点 $i$ 求出有多少条路径上的第 $w_i+1$ 个点是 $i$。
> - $n,m\le 3\times 10^5$。

重剖。考虑维护一个平面 $P_1$，定义一个点 $(x,y)$ 的权值为点 $x$ 在多少条路径上是第 $y$ 个点。为了配合重剖，把 $x$ 先映射到 $\text{dfn}$ 序上，即：$(x,y)$ 的权值表示 $\text{dfn}_u=x$ 的点 $u$ 在多少条路径上是第 $y$ 个点。

考虑维护前 $i$ 条路径对应的平面信息，加入一条路径就做出相应的修改。

显然，若一条路径上的点 $\text{dfn}$ 序依次为 $p_1,\dots,p_k$，则所有 $(p_i,i)$ 的权值都要 $+1$。

注意到 $i$ 是连续的排名，而 $\text{dfn}$ 序被剖分成了 $\mathcal{O}(\log n)$ 个连续的区间，考虑每一段重链的修改。可以发现每一次修改相当于给一条斜率为 $1$ 或 $-1$ 的线段上的整点权值整体 $+1$。

现在问题变成 $\mathcal{O}(m\log n)$ 次斜线加、$\mathcal{O}(n)$ 次单点查。分别算斜率为 $1$ 和 $-1$ 的直线的贡献。以斜率为 $1$ 为例。

注意到每条斜线的截距是唯一的。因此考虑一个新平面 $
P_2$，点 $(x,y)$ 的权值表示 $P_1$ 中 $(x,x+y)$ 的权值。那么相当于在 $P_2$ 上横线加、单点查询。把横线看成退化的矩形容易扫描线 + BIT 维护。

注意截距可能负，要加一个偏移量。

时间复杂度为 $\mathcal{O}\left(m\log ^2n\right)$，空间复杂度为 $\mathcal{O}(m\log n)$。她过了。


```cpp
#include <bits/stdc++.h>
using namespace std; const int N = 3e5, M = 6e5;
int n, m, w[N], f[N], h[N], s[N], d[N], t[N], dfn[N], cnt, ans[N], id[N];
vector<int> g[N], q1[M], q2[M];
struct node { int l, r; };
struct adds { int l, r, v; }; vector<adds> g1[M], g2[M];
struct BIT {
	int a[N]; void U(int x, int v) { for (; x < N; x += x & -x) a[x] += v; }
	int Q(int x) { int r = 0; for (; x; x -= x & -x) r += a[x]; return r; }
	void F(int l, int r, int v) { U(l, v); U(r + 1, -v); }
} t1, t2;
void dfs(int u) {
	s[u] = 1;
	for (int v : g[u])
		if (v != f[u]) {
			d[v] = d[u] + 1; f[v] = u; dfs(v);
			s[u] += s[v]; if (s[v] > s[h[u]]) h[u] = v;
		}
}
void DFS(int u, int p) {
	t[u] = p; dfn[u] = ++cnt; id[cnt] = u; if (h[u]) DFS(h[u], p);
	for (int v : g[u]) if (v != f[u] && v != h[u]) DFS(v, v);
}
void add1(int x, int l, int r, int v) {
	g1[x].emplace_back(adds{l, r, v});
	g1[x + 1].emplace_back(adds{l, r, -v});
}
void add2(int x, int l, int r, int v) {
	g2[x].emplace_back(adds{l, r, v});
	g2[x + 1].emplace_back(adds{l, r, -v});
}
void path(int u, int v) {
	vector<node> x, y;
	while (t[u] != t[v])
		if (d[t[u]] > d[t[v]])
			x.emplace_back(node{dfn[t[u]], dfn[u]}), u = f[t[u]];
		else y.emplace_back(node{dfn[t[v]], dfn[v]}), v = f[t[v]];
	if (d[u] < d[v]) y.emplace_back(node{dfn[u], dfn[v]});
	else x.emplace_back(node{dfn[v], dfn[u]});
	reverse(y.begin(), y.end());
	int cnt = 0;
	for (auto [l, r] : x) {
		add1(r + cnt, l, r, 1);
		cnt += r - l + 1;
	}
	for (auto [l, r] : y) {
		add2(n + cnt - l, l, r, 1);
		cnt += r - l + 1;
	}
}
int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, u, v; i < n; ++i)
		scanf("%d%d", &u, &v), g[u].emplace_back(v), g[v].emplace_back(u);
	dfs(1); DFS(1, 0);
	for (int i = 1; i <= n; ++i) {
		cin >> w[i]; q1[dfn[i] + w[i]].emplace_back(dfn[i]);
		q2[n + w[i] - dfn[i]].emplace_back(dfn[i]);
	}
	for (int i = 1, s, t; i <= m; ++i) scanf("%d%d", &s, &t), path(s, t);
	for (int i = 1; i < M; ++i) {
		for (auto [l, r, v] : g1[i]) t1.F(l, r, v);
		for (int u : q1[i]) ans[id[u]] += t1.Q(u);
	}
	for (int i = 1; i < M; ++i) {
		for (auto [l, r, v] : g2[i]) t2.F(l, r, v);
		for (int u : q2[i]) ans[id[u]] += t2.Q(u);
	}
	for (int i = 1; i <= n; ++i) printf("%d ", ans[i]); return 0;
}
```
但我们还是认为她是过不了的。考虑到修改的形式被我们强化了。其实可以对同一条横线上的点权差分，则变成单点修改、某一条横线的前缀查询。

考虑按照修改的 $x$ 坐标从小到大扫描线，维护每一条横线当前的前缀和，则变成单点修改。数组维护，查询只需要访问对于截距的前缀和数组即可。

时空复杂度均为 $\mathcal{O}(m\log n)$。



```cpp
#include <bits/stdc++.h>
#define eb emplace_back
using namespace std; const int N = 3e5, M = 6e5;
int n, m, w[N], f[N], h[N], s[N], d[N], t[N], dfn[N], cnt, ans[N], id[N], sum[M], q1[N], q2[N];
vector<int> g[N]; struct node { int l, r; }; vector<node> g1[M], g2[M];
void dfs(int u) {
	s[u] = 1;
	for (int v : g[u])
		if (v != f[u]) {
			d[v] = d[u] + 1; f[v] = u; dfs(v);
			s[u] += s[v]; if (s[v] > s[h[u]]) h[u] = v;
		}
}
void DFS(int u, int p) {
	t[u] = p; dfn[u] = ++cnt; id[cnt] = u; if (h[u]) DFS(h[u], p);
	for (int v : g[u]) if (v != f[u] && v != h[u]) DFS(v, v);
}
void add1(int x, int l, int r, int v) { g1[l].eb(node{x, v}); g1[r + 1].eb(node{x, -v}); }
void add2(int x, int l, int r, int v) { g2[l].eb(node{x, v}); g2[r + 1].eb(node{x, -v}); }
void path(int u, int v) {
	vector<node> x, y;
	while (t[u] != t[v])
		if (d[t[u]] > d[t[v]]) x.eb(node{dfn[t[u]], dfn[u]}), u = f[t[u]];
		else y.eb(node{dfn[t[v]], dfn[v]}), v = f[t[v]];
	if (d[u] < d[v]) y.eb(node{dfn[u], dfn[v]}); else x.eb(node{dfn[v], dfn[u]});
	reverse(y.begin(), y.end()); int cnt = 0;
	for (auto [l, r] : x) add1(r + cnt, l, r, 1), cnt += r - l + 1;
	for (auto [l, r] : y) add2(n + cnt - l, l, r, 1), cnt += r - l + 1;
}
int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, u, v; i < n; ++i) scanf("%d%d", &u, &v), g[u].eb(v), g[v].eb(u);
	dfs(1); DFS(1, 0);
	for (int i = 1; i <= n; ++i)
		scanf("%d", &w[i]), q1[dfn[i]] = dfn[i] + w[i], q2[dfn[i]] = n + w[i] - dfn[i];
	for (int i = 1, s, t; i <= m; ++i) scanf("%d%d", &s, &t), path(s, t);
	for (int i = 1; i <= n; ++i) {
		for (auto [x, v] : g1[i]) sum[x] += v; ans[id[i]] = sum[q1[i]];
	}
	memset(sum, 0, sizeof sum);
	for (int i = 1; i <= n; ++i) {
		for (auto [x, v] : g2[i]) sum[x] += v; ans[id[i]] += sum[q2[i]];
	}
	for (int i = 1; i <= n; ++i) printf("%d ", ans[i]); return 0;
}
```
