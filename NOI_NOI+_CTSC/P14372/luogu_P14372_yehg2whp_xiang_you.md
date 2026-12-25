题意还是很清楚的，这里就不多说了。

由于题目中说了任意两个城镇的高度均不相同，所以这个图是一个有向无环图（DAG）。

我们考虑根号分治，设阈值为 $w$。

- 若 $Y < w$，我们预处理出以每个点为终点的**前 $w$ 远**的节点编号及其距离。
- 若 $Y \ge w$，这样的 $Y$ 最多只会有 $\frac{\sum Y}{w}$ 个。我们可以利用 DAG 的性质去做拓扑排序，用 $O(n)$ 的复杂度得到以 $T$ 为终点时每个点到它的距离。

对于 $Y < w$，我们考虑如何进行预处理。

还是借助 DAG 的性质做拓扑排序，在拓扑排序中删掉 $(u\to v)$ 这条边的时候，我们把 $u$ 的信息加到 $v$ 上，也就是做一个两个有序序列的合并即可，可以线性 $O(w)$ 做到。

因此 $Y < w$ 的预处理部分的时间复杂度和空间复杂度均为 $O(mw)$。

处理询问的时候，我们只需要扫一下预处理的数组，找到距离最远的且可以参加的海狸编号即可。由于 $Y < w$ 而我们预处理了前 $w$ 大的，所以不会存在预处理的所有海狸都不能参加的情况（也就是说只要有解我们肯定不会漏掉）。

询问部分的时间复杂度为 $O(qw)$。

---

而对于 $Y \ge w$，我们不妨建一个反图，然后从 $T$ 开始 BFS 标记所有可以到达的点，是 $O(n)$ 的。

我们标记的点，其实就是在原图中可以到达 $T$ 的点。

那么对于没有标记的点，我们把它们的出边都“砍掉”，也就是把连向节点的度数都相应的减掉 $1$。这样我们就可以对处理后的图做拓扑排序，从而 $O(m)$ 地算出来反图上每个点到 $T$ 的距离了，对可以参加的点的距离取最大值即可。

因此这部分时间复杂度为 $O(\frac{(n+m)\sum Y}{w})$。

---

综上所述，这个算法的总的时间复杂度为 $O(qw + mw + \frac{(n+m)\sum Y}{w})$，本题中我们可以认为 $n,m,q,\sum Y$ 都是同阶的，因此时间复杂度也可以粗略地写作 $O(nw + \frac{n^2}{w})$。

利用基本不等式去平衡一下这个复杂度，可以得到 $nw = \frac{n^2}{w}$，解得 $w = \sqrt n$。

所以最终算法的时空复杂度均为 $O(n\sqrt n)$。

由于这题空间比较紧张，所以我们可以把 $w$ 取得稍微小一些，这样对时间复杂度的影响也并不是很大。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 100005, M = 200005;
int n,m,q,u,v,s,cnt,d[N];
int deg[N],y,ans,w,c[N];
int len[N],juli[N],h[N];
bool vis[N],tag[N];
vector<int> g[N],e[N],dis[N],dp[N];
queue<int> p;
void clone(int x,int siz)
{
	len[x] = siz;
	for (int i=1;i<=siz;i++)
	{
		dis[x][i] = dis[0][i];
		dp[x][i] = dp[0][i];
		vis[dp[0][i]] = 0;
	}
	return;
}
void merge(int x,int y)
{
	int l = 1, r = 1, tot = 0;
	int sizx = len[x], sizy = len[y];
	while (l <= sizx && r <= sizy && tot < w)
	{
		if (dis[x][l] > dis[y][r] + 1)
		{
			if (vis[dp[x][l]]) 
			{
				l++;
				continue;
			}
			vis[dp[x][l]] = 1;
			dis[0][++tot] = dis[x][l];
			dp[0][tot] = dp[x][l++];
		}
		else
		{
			if (vis[dp[y][r]])
			{
				r++;
				continue;
			}
			vis[dp[y][r]] = 1;
			dis[0][++tot] = dis[y][r] + 1;
			dp[0][tot] = dp[y][r++];
		}
	}
	if (tot == w) 
	{
		clone(x,tot);
		return;
	}
	while (l <= sizx && tot < w)
	{
		if (vis[dp[x][l]])
		{
			l++;
			continue;
		}
		vis[dp[x][l]] = 1;
		dis[0][++tot] = dis[x][l];
		dp[0][tot] = dp[x][l++];
	}
	while (r <= sizy && tot < w)
	{
		if (vis[dp[y][r]])
		{
			r++;
			continue;
		}
		vis[dp[y][r]] = 1;
		dis[0][++tot] = dis[y][r] + 1;
		dp[0][tot] = dp[y][r++];
	}
	clone(x,tot);
	return;
}
void bfs()
{
	p.push(s);
	while (!p.empty())
	{
		int u = p.front();
		p.pop();
		tag[u] = 1;
		for (int i=0;i<(int)g[u].size();i++)
		{
			int v = g[u][i];
			if (tag[v]) continue;
			p.push(v);
		}
	}
	for (int i=1;i<=n;i++) d[i] = h[i];
	for (int i=1;i<=n;i++)
	{
		juli[i] = 0;
		if (tag[i])
		{
			tag[i] = 0;
			continue;
		}
		for (int j=0;j<(int)g[i].size();j++) 
			d[g[i][j]]--;
	}
	p.push(s);
	while (!p.empty())
	{
		int u = p.front();
		p.pop();
		if (!vis[u]) ans = max(ans,juli[u]);
		for (int i=0;i<(int)g[u].size();i++)
		{
			int v = g[u][i];
			d[v]--;
			juli[v] = max(juli[v],juli[u]+1);
			if (d[v]) continue;
			p.push(v);
		}
	}
}
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	w = 200;
	for (int i=1;i<=m;i++)
	{
		scanf("%d%d",&u,&v);
		e[u].push_back(v);
		g[v].push_back(u);
		deg[v]++; h[u]++;
	}
	for (int i=0;i<=n;i++)
	{
		dis[i].resize(w+5);
		dp[i].resize(w+5);
	}
	for (int i=1;i<=n;i++)
	{
		dp[i][1] = i;
		dis[i][1] = 0;
		len[i] = 1;
		if (deg[i]) continue;
		p.push(i);
	}
	while (!p.empty())
	{
		int u = p.front();
		p.pop();
		for (int i=0;i<(int)e[u].size();i++)
		{
			int v = e[u][i];
			merge(v,u);
			deg[v]--;
			if (deg[v]) continue;
			p.push(v);
		}
	}
	while (q--)
	{
		ans = -1;
		scanf("%d%d",&s,&y);
		for (int i=1;i<=y;i++) 
		{
			scanf("%d",&c[i]);
			vis[c[i]] = 1;
		}
		if (y < w)
		{
			for (int i=1;i<=len[s];i++)
			{
				if (!vis[dp[s][i]])
				{
					ans = dis[s][i];
					break;
				}
			} 
		}
		else bfs();
		for (int i=1;i<=y;i++) vis[c[i]] = 0;
		printf("%d\n",ans);
	}
	return 0;
}
```
