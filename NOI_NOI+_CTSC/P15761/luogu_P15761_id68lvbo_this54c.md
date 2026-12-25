分块做法和线性对数做法都太难写了，这里介绍一种小常数且实现简单的做法。

对于判断集合相等这个东西可以直接可重集哈希，即对值随机赋权加起来自然溢出，这个东西卡不掉。

然后把路径和树上差分，拆成四个根链和，现在考虑维护根链和。

发现加入或删除一个点，只会对这点子树内部的点的根链和造成贡献，于是直接用树状数组维护区间加单点查就做完了。

然后最后套一个整体二分，常数极小。

```cpp
#include <bits/stdc++.h>
#include <random>
#define N 200010
#define ull unsigned long long
using namespace std;
mt19937_64 rnd(time(0));
int n, x, m;
vector<int> nxt[N];
int st[21][N], lg[N], dfc, dfn[N], ed[N];
ull w[N];
void dfs(int u, int f)
{
	st[0][dfn[u] = ++dfc] = f;
	for (int v : nxt[u])
		if (v != f)
			dfs(v, u);
	ed[u] = dfc;
}
inline int gt(int u, int v) { return dfn[u] < dfn[v] ? u : v; }
inline int lca(int u, int v)
{
	if (u == v) return u;
	if ((u = dfn[u]) > (v = dfn[v])) swap(u, v);
	int k = lg[v - u++];
	return gt(st[k][u], st[k][v - (1 << k) + 1]);
}
ull t[N];
inline void mdf(int p, ull v) { for (int i = p; i <= n; i += i & -i) t[i] += v; }
inline void mdf(int l, int r, ull v) { mdf(l, v), mdf(r + 1, 0 - v); }
inline ull query(int p) { ull res = 0; for (int i = p; i; i -= i & -i) res += t[i]; return res; }
vector<int> pos[N];
int ans[N];
struct qry { int a, b, c, d, ps; }q[N], q1[N], q2[N];
inline ull query(int u, int v)
{
	int l = lca(u, v); int f = st[0][dfn[l]];
	return query(dfn[u]) + query(dfn[v]) - query(dfn[l]) - query(dfn[f]);
}
void bs(int l, int r, int ql, int qr)
{
	if (l == r)
	{
		for (int i = ql; i <= qr; i++) ans[q[i].ps] = l;
		return;
	}
	int mid = (l + r) >> 1, cnt1 = 0, cnt2 = 0;
	for (int i = l; i <= mid; i++)
		for (int p : pos[i])
			mdf(dfn[p], ed[p], w[i]);
	for (int i = ql; i <= qr; i++)
	{
		ull x = query(q[i].a, q[i].b), y = query(q[i].c, q[i].d);
		if (x == y) q2[cnt2++] = q[i];
		else q1[cnt1++] = q[i];
	}
	for (int i = l; i <= mid; i++)
		for (int p : pos[i])
			mdf(dfn[p], ed[p], 0 - w[i]);
	for (int i = 0; i < cnt1; i++) q[ql + i] = q1[i];
	for (int i = 0; i < cnt2; i++) q[ql + cnt1 + i] = q2[i];
	bs(l, mid, ql, ql + cnt1 - 1);
	bs(mid + 1, r, ql + cnt1, qr);
}
signed main()
{
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	lg[0] = -1;
	for (int i = 1; i <= n; i++) w[i] = rnd(), lg[i] = lg[i >> 1] + 1;
	static int u, v;
	for (int i = 1; i < n; i++) cin >> u >> v, nxt[u].push_back(v), nxt[v].push_back(u);
	for (int i = 1; i <= n; i++) cin >> x, pos[x].push_back(i);
	dfs(1, 0);
	for (int i = 1; i <= lg[n]; i++)
		for (int j = 1; j + (1 << i) - 1 <= n; j++)
			st[i][j] = gt(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
	cin >> m;
	static int a, b, c, d;
	for (int i = 1; i <= m; i++) cin >> a >> b >> c >> d, q[i] = { a,b,c,d,i };
	bs(1, n + 1, 1, m);
	for (int i = 1; i <= m; i++) cout << ans[i] - 1 << '\n';
	return 0;
}
```
