## 前言

说实话写这题有点红温，因为看不了数据，数据还很难造，导致虚空调试了半天才调出来。

## 你的程序一些可能出错的地方

1. 对边之间连边以表示先后关系时，出现连了重边的情况。

2. 漏判类似于一个点连向一个环的情况，上述指的是边之间构成的图。

## Problem

[P3443 [POI 2006] LIS-The Postman](https://www.luogu.com.cn/problem/P3443)

题目要求最终的欧拉回路包含若干个给出的子段，不是子序列。

## Solution

由于每条边是唯一的，所以题目中给出的 $t$ 个子段相当于钦定了若干条边的先后关系，即某些边必须是连续走的。

这启发我们直接将一些边构成的链，以第一条边的起点为新的起点，最后一条边的终点为新的终点，建一条新的边，然后把原边删除。

但这不能对于每个子段直接做，因为子段之间可能有重叠关系，所以要先对所有边的先后关系连边建图。

建出来的图一定是有若干条链组成的，即要判掉环和分叉的情况。

最后跑一遍有向图欧拉回路就行了。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define dd double
using namespace std;
template <typename T> inline void D(T &x)
{
	x = 0; bool f = 0; char ch = getchar();
	while('0' > ch || ch > '9') { if(ch == '-') f = !f; ch = getchar(); }
	while('0' <= ch && ch <= '9') { x = (x << 1) + (x << 3) + (ch ^ 48); ch = getchar(); }
	x = f ? -x : x; return;
}
template <typename T> inline void P(T x)
{
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) P(x / 10);
	putchar(x % 10 + '0'); return;
}
const int N = 4e5 + 10;
int n, m, t;
int x[N], y[N];
vector <int> que[N], e[N];
vector <pair<int, int> > g[N];
unordered_map<int, int> eid[N], mp[N];
int vis[N], h[N], stac[N], lc, ans[N], ls;
int inp[N], otp[N], deg[N], now[N];
void GG() { cout << "NIE" << '\n'; exit(0); }
void dfs(int u)
{
	for (int &i = h[u]; i < g[u].size(); )
	{
		auto it = g[u][i ++];
		dfs(it.first); stac[++ lc] = it.second;
	}
}
void work()
{
	for (int i = 1; i <= t; i ++) que[i].clear();
	for (int i = 1; i <= m; i ++)
		if (e[i].size() >= 2 || deg[i] >= 2) GG();
	int cnt = 0;
	for (int i = 1; i <= m; i ++)
	{
		if (deg[i] || !e[i].size()) continue;
		if (vis[i]) continue;
		int j = i;
		vis[i] = 1;
		cnt ++;
		que[cnt].push_back(i);
		while (1)
		{
			if (!e[j].size()) break;
			j = e[j][0];
			deg[j] --;
			vis[j] = 1;
			que[cnt].push_back(j);
		}
		g[x[i]].push_back({y[j], cnt + m});
	}
	for (int i = 1; i <= m; i ++) 
		if (deg[i]) GG();
}
void solve()
{
	cin >> n >> m;
	for (int i = 1; i <= m; i ++)
	{
		cin >> x[i] >> y[i];
		eid[x[i]][y[i]] = i;
	}
	cin >> t;
	for (int i = 1; i <= t; i ++)
	{
		int k = 0, u = 0, v = 0; cin >> k;
		for (int j = 1; j <= k; j ++)
		{
			u = v; cin >> v;
			if (j > 1) { if (!eid[u][v]) GG(); que[i].push_back(eid[u][v]); }
		}
	}
	for (int i = 1; i <= t; i ++)
	{
		for (int j = 0; j < que[i].size(); j ++)
		{
			if (j) 
			{
				int u = que[i][j - 1], v = que[i][j]; 
				if (mp[u][v]) continue;
				mp[u][v] = 1; 
				e[u].push_back(v), deg[v] ++;
			}
		}
	}
	work();
	for (int i = 1; i <= m; i ++)
		if (!vis[i]) g[x[i]].push_back({y[i], i});
	int tot = 0;
	for (int i = 1; i <= n; i ++)
		for (int j = 0; j < g[i].size(); j ++)
			tot ++, otp[i] ++, inp[g[i][j].first] ++;
	for (int i = 1; i <= n; i ++)
		if (inp[i] != otp[i]) GG();
	dfs(1);
	for (int i = lc; i >= 1; i --)
	{
		if (stac[i] <= m) ans[++ ls] = stac[i];
		else
		{
			int id = stac[i] - m;
			for (int j : que[id]) ans[++ ls] = j;
		}
	}
	if (lc != tot) GG();
	cout << "TAK" << '\n';
	for (int i = 1; i <= ls; i ++) cout << x[ans[i]] << '\n';
	cout << y[ans[ls]] << '\n';	
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	//freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	int T; T = 1;
	while (T --) solve();
	return 0;
}
```
