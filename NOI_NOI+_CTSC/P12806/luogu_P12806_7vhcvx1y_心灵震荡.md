## 初步观察

对每条边 $(u, v, l)$ 而言，我们肯定可以二分找到一个 $lim$，使得这条边会在第一次 $|h_u - h_v| > lim$ 时恰好断裂。

那我们只需要找到这些 $lim$，把它们作为边权建 kruscal 重构树，就可以找到两个点连接丢失的时刻了。

## 弱化问题

先考虑一个弱化版的问题：如果原图是一棵树怎么做？

把每条边 $(u, fa)$ 的条件改写成 $h_{u} - lim \le h_{fa} \le h_u + lim$。每次修改一个点时需要考虑它的邻域，共有两类边需要处理：

- 和儿子的连边，条件是 $h_y - lim \le h_x \le h_y + lim$，改变的是 $h_x$。只需要对 $x$ 开两个 set 分别维护它所有儿子的二元组 $(h_y - lim, y)$ 和 $(h_y + lim, y)$ 就行了，每次相当于在 set 中不断取最大或最小值。
- 和父亲的连边，条件是 $h_x - lim \le h_y \le h_x + lim$。**注意这类边只有一条**。只需判一下父亲是否不合法了即可，是 $O(1)$ 的。

注意每次修改后要更新父亲的那两个 set，这是单次 $\log$ 复杂度的。

这样弱化版就做完了。

## 原问题

类似地，如果我们能给这个图定向，使得每个点的出边数量尽量少，就可以仿照树的做法来做了。

而平面图有一个经典性质：必然存在一个度数不超过 $5$ 的点。

因此我们每次取出一个这样的点，让它向原图中与它相连的点连边，然后在原图中删去这个点（和它的所有边）。这样定向后，每个点的出度都至多是 $5$。

定向后，对于一条边 $u \to v$，类似地把条件写成 $h_u-lim \le h_v \le h_u + lim$。

依然考虑对每个点 $v$ 维护两个 set，分别存储所有入边的 $(h_u - lim, u)$ 和 $(h_u + lim, u)$。对于每次修改：

- 先找到所有 $x$ 的入边 $p \to x$，只要满足 $h_p-lim > h_x$ 或者 $h_p + lim < h_x$，且 $(p, x)$ 还没被断开，就应该被删去，这只需在 $x$ 对应的 set 中不断取最大或最小值就好了（这部分对应弱化版中和儿子的连边）。
- 先处理所有 $x$ 连出的边，然后断掉已经不满足条件的边（对应弱化版中和父亲的连边）；

这样一来就做完了。代码量巨大，细节很多。

本题的核心思想其实是，**看到这种边相关的限制能有方向性地挂在一个点上时，不妨尝试给图定向**。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e6 + 5;

long double getdis(int x, int y, int z, int xx, int yy, int zz)
{
	return sqrtl(1ll * (x - xx) * (x - xx) + 1ll * (y - yy) * (y - yy) + 1ll * (z - zz) * (z - zz));
}

int n, m, k, Q, x[N], y[N], u[N], v[N], l[N], lim[N], h[N], breaktime[N], deg[N], idx;
bool vis[N], inq[N];
map<pair<int, int>, int> mp;
vector<int> g[N];
int fa[N], fs[N][21], val[N];

inline int find(int x)
{
	return (x == fa[x] ? x : fa[x] = find(fa[x])); 
}

struct edge
{
	int to, nxt, val;
} e[N << 1], E[N << 1];

int head[N], HEAD[N], tot, TOT;

void addedge(int u, int v, int w)
{
	e[++tot] = {v, head[u], w};
	head[u] = tot;
}

void ADDEDGE(int u, int v, int w)
{
	E[++TOT] = {v, HEAD[u], w};
	HEAD[u] = TOT;
}

set<pair<int, int> > st1[N], st2[N];

struct aoao
{
	int x, y, w;
	
	bool operator < (const aoao &nd) const
	{
		return w > nd.w;
	}
} eds[N];

int dep[N];

void dfs(int u)
{
	dep[u] = dep[fs[u][0]] + 1;
	for(int i = 1; i <= 20; i++)
		fs[u][i] = fs[fs[u][i - 1]][i - 1];
	for(auto v : g[u]) dfs(v);
	return;
}

inline int LCA(int x, int y)
{
	if(dep[x] < dep[y]) swap(x, y);
	for(int i = 20; i >= 0; i--)
		if(dep[fs[x][i]] >= dep[y]) x = fs[x][i];
	if(x == y) return x;
	for(int i = 20; i >= 0; i--)	
		if(fs[x][i] != fs[y][i]) x = fs[x][i], y = fs[y][i];
	return fs[x][0];
}

