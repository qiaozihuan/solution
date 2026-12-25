### 解题思路
我们首先考虑如何让 $a_i$ 变成 $b_i$，显然有一个 $j$ 使得 $a_j=b_i$，且 $i$ 与 $j$ 之间存在一条路径使得所有这条路径上的所有颜色都在 $[a_j,a_i]$ 内时，$a_j$ 的颜色就可以传递给 $i$。

如果对于每个点都可以转换成目标，那么必然可以完成全局的转换，调整操作顺序即可。

但是我们发现“存在一条路径”这个东西非常不好做，于是我们考虑维护某个颜色能传递的连通块。我们可以先得出对于一条边能传递的颜色区间，显然是 $[\max(b_u,b_v),\min(a_u,a_v)]$，因为如果颜色小于目标那么就不可逆，一定实现不了目标，如果大于原颜色就不存在传递。我们把它当成时间，线段树分治，就能知道对于某个值能传递的连通块。

到达线段树上一个时间点时，我们考虑对于所有初始为该值的位置能传递的连通块，标记在代表元上。对于目标为这个值的位置，直接查询代表元是否有标记即可。

### 代码实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
#define tests
// #define filetestin
// #define filetestout
const int N = 2e5 + 5;
int T = 1, n, m, a[N], b[N], u[N], v[N];
std::vector <int> va[N], vb[N];
bool ok, vis[N];

#define ls (x << 1)
#define rs (x << 1 | 1)
#define mid ((l + r) >> 1)
std::vector <int> e[N << 2];
int f[N], st[N], siz[N], tp;
void update (int x, int l, int r, int L, int R, int id)
{
	if (L > R)
		return;
	if (L <= l && r <= R)
		return e[x].push_back (id), void ();
	if (L <= mid)
		update (ls, l, mid, L, R, id);
	if (mid < R)
		update (rs, mid + 1, r, L, R, id);
}
int Find (int x)
	{return f[x] ^ x ? Find (f[x]) : x;}
void merge (int u, int v)
{
	int fu = Find (u), fv = Find (v);
	if (fu == fv)
		return;
	if (siz[fu] < siz[fv])
		std::swap (fu, fv);
	f[fv] = fu;
	siz[fu] += siz[fv];
	st[++ tp] = fv;
}
void query (int x, int l, int r)
{
	int pre = tp;
	for (int id : e[x])
		merge (u[id], v[id]);
	if (l == r)
	{
		for (int i : va[l])
			vis[Find (i)] = 1;
		for (int j : vb[l])
			if (! vis[Find (j)])
				ok = 0;
		for (int i : va[l])
			vis[Find (i)] = 0;
	}
	else
	{
		query (ls, l, mid);
		query (rs, mid + 1, r);
	}
	while (tp > pre)
	{
		int t = st[tp];
		siz[f[t]] -= siz[t];
		f[t] = t;
		-- tp;
	}
}

void clear (int x, int l, int r)
{
	e[x].clear ();
	if (l ^ r)
		clear (ls, l, mid),
		clear (rs, mid + 1, r);
}
void solve ()
{
	std::cin >> n >> m;
	for (int i = 1; i <= n; ++ i)
		std::cin >> a[i],
		va[a[i]].push_back (i);
	for (int i = 1; i <= n; ++ i)
		std::cin >> b[i],
		vb[b[i]].push_back (i);
	for (int i = 1; i <= m; ++ i)
		std::cin >> u[i] >> v[i],
		update (1, 1, n, std::max (b[u[i]], b[v[i]]), std::min (a[u[i]], a[v[i]]), i);
	for (int i = 1; i <= n; ++ i)
		f[i] = i,
		siz[i] = 1;
	ok = 1;
	query (1, 1, n);
	std::cout << ok << '\n';
	clear (1, 1, n);
	for (int i = 1; i <= n; ++ i)
		va[i].clear (),
		vb[i].clear ();
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
	#ifdef tests
		std::cin >> T;
	#endif
	#ifdef filetestin
		freopen (".in", "r", stdin);
	#endif
	#ifdef filetestout
		freopen (".out", "w", stdout);
	#endif
	while (T --)
		solve ();
	return 0;
}
```
