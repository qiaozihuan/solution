能想到淀粉质真是太天才了，可能这类对权值有特殊要求（比如长度固定或者边权和为 0）的题都比较适合用点分治解决。

对于一个合法括号串，把 `(` 和 `)` 分别赋权 $1, -1$。它的深度显然就是最大的前缀和。

考虑合并信息。为了处理跨过分治中心的链，我们实际上是将其拆成了两条链，一条链 $x \to u$ 方向从叶子向分治中心，另一条 $v \to y$ 相反（$v$ 是 $u$ 的某个儿子）。我们将它们称为“左链”和“右链”。

我们对每条链维护其前缀和，前缀和的 $\max$ 和 $\min$。对右链可以直接维护，对于左链，考虑最大前缀和就是总和减去最小后缀 和；最小前缀和同理。

记左链的信息为 $(s_1, mn_1, mx_1)$，右链为 $(s_2, mn_2, mx_2)$，由于一个合法括号串要满足前缀和始终 $\ge 0$，这个要求其实就是 $mn_1 \ge 0$，且 $s_1 + mn_2 \ge 0$；还需要满足总和为 $0$，也就是 $s_2 = -s_1$。

合并后，答案显然是 $\max(mx_1, s_1 + mx_2)$，即 $\max(mx_1, -s_2 + mx_2)$。可以维护 $g(s_1)$ 表示每个 $s_1$ 维护权值和为 $s_1$ 的括号串中最大的 $mx_1$，则上式可以写作 $\max(g(-s_2), -s_2 + mx_2)$。

由于每对链都需要合并一次，且不能和自己合并，我们可以先按照某种顺序，把编号小的作为左链，编号大的作为右链合并，然后反过来再做一次。

当然，还需要特殊处理分治中心 $u$ 就是答案括号串端点的情况。

具体实现见代码吧。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e5 + 5;

bool vis[N];
int n, p[N], ans, root, siz[N], mx[N], cnt, sc;
char s[N];
vector<int> g[N];

void getsiz(int u, int fa)
{
	siz[u] = 1;
	for(auto v : g[u])
	{
		if(v == fa || vis[v]) continue;
		getsiz(v, u);
		siz[u] += siz[v];
	}
	return;
}

void findroot(int u, int fa)
{
	mx[u] = 0;
	for(auto v : g[u])
	{
		if(v == fa || vis[v]) continue;
		findroot(v, u);
		mx[u] = max(mx[u], siz[v]);
	}
	mx[u] = max(mx[u], cnt - siz[u]);
	if(!root || mx[u] < mx[root]) root = u;
	return;
}

struct node
{
	int sum, premn, premx;
};

vector<node> dr, dt;
vector<int> clr;

int gs[N];

void dfs(int u, int fa, int x, int mn, int mx) // dfs 左链
{
	if(x == 0 && x - mx >= 0) ans = max(ans, x - mn);
	if(x - mx >= 0)
		dr.push_back({x, x - mx, x - mn}), clr.push_back(x);
	for(auto v : g[u])
	{
		if(v == fa || vis[v]) continue;
		int nx = x + (s[v] == '(' ? 1 : -1);
		dfs(v, u, nx, min(mn, nx), max(mx, nx));
	}
	return;
}

void dfs2(int u, int fa, int x, int mn, int mx) // dfs 右链
{
	if(x == 0 && mn >= 0) ans = max(ans, mx);
	if(-x + mn >= 0) dt.push_back({x, mn, mx}), clr.push_back(x);
	for(auto v : g[u])
	{
		if(v == fa || vis[v]) continue;
		int nx = x + (s[v] == '(' ? 1 : -1);
		dfs2(v, u, nx, min(mn, nx), max(mx, nx));
	}
	return;
}

void solve(int u)
{
	vis[u] = 1;
	dr.clear(), sc = 1;
	for(auto v : g[u])
	{
		if(vis[v]) continue;
		
		int pu = (s[u] == '(' ? 1 : -1), pv = (s[v] == '(' ? 1 : -1);
		dfs2(v, u, pv, min(0, pv), max(0, pv));
		
		for(auto p : dt)
		{
			if(-p.sum + p.premn >= 0 && -p.sum + p.premx >= 0 && gs[-p.sum + n] >= 0)
				ans = max(ans, max(gs[-p.sum + n], -p.sum + p.premx));
		}
		dt.clear();
		if(s[u] == '(') dr.push_back({1, 1, 1});
		int st_1 = (s[v] == '(' ? 1 : -1);
		dfs(v, u, pu + pv, min(0, min(pu, pu + pv)), max(0, max(pu, pu + pv)));
		for(auto p : dr) gs[p.sum + n] = max(gs[p.sum + n], p.premx);
		dr.clear();
	}
	for(auto p : clr) gs[p + n] = -1e9;
	clr.clear();
	reverse(g[u].begin(), g[u].end());

	for(auto v : g[u])
	{
		if(vis[v]) continue;
		int pu = (s[u] == '(' ? 1 : -1), pv = (s[v] == '(' ? 1 : -1);
		dfs2(v, u, pv, min(0, pv), max(0, pv));
		for(auto p : dt)
		{
			if(-p.sum + p.premn >= 0 && -p.sum + p.premx >= 0 && gs[-p.sum + n] >= 0)
				ans = max(ans, max(gs[-p.sum + n], -p.sum + p.premx));
		}
		dt.clear();
		if(s[u] == '(') dr.push_back({1, 1, 1});
		int st_1 = (s[v] == '(' ? 1 : -1);
		dfs(v, u, pu + pv, min(0, min(pu, pu + pv)), max(0, max(pu, pu + pv)));
		for(auto p : dr) gs[p.sum + n] = max(gs[p.sum + n], p.premx);
		dr.clear();
	}
	for(auto p : clr) gs[p + n] = -1e9;
	clr.clear();

	for(auto v : g[u])
	{
		if(vis[v]) continue;
		getsiz(v, u);
		root = 0, cnt = siz[v];
		findroot(v, u);
		solve(root);
	}
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	memset(gs, -0x3f, sizeof gs);
	for(int i = 2; i <= n; i++)
		cin >> p[i], g[p[i]].push_back(i), g[i].push_back(p[i]);
	for(int i = 1; i <= n; i++) cin >> s[i];
	getsiz(1, 0);
	root = 0, cnt = n;
	findroot(1, 0);
	solve(root);
	cout << ans;
	return 0;
}
```