void solve()
{
	cin >> n;
	tot = TOT = 0;
	for(int i = 1; i <= n; i++)
		head[i] = HEAD[i] = deg[i] = h[i] = 0;
	for(int i = 1; i <= n; i++)
		cin >> x[i] >> y[i];
	cin >> m;
	mp.clear();
	for(int i = 1; i <= m; i++)
	{
		cin >> u[i] >> v[i] >> l[i];
		mp[{u[i], v[i]}] = mp[{v[i], u[i]}] = i;
		deg[u[i]]++, deg[v[i]]++;
	}
	cin >> k;
	for(int i = 1; i <= m; i++) breaktime[i] = k + 1;
	
	for(int i = 1; i <= n; i++) vis[i] = inq[i] = 0, st1[i].clear(), st2[i].clear();
	for(int i = 1; i <= m; i++)
	{
		int L = 0, R = 1e9, res = -1;
		while(L <= R)
		{
			int mid = (L + R) >> 1;
			if(getdis(x[u[i]], y[u[i]], 0, x[v[i]], y[v[i]], mid) <= l[i])
				res = mid, L = mid + 1;
			else R = mid - 1;
		}
		lim[i] = res;
		if(res == -1) {breaktime[i] = 0; continue;}
		
		ADDEDGE(u[i], v[i], i);
		ADDEDGE(v[i], u[i], i);
		// 要求：h[u] - lim <= h[v] <= h[u] + lim
	}
	queue<int> q;
	for(int i = 1; i <= n; i++)
		if(deg[i] <= 5) q.push(i), inq[i] = 1;
	while(!q.empty())
	{
		int u = q.front(); q.pop();
		vis[u] = 1;
		for(int i = HEAD[u]; i; i = E[i].nxt)
		{
			int v = E[i].to, id = E[i].val, w = lim[id];
			if(!vis[v])
			{
				addedge(u, v, id);
				// cout << u << ' ' << v << '\n';
				st1[v].insert({h[u] - w, u});
				st2[v].insert({h[u] + w, u});
				if(--deg[v] <= 5 && !inq[v])
					 q.push(v), inq[v] = 1;
			}
		}
	}
	
	for(int curtime = 1; curtime <= k; curtime++)
	{
		int x, delta;
		cin >> x >> delta; // h[x] += delta
		
		for(int i = head[x]; i; i = e[i].nxt)
		{
			int y = e[i].to, id = e[i].val, w = lim[id];
			if(breaktime[id] != k + 1) continue;
			st1[y].erase({h[x] - w, x});
			st2[y].erase({h[x] + w, x});
		}
		h[x] += delta;
		for(int i = head[x]; i; i = e[i].nxt)
		{
			int y = e[i].to, id = e[i].val, w = lim[id];
			if(breaktime[id] != k + 1) continue;
			
			if(h[x] - w > h[y] || h[x] + w < h[y])
			{
				breaktime[id] = curtime;
				continue;
			}
			st1[y].insert({h[x] - w, x});
			st2[y].insert({h[x] + w, x});
		}
		
		while(!st1[x].empty() && (*--st1[x].end()).first > h[x])
		{
			int p = (*--st1[x].end()).second;
			int id = mp[{p, x}];
			
			if(h[p] - lim[id] != (*--st1[x].end()).first) exit(0);
			
			st1[x].erase(--st1[x].end());
			if(st2[x].count({h[p] + lim[id], p}))
				st2[x].erase({h[p] + lim[id], p});
			breaktime[id] = curtime;
		}
		while(!st2[x].empty() && (*st2[x].begin()).first < h[x])
		{
			int p = (*st2[x].begin()).second;
			int id = mp[{p, x}];
			
			if(h[p] + lim[id] != (*st2[x].begin()).first) exit(0);
			
			st2[x].erase(st2[x].begin());
			if(st1[x].count({h[p] - lim[id], p}))
				st1[x].erase({h[p] - lim[id], p});
			breaktime[id] = curtime;
		}
	}
	
	for(int i = 1; i <= n * 2; i++) g[i].clear();
	idx = n;
	
	for(int i = 1; i <= m; i++) eds[i] = {u[i], v[i], breaktime[i]};
	sort(eds + 1, eds + m + 1);
	for(int i = 1; i <= n; i++) fa[i] = i;
	for(int i = 1; i <= m; i++)
	{
		int x = find(eds[i].x), y = find(eds[i].y);
		if(x == y) continue;
		idx++;
		val[idx] = eds[i].w;
		g[idx].push_back(x);
		g[idx].push_back(y);
		fa[idx] = idx;
		fs[x][0] = fs[y][0] = idx;
		fa[x] = fa[y] = idx;
	}
	for(int i = 1; i <= idx; i++)
	for(int j = 1; j <= 20; j++) fs[i][j] = 0;
	dfs(idx);	
	cin >> Q;
	while(Q--)
	{
		int s, t;
		cin >> s >> t;
		int res = val[LCA(s, t)];
		cout << (res == k + 1 ? -1 : res) << '\n';
	}
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
