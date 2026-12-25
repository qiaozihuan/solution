这是对 RyexAwl 神犇题解的思路概要和代码实现补充。

首先，我们发现每个点的答案只与从这个点出发最长的路径有关，那么先求直径，再对每个端点分别求一次，取最大值。

求解的过程可以分两步。先对树进行长链剖分，再遍历一遍。遍历时，用一个全局数据结构维护合法的点集。具体的，进入一个子节点前我们先用其父亲的最长链或者次长链删掉不合法节点，进入后，删去自己字树内最长链所对应的不合法节点。此时统计答案。因为可以先遍历最长链，所以每个点进出次数有保证，故复杂度正确。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 200010;
typedef pair < int, int > PII;
int n, m, h[N], cnt, a[N];
struct edge {int to, next;} e[N * 2];
inline void add(int x, int y)
{e[++cnt].to = y, e[cnt].next = h[x], h[x] = cnt;}
int p1, p2, bj;
inline void dfs(int now, int prt, int dist, int &cur)
{
	if(dist > bj) bj = dist, cur = now;
	for(int i = h[now]; i; i = e[i].next)
	{
		int to = e[i].to;
		if(to == prt) continue;
		dfs(to, now, dist + 1, cur);
	}
}
priority_queue < PII > q;
int len[N], son[N], sec[N], ans[N], tong[N], num, dep[N];
inline void dfs1(int now, int prt)
{
	dep[now] = dep[prt] + 1;
	for(int i = h[now]; i; i = e[i].next)
	{
		int to = e[i].to;
		if(to == prt) continue;
		dfs1(to, now);
		if(len[to] + 1 >= len[now])
		{
			sec[now] = len[now];
			len[now] = len[to] + 1;
			son[now] = to;
		}
		else if(len[to] + 1 >= sec[now])
			sec[now] = len[to] + 1;
	}
}
inline void refresh(int now, int opt)
{
	tong[a[now]] += opt;
	if(tong[a[now]] == 1 && opt == 1) ++num;
	if(tong[a[now]] == 0 && opt == -1) --num;
}
inline void dfs2(int now, int prt)
{
	while(!q.empty() && q.top().first >= dep[now] - sec[now]) refresh(q.top().second, -1), q.pop();
	q.push({dep[now], now});
	refresh(now, 1);
	if(son[now])
	{
		dfs2(son[now], now);
	}
	while(!q.empty() && q.top().first >= dep[now] - len[now]) refresh(q.top().second, -1), q.pop();
	ans[now] = max(ans[now], num);
	for(int i = h[now]; i; i = e[i].next)
	{
		int to = e[i].to;
		if(to == prt || to == son[now]) continue;
		if(q.empty() || q.top().second != now)
		{
			q.push({dep[now], now});
			refresh(now, 1);
		}
		dfs2(to, now);
	}
	if(q.size() && q.top().second == now) q.pop(), refresh(now, -1);
}
inline void solve(int rt)
{
	while(q.size()) q.pop();
	memset(tong, 0, sizeof(tong)); num = 0;
	memset(len, 0, sizeof(len));
	memset(son, 0, sizeof(son));
	memset(sec, 0, sizeof(sec));
	memset(dep, 0, sizeof(dep));
	dfs1(rt, 0);
	dfs2(rt, 0);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i < n; ++i)
	{
		int x, y; cin >> x >> y;
		add(x, y), add(y, x); 
	}
	for(int i = 1; i <= n; ++i) cin >> a[i];
	dfs(1, 0, 0, p1), bj = 0, dfs(p1, 0, 0, p2);
	solve(p1), solve(p2);
	for(int i = 1; i <= n; ++i) cout << ans[i] << '\n';
	return 0;
}
```
