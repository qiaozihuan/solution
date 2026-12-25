# P14532 [RMI 2018] 颜色

考虑点 $u$ 是否可以完成变换。显然存在点 $v$ 满足 $a_v=b_u$，且从 $u$ 到 $v$ 上的所有点的 $a$ 值都大于或等于 $b_u$；另一个限制是路径上点的 $a$ 值不能比 $b$ 值小，也就是 $b$ 值小于或等于 $b_u$。此时就可以一直传递至点 $u$。

考虑线段树分治点权。由上可知，若目前枚举的是权值 $t$，那么一个点存在就要满足 $t\in \left[b_u,a_u\right]$。那么转化为边就是当 $t\in \left[\max\left(b_u,b_v\right),\min\left(a_u,a_v\right)\right]$ 时这条边存在。一个点能否转化就变成在权值 $b_u$ 时是否有点 $v$ 满足 $a_v=b_u$ 且两点联通。这用可撤销并查集可以维护，到最底层时计算贡献即可。当所有点都可以完成变换时，整体就可以完成变换。

时间复杂度 $O(n\log^2 n)$，代码好写一遍就过了。

## AC Code

```cpp
#include <bits/stdc++.h>
#define lc (p << 1)
#define rc (p << 1 | 1)
#define pii pair <int , int>
#define fir first
#define sec second
using namespace std;
const int N = 2e5 + 5;
int n , m;
int a[N] , b[N] , U[N] , V[N];
vector <int> Sa[N] , Sb[N];
struct UF_Set
{
	stack <pii , vector <pii> > S;
	int fa[N] , sz[N];
	void init ()
	{
		for (int i = 1;i <= n;i ++)
			fa[i] = i , sz[i] = 1;
	}
	int find (int u)
	{
		while (fa[u] ^ u) u = fa[u];
		return u;
	}
	void merge (int u , int v)
	{
		u = find (u) , v = find (v);
		if (u == v) return ;
		if (sz[u] < sz[v]) swap (u , v);
		S.push ({u , v});
		fa[v] = u;
		sz[u] += sz[v];
	}
	void del ()
	{
		int u = S.top ().fir , v = S.top ().sec;
		S.pop ();
		fa[v] = v;
		sz[u] -= sz[v];
	}
	int Size () {return S.size ();}
	int Size (int u) {return sz[u];}
} T;
vector <int> tr[N << 2];
void Add (int l , int r , int id , int p = 1 , int s = 1 , int t = n)
{
	if (l <= s && t <= r)
	{
		tr[p].push_back (id);
		return ;
	}
	int mid = s + t >> 1;
	if (mid >= l) Add (l , r , id , lc , s , mid);
	if (mid < r) Add (l , r , id , rc , mid + 1 , t);
}
int vis[N];
bool ans[N];
void Solve (int p = 1 , int s = 1 , int t = n)
{
	int sz = T.Size ();
	for (int id : tr[p])
		T.merge (U[id] , V[id]);
	if (s == t)
	{
		for (int i : Sa[s]) vis[T.find (i)] = s;
		for (int i : Sb[s]) if (vis[T.find (i)] == s)
			ans[i] = 1;
	}
	else
	{
		int mid = s + t >> 1;
		Solve (lc , s , mid);
		Solve (rc , mid + 1 , t);
	}
	while (T.Size () > sz) T.del ();
	tr[p].clear ();
}

signed main ()
{
	ios::sync_with_stdio (0) , cin.tie (0) , cout.tie (0);
	int Test;
	cin >> Test;
	while (Test --)
	{
		cin >> n >> m;
		T.init ();
		for (int i = 1;i <= n;i ++) cin >> a[i];
		for (int i = 1;i <= n;i ++) cin >> b[i];
		for (int i = 1;i <= n;i ++)
		{
			Sa[a[i]].push_back (i);
			Sb[b[i]].push_back (i);
		}
		for (int i = 1;i <= m;i ++)
		{
			cin >> U[i] >> V[i];
			int L = max (b[U[i]] , b[V[i]]);
			int R = min (a[U[i]] , a[V[i]]);
			if (L <= R) Add (L , R , i);
		}
		Solve ();
		bool fl = 1;
		for (int i = 1;i <= n;i ++) fl &= ans[i];
		cout << fl << '\n';
		for (int i = 1;i <= n;i ++) Sa[i].clear () , Sb[i].clear () , ans[i] = vis[i] = 0;
	}
	return 0;
}
```
