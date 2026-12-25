对一条 $A$ 中的边 $(x, fa_x)$，考虑 $B$ 中的路径 $x \to fa_x$。我们需要在这条路径上选出一条边，使得它的一端在 $A$ 树上 $x$ 子树内，一端在 $A$ 树上 $x$ 子树外。

不难发现，我们只需要找到路径上第一个结点，满足它在 $A$ 树上在 $x$ 子树外，然后取它和前一个点的连边就行了。这个可以树上倍增维护链上最小/大 $dfn$ 来解决。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e5 + 5;

int n, u, v, ap[N], dep[N], dfn[N], idr, siz[N], aq[N], ans1[N], ans2[N], ans[N], ids[N], id1[N];
int _u[N], _v[N];
int f[N][21], fmn[N][21], fmx[N][21], lg[N];

vector<int> g[N], g2[N];
map<pair<int, int>, int> mp, mp2;

void dfs0(int u, int fa)
{
	dfn[u] = ++idr, siz[u] = 1;
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs0(v, u);
		siz[u] += siz[v];
	}
	return;
}

void dfsB(int u, int fa)
{
	dep[u] = dep[fa] + 1;
	f[u][0] = fa, fmn[u][0] = fmx[u][0] = dfn[fa];
	for(int i = 1; i <= 20; i++)
	{
		fmn[u][i] = min(fmn[u][i - 1], fmn[f[u][i - 1]][i - 1]);
		fmx[u][i] = max(fmx[u][i - 1], fmx[f[u][i - 1]][i - 1]);
		f[u][i] = f[f[u][i - 1]][i - 1];
	}
	
	for(auto v : g2[u])
	{
		if(v == fa) continue;
		dfsB(v, u);
	}
	return;
}

inline int LCA(int x, int y)
{
	if(dep[x] < dep[y]) swap(x, y);
	for(int i = lg[dep[x]]; i >= 0; i--)	
		if(dep[f[x][i]] >= dep[y]) x = f[x][i];
	if(x == y) return x;
	for(int i = lg[dep[x]]; i >= 0; i--)
		if(f[x][i] != f[y][i]) x = f[x][i], y = f[y][i];
	return f[x][0];
}

int getmin(int u, int ds)
{
	int qv_min = dfn[u];
	while(ds)
	{
		int j = ds & -ds;
		qv_min = min(qv_min, fmn[u][lg[j]]);
		u = f[u][lg[j]];
		ds -= j;
	}
	return qv_min;
}

int getmax(int u, int ds)
{
	int qv_max = dfn[u];
	while(ds)
	{
		int j = ds & -ds;
		qv_max = max(qv_max, fmx[u][lg[j]]);
		u = f[u][lg[j]];
		ds -= j;
	}
	return qv_max;
}

int getpoint(int u, int ds)
{
	while(ds)
	{
		int j = ds & -ds;
		u = f[u][lg[j]];
		ds -= j;
	}
	return u;
}

int qry(int L, int R, int x, int y)
{
	// T2 中 x -> y 路径上第一个 dfn < L 或 dfn > R 的点
	
	// return 0;
	
	int lca = LCA(x, y);
	
	int qv_min = getmin(x, dep[x] - dep[lca]);
	int qv_max = getmax(x, dep[x] - dep[lca]);
	
	if(qv_min < L || qv_max > R)
	{
		int l = 0, r = dep[x] - dep[lca];
		
		int st = x, cur = 0;
		
		for(int i = lg[dep[x]]; i >= 0; i--)
			if(f[st][i] && (min(dfn[st], fmn[st][i]) >= L && max(dfn[st], fmx[st][i]) <= R))
				cur += 1 << i, st = f[st][i];
				
		int v = st;
		int u = f[v][0];
		return ids[v];
	}
	
	int l = 0, r = dep[y] - dep[lca] - 1, p = 0;
	while(l <= r)
	{
		int mid = (l + r) >> 1;
			
		int pr = getpoint(y, mid);
		
		int v_min = getmin(pr, dep[y] - dep[lca] - mid);
		int v_max = getmax(pr, dep[y] - dep[lca] - mid);
		if(v_min < L || v_max > R) p = pr, l = mid + 1;
		else r = mid - 1;
	}	
	int u = p;
	int v = f[u][0];
	// cout<< u <<
	
	return ids[u];
}

void dfs(int u, int fa)
{
	int idf = id1[u];
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs(v, u);
	}
	
	if(u != 1)
	{
		int L = dfn[u], R = dfn[u] + siz[u] - 1;		
		ans[idf] = qry(L, R, u, fa);
	}
	return;
}

int uu[N], vv[N];

int main()
{
	// freopen("P17553_19.in", "r", stdin);
	// freopen("out.out", "w", stdout);
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 2; i <= n; i++) lg[i] = lg[i >> 1] + 1;
	for(int i = 1; i < n; i++)
	{
		cin >> u >> v;
		uu[i] = u, vv[i] = v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	for(int i = 1; i < n; i++)
	{
		cin >> _u[i] >> _v[i];
		int u = _u[i], v = _v[i];
		g2[u].push_back(v);
		g2[v].push_back(u);
	}
	dfs0(1, 0);
	dfsB(1, 0);
	for(int i = 1; i < n; i++)
	{
		int u = uu[i], v = vv[i];
		if(dfn[u] < dfn[v]) id1[v] = i;
		else id1[u] = i;
	}
	
	for(int i = 1; i < n; i++)
	{
		int u = _u[i], v = _v[i];
		if(dep[u] < dep[v]) ids[v] = i;
		else ids[u] = i;
	}
	
	// cout << fmx[2][0] << ',' << fmn[2][0] << '\n';
	
	dfs(1, 0);
	for(int i = 1; i < n; i++) cout << ans[i] << '\n';
	return 0;
}
```
