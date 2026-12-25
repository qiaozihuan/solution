板子题。

考虑如果我们固定了匹配的方案，那么对于一组人，其匹配指定的人 $x$ 的概率就是 $\frac{1}{n}$，那么题目要求输出最终期望乘 $n$ 的大小，于是一个值为 $v$ 的组的贡献就是所有 $a_x<v$ 的人的声誉的总和。

于是贡献可以拆分到每一组匹配上。所以直接跑满的二分图完美匹配即可，这里用的原始对偶费用流，换成朴素 $O(n^2)$ 迪杰斯特拉，时间复杂度跟 KM 是相同的 $O(n^3)$，有点卡常。

```cpp
#include <bits/stdc++.h>
#define N 810
#define int long long
using namespace std;
int n;
pair<int, int> p[N];
int v[N];
int a[N], b[N];
bool fg[N][N];
int val[N][N];
inline void adde(int u, int v, int c)
{
	fg[u][v] = 1;
	val[u][v] = c, val[v][u] = -c;
}
int s, t;
int h[N];
queue<int> q;
int pre[N];
int ans;
int dis[N]; bool vis[N];
inline bool dijk()
{
	memset(vis, 0, sizeof vis);
	memset(dis, 0x3f, sizeof dis);
	dis[s] = 0;
	while (1)
	{
		int mn = 0x3f3f3f3f3f3f3f3f, u = -1;
		for (int i = 1; i <= 2 * n + 2; i++) if (!vis[i] && dis[i] < mn) u = i, mn = dis[i];
		if (u == -1) break; vis[u] = 1;
		for (int v = 1; v <= 2 * n + 2; v++)
			if (fg[u][v] && dis[v] > dis[u] + h[u] - h[v] + val[u][v])
				dis[v] = dis[u] + h[u] - h[v] + val[u][v], pre[v] = u;
	}
	return dis[t] != 0x3f3f3f3f3f3f3f3f;
}
signed main()
{
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> p[i].first;
	for (int i = 1; i <= n; i++) cin >> p[i].second;
	sort(p + 1, p + 1 + n);
	for (int i = 1; i <= n; i++) p[i].second += p[i - 1].second, v[i] = p[i].first;
	s = 2 * n + 1, t = 2 * n + 2;
	for (int i = 1; i <= n; i++) cin >> a[i], adde(s, i, 0);
	for (int i = 1; i <= n; i++) cin >> b[i], adde(n + i, t, 0);
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++)
			adde(i, n + j, -p[lower_bound(v + 1, v + 1 + n, a[i] + b[j]) - v - 1].second);
	memset(h, 0x3f, sizeof h);
	h[s] = 0; q.push(s); vis[s] = 1;
	while (!q.empty())
	{
		int u = q.front(); q.pop(); vis[u] = 0;
		for (int v = 1; v <= 2 * n + 2; v++)
			if (fg[u][v] && h[v] > h[u] + val[u][v])
				h[v] = h[u] + val[u][v], vis[v] ? 0 : (q.push(v), vis[v] = 1);
	}
	while (dijk())
	{
		for (int i = 1; i <= 2 * n + 2; i++) h[i] += dis[i];
		for (int x = t; x != s; x = pre[x]) fg[pre[x]][x] = 0, fg[x][pre[x]] = 1;
		ans += h[t];
	}
	cout << -ans;
	return 0;
}
```
