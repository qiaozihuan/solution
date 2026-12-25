### 解题思路
我们发现一定会走一段喝一次茶，那么我们设状态 $f_u$ 表示从 $1$ 走到 $u$ 再到 $u$ 子树内最近的位置喝茶的最小幸福值消耗。

先设 $s_u$ 为 $u$ 子树内的最近的分店的距离，$dep_u$ 为 $1$ 走到 $u$ 的距离。

我们考虑从 $f_{fa}$ 转移，需要满足 $k\ge s_{fa}+dep_u-dep_{fa}+s_u$，我们考虑移项，变为 $k-s_{fa}+dep_{fa}\ge dep_u+s_u$，用数据结构维护一下就可以转移了。$f_u=\min{f_{fa}+s_{fa}+dep_u-dep_{fa}+s_u}$

然鹅这个并不是答案，我们发现答案的转移式和条件类似，放在一个数据结构里面维护即可。

### 具体实现
```cpp
#include <bits/stdc++.h>
// #define filetestin
// #define filetestout
using i64 = long long;
using ui64 = unsigned long long;
#define int long long
using namespace std;
const int N = 3e5 + 5;
int T = 1, n, k, u, v, w, c, h[N], fa[N], dep[N];
bool a[N];
i64 s[N], ans[N];
struct Edge{int v, w, nxt;}e[N << 1];
void add (int u, int v, int w)
{
	e[++ c] = {v, w, h[u]};
	h[u] = c;
}
void dfs (int u, int f)
{
	s[u] = 1e18;
	if (a[u])
		s[u] = 0;
	fa[u] = f;
	for (int i = h[u]; i; i = e[i].nxt)
	{
		int v = e[i].v;
		if (v == f)
			continue;
		dep[v] = dep[u] + e[i].w;
		dfs (v, u);
		s[u] = min (s[u], s[v] + e[i].w);
	}
}

int rt[N], ls[N << 7], rs[N << 7], num;
i64 mn[N << 7];
#define mid ((l + r) >> 1)
void update (int &rt, int las, i64 l, i64 r, i64 p, i64 v)
{
	rt = ++ num;
	ls[rt] = ls[las];
	rs[rt] = rs[las];
	mn[rt] = min (mn[las], v);
	if (l == r)
		return;
	if (p <= mid)
		update (ls[rt], ls[las], l, mid, p, v);
	else
		update (rs[rt], rs[las], mid + 1, r, p, v);
}
i64 query (int rt, i64 l, i64 r, i64 L, i64 R)
{
	if (! rt || L > R)
		return 1e18;
	if (L <= l && r <= R)
		return mn[rt];
	i64 res = 1e18;
	if (L <= mid)
		res = min (res, query (ls[rt], l, mid, L, R));
	if (mid < R)
		res = min (res, query (rs[rt], mid + 1, r, L, R));
	return res;
}

void calc (int u, i64 res)
{
	if (k - s[u] + dep[u] > 0 && res <= 1e18)
        update (rt[u], rt[fa[u]], 1, 1e18, k - s[u] + dep[u], res);
    else
        rt[u] = rt[fa[u]];
	for (int i = h[u]; i; i = e[i].nxt)
	{
		int v = e[i].v;
		if (v == fa[u])
			continue;
		ans[v] = query (rt[u], 1, 1e18, dep[v], 1e18) + dep[v];
		calc (v, query (rt[u], 1, 1e18, s[v] + dep[v], 1e18) + 2ll * s[v]);
	}
}
void solve ()
{
	cin >> n >> k;
	for (int i = 1; i < n; ++ i)
		cin >> u >> v >> w,
		add (u, v, w),
		add (v, u, w);
	for (int i = 1; i <= n; ++ i)
		cin >> a[i];
	a[1] = 1;
	dfs (1, 0);
	mn[0] = 1e18;
	calc (1, 0);
	for (int i = 2; i <= n; ++ i)
		cout << (ans[i] >= 1e18 ? -1 : ans[i]) << ' ';
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	#ifdef filetestin
		freopen ("travel.in", "r", stdin);
	#endif
	#ifdef filetestout
		freopen ("travel.out", "w", stdout);
	#endif
	#ifdef tests
		cin >> T;
	#endif
	while (T --)
		solve ();
	return 0;
}
```
