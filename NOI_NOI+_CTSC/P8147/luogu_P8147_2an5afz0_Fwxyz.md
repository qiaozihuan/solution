神仙大杂烩。

#### 解题思路
首先，朴素的思路就是对于模式串建 AC 自动机，然后把询问的串在上面跑，把经过的点次数加一。再在 fail 树上从下向上累加标记，就可以得到每个模式串的出现次数。然后排序算就行了。

我们发现除了经过的点，其他的都是从下面传上来的次数，也就是说 fail 树上一个经过的点到另一个祖先且被经过的点的路径上的次数是相同的，这启发我们对于被经过的点去建虚树，这样可以保证传标记这一步复杂度正确。

那么接下来考虑转化第 $k$ 大。发现第 $k$ 大就是有 $k$ 个 $cnt_i\times v_i\ge$ 它，考虑二分答案，去计算有多少个 $cnt_i\times v_i \ge mid$。那么我们考虑对于虚树上的一条边，原 fail 树上的一条路径，并且 $cnt$ 都是相同的，不难想到将 $cnt_i\times v_i\ge mid$ 转化为 $v_i\ge\lceil\frac{mid}{cnt}\rceil$ 的个数，这个东西显然可以主席树维护，然后就做完了。

#### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using namespace std;
const int N = 1e5 + 5, Len = 2e6 + 5;
int T = 1, n, m, V, k, son[Len][26], fail[Len], num;
vector <int> ed[Len], e[Len], ve[Len];
#define pb push_back
string s;
void Insert (string s)
{
	int p = 0;
	for (char ch : s)
	{
		int &v = son[p][ch - 'a'];
		if (! v)
			v = ++ num;
		p = v;
	}
	ed[p].push_back (V);
}
void build ()
{
	queue <int> q;
	for (int i = 0; i < 26; ++ i)
		if (son[0][i])
			q.push (son[0][i]),
			e[0].pb (son[0][i]);
	while (q.size ())
	{
		int u = q.front ();
		q.pop ();
		for (int i = 0; i < 26; ++ i)
		{
			int &v = son[u][i];
			if (v)
				fail[v] = son[fail[u]][i],
				q.push (v),
				e[fail[v]].pb (v);
			else
				v = son[fail[u]][i];
		}
	}
}

int rt[Len], siz[Len], ls[Len], rs[Len], cnt;
void update (int &rt, int las, int l, int r, int p)
{
	rt = ++ cnt;
	ls[rt] = ls[las];
	rs[rt] = rs[las];
	siz[rt] = siz[las] + 1;
	if (l == r)
		return;
	int mid = (l + r) >> 1;
	if (p <= mid)
		update (ls[rt], ls[las], l, mid, p);
	else
		update (rs[rt], rs[las], mid + 1, r, p);
}
int query (int rt, int l, int r, int L, int R)
{
	if (! rt || L > R)
		return 0;
	if (L <= l && r <= R)
		return siz[rt];
	int mid = (l + r) >> 1, ans = 0;
	if (L <= mid)
		ans += query (ls[rt], l, mid, L, R);
	if (mid < R)
		ans += query (rs[rt], mid + 1, r, L, R);
	return ans;
}

int fa[Len], dep[Len], Siz[Len], top[Len], hson[Len], dfn[Len], idx, mp[Len];
void dfs (int u, int f)
{
	dfn[u] = ++ idx;
	mp[idx] = u;
	fa[u] = f;
	if (u)
		dep[u] = dep[f] + 1;
	Siz[u] = 1;
	if (u)
		rt[u] = rt[f];
	hson[u] = -1;
	for (int d : ed[u])
		update (rt[u], rt[u], 0, 1000, d);
	for (int v : e[u])
	{
		dfs (v, u);
		Siz[u] += Siz[v];
		if (hson[u] == -1 || Siz[v] > Siz[hson[u]])
			hson[u] = v;
	}
}
void dfs1 (int u, int tp)
{
	top[u] = tp;
	if (hson[u] != -1)
		dfs1 (hson[u], tp);
	for (int v : e[u])
		if (v != hson[u])
			dfs1 (v, v);
}
int Lca (int u, int v)
{
	while (top[u] ^ top[v])
	{
		if (dep[top[u]] < dep[top[v]])
			swap (u, v);
		u = fa[top[u]];
	}
	return dep[u] < dep[v] ? u : v;
}

int ss[Len], vfa[Len];
void dfs2 (int u, int f)
{
	vfa[u] = f;
	for (int v : ve[u])
		dfs2 (v, u),
		ss[u] += ss[v];
}
void init (int u)
{
	ss[u] = 0;
	for (int v : ve[u])
		init (v);
}
int chk (int u, int x)
{
	int res = 0;
	for (int v : ve[u])
		res += query (rt[v], 0, 1000, ceil (1. * x / ss[v]), 1000) - query (rt[u], 0, 1000, ceil (1. * x / ss[v]), 1000) + chk (v, x);
	return res;
}
int d[Len << 1];
void solve ()
{
	cin >> n >> m;
	for (int i = 1; i <= n; ++ i)
		cin >> s >> V,
		Insert (s);
	build ();
	dfs (0, -1);
	dfs1 (0, 0);
	while (m --)
	{
		cin >> s >> k;
		int p = 0, cntt = 0;
		d[++ cntt] = 1;
		for (char ch : s)
		{
			p = son[p][ch - 'a'];
			d[++ cntt] = dfn[p];
			++ ss[p];
		}
		sort (d + 1, d + cntt + 1);
		cntt = unique (d + 1, d + cntt + 1) - d - 1;
		int cnttt = cntt;
		for (int j = 1; j < cntt; ++ j)
			d[++ cnttt] = dfn[Lca (mp[d[j]], mp[d[j + 1]])];
		cntt = cnttt;
		sort (d + 1, d + cntt + 1);
		cntt = unique (d + 1, d + cntt + 1) - d - 1;
		for (int i = 2; i <= cntt; ++ i)
			ve[Lca (mp[d[i]], mp[d[i - 1]])].pb (mp[d[i]]);
		dfs2 (0, -1);
		int l = 0, r = 1e9;
		while (l < r)
		{
			int mid = (l + r + 1) >> 1;
			if (ceil (1. * mid / ss[0]) <= 1000 && chk (0, mid) >= k)
				l = mid;
			else
				r = mid - 1;
		}
		cout << l << '\n';
		init (0);
		for (int i = 0; i <= cntt; ++ i)
			ve[mp[d[i]]].clear ();
	}
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	while (T --)
		solve ();
	return 0;
}
```
