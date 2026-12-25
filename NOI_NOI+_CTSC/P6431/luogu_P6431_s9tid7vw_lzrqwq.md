### P6431 [COCI 2008/2009 #1] KRTICA 题解

[Problem Link](https://www.luogu.com.cn/problem/P6431)

使得最远的两个点距离最短就是让直径最短。

首先显然如果要一定断的话，断掉原树直径上的边一定，如果不断直径上的边，直径不会变短，肯定不优。

然后直接枚举直径上的每条边。考虑断掉 $(u,fa_u)$ 这条边，新树的直径的两个端点肯定在 $u$ 为根的树的直径两端和 $fa_u$ 为根的树的直径两端这 4 个点中选出 2 个，此时我们选择两个直径的中点连起来一定是最优的。

证明：设两条直径的长度分别为 $L1$ 和 $L_2$，连接点到左端点的距离分别为 $x,y$，那么此时的新直径的长度就是 $\max(\max(L1,L2),\max(L1-x,x)+\max(L2-y,y)+1)$，显然取选择两个中点更优。

实现的话，直接按照原图的直径的一个两个端点为根，求出每个节点的子树的直径和直径的两端。然后枚举每条边，把最优的情况的直径记录下来，扫一遍求中点就行了。

code

```cpp
#include <bits/stdc++.h>
#define ll long long 
#define ull unsigned long long
using namespace std;
const int N = 5e5 + 10;
int n, d[N], f[2][N], fa[N], fa2[N], vis[N], dep[N];
vector<int> edge[N];
pair<int, int> dr, p[2][N];
struct node
{
	int x, y;
	node operator+ (const node &p) const
	{
		if(dep[p.x] >= dep[x]) return {p.x, x};
		else if(dep[p.x] >= dep[y]) return {x, p.x};
		return {x, y};
	}
} g[N];
void dfs(int u, int fa) 
{
	d[u] = d[fa] + 1, ::fa[u] = fa;
	for(auto v : edge[u]) 
	{
		if(v ^ fa) dfs(v, u);
	}
}
// 求子树内的直径和直径两个端点
void dfs2(int u, int fa, int o)
{
	g[u] = {u, 0}, dep[u] = dep[fa] + 1, f[o][u] = 0;
	for(auto v : edge[u])
	{
		if(v == fa) continue;
		dfs2(v, u, o);
		if(f[o][u] < f[o][v])
		{
			p[o][u] = p[o][v];
			f[o][u] = f[o][v];
		}
		g[u] = g[u] + g[v];
	}
	if(!g[u].y) g[u].y = u;
	if(f[o][u] <= dep[g[u].x] + dep[g[u].y] - dep[u] * 2)
	{
		f[o][u] = dep[g[u].x] + dep[g[u].y] - dep[u] * 2;
		p[o][u] = {g[u].x, g[u].y};
	}
}
void dfs3(int u, int fa, int x)
{
	fa2[u] = fa;
	for(auto v : edge[u]) 
	{
		if(v != fa && v != x) dfs3(v, u, x);
	}
}
signed main()
{
	scanf("%d", &n);
	for(int i = 1, u, v; i < n; ++i) 
	{
		scanf("%d %d", &u, &v);
		edge[u].push_back(v), edge[v].push_back(u);
	}
	dfs(1, 0);
	for(int i = 1; i <= n; ++i) if(d[i] > d[dr.first]) dr.first = i;
	dfs(dr.first, 0);
	for(int i = 1; i <= n; ++i) if(d[i] > d[dr.second]) dr.second = i;
	dfs2(dr.second, 0, 1);
	fill(dep + 1, dep + n + 1, 0);
	dfs2(dr.first, 0, 0);
	int u = dr.second, ans = d[dr.second] - 1;
	array<int, 4> opt = {0, 0, 0, 0};
	while(u != dr.first)
	{
		vis[u] = 1;
		int x = f[1][fa[u]], y = f[0][u];
		int k = max(max(x, y), ((x + 1) / 2 + (y + 1) / 2) + 1);
		if(k < ans) 
		{
			opt[0] = u, opt[1] = fa[u];
			ans = k;
		}
		u = fa[u];
	}
	vis[dr.first] = 1;
	if(opt[0])
	{
		printf("%d\n%d %d\n", ans, opt[0], opt[1]);
		int a = p[0][opt[0]].first, b = p[0][opt[0]].second;
		dfs3(a, 0, opt[1]);
		vector<int> D;
		while(b != a)
		{
			D.push_back(b), b = fa2[b];
		}
		D.push_back(a);
		printf("%d ", D[(D.size() + 1) / 2 - 1]);
		a = p[1][opt[1]].first, b = p[1][opt[1]].second;
		dfs3(a, 0, opt[0]);
		D.clear();
		while(b != a)
		{
			D.push_back(b), b = fa2[b];
		}
		D.push_back(a);
		printf("%d\n", D[(D.size() + 1) / 2 - 1]);
	}
	else 
	{
		printf("%d %d %d %d %d\n", ans, dr.second, fa[dr.second], dr.second, fa[dr.second]);
	}
	return 0;
}
```

大家感兴趣可以去做一下加强版：[P3596](https://www.luogu.com.cn/problem/P3596)
