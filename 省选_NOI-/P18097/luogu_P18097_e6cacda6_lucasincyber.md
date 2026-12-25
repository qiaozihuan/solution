[题目传送门](https://www.luogu.com.cn/problem/P18097)
## 思路
首先考虑将 $a, b$ 异或起来得到 $c = a \oplus b$，这样我们就可以从 $c$ 开始，最后判断能否构造出一个全零的序列。然后发现区间异或的操作不好处理。所以考虑令 $d_i = c_i \oplus c_{i - 1}$，这里 $c_0 = c_{n + 1} = 0$。这样原本对 $[l, r]$ 进行区间异或操作就变为了分别对 $l, r + 1$ 进行单点异或。

然后考虑图论建模，对 $l, r + 1$ 连一条有向边。如果没有 $k$ 的限制，那么我们只需要统计连通块内 $1$ 的个数的奇偶性，因为一次操作会导致两个数被翻转，所以如果有奇数个 $1$，就一定无解。然后我们考虑分别删掉每一条边（也就是加上 $k$ 的限制）后，还合不合法。我们发现，如果这条边不是一条割边，那并不会改变图的连通性，进而也不会改变每个连通块内 $1$ 的个数。

但如果这条边是一条割边的话，那就会将所在连通块分为两个部分。由于本来 $1$ 的个数为偶数，所以分开之后一定同奇同偶。考虑跑完 Tarjan 后缩点，得到一棵树。我们统计出每一个点子树内 $1$ 的个数，这样在判断一条割边时，只需要取两个部分中儿子的那个部分即可。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e5 + 5;

struct Edge
{
	int v, id;
};

int t, n, m, ti, top, cur;
int a[N], b[N], d[N], l[N], r[N];
int dfn[N], low[N], st[N], bel[N], cnt[N], dep[N];
vector<int> g[N];
vector<Edge> tr[N];

void tarjan(int u, int pre)
{
	dfn[u] = low[u] = ++ti;
	st[++top] = u;
	for (Edge v : tr[u])
	{
		if (v.id == pre) continue;
		if (!dfn[v.v])
		{
			tarjan(v.v, v.id);
			low[u] = min(low[u], low[v.v]);
		}
		else low[u] = min(low[u], dfn[v.v]);
	}
	if (dfn[u] == low[u])
	{
		int x = st[top--];
		cur++;
		while (true)
		{
			bel[x] = cur;
			cnt[cur] += (d[x] == 1);
			if (x == u) break;
			x = st[top--];
		}
	}
}

void dfs(int u, int fa)
{
	dep[u] = dep[fa] + 1;
	for (int v : g[u])
	{
		if (v == fa) continue;
		dfs(v, u);
		cnt[u] += cnt[v];
	}
}

void init()
{
	for (int i = 0; i <= n + 1; i++)
	{
		a[i] = b[i] = d[i] = dfn[i] = low[i] = bel[i] = dep[i] = 0;
		tr[i].clear();
	}
	for (int i = 1; i <= cur; i++)
		cnt[i] = 0, g[i].clear();
	ti = cur = top = 0;
}

void solve()
{
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++)
		scanf("%1d", &a[i]);
	for (int i = 1; i <= n; i++)
		scanf("%1d", &b[i]);
	for (int i = 1; i <= m; i++)
	{
		scanf("%d%d", &l[i], &r[i]);
		r[i]++;
		tr[l[i]].push_back({r[i], i});
		tr[r[i]].push_back({l[i], i});
	}
	for (int i = 1; i <= n + 1; i++)
		d[i] = a[i] ^ b[i] ^ a[i - 1] ^ b[i - 1];
	for (int i = 1; i <= n + 1; i++)
		if (!dfn[i]) tarjan(i, 0);
	for (int i = 1; i <= n + 1; i++)
	{
		for (Edge j : tr[i])
		{
			if (i < j.v && bel[i] != bel[j.v])
			{
				g[bel[i]].push_back(bel[j.v]);
				g[bel[j.v]].push_back(bel[i]);
			}
		}
	}
	for (int i = 1; i <= cur; i++)
		if (!dep[i]) dfs(i, 0);
	for (int i = 1; i <= cur; i++)
	{
		if (dep[i] == 1 && (cnt[i] & 1))
		{
			for (int i = 1; i <= m; i++) printf("0");
			printf("\n");
			init();
			return;
		}
	}
	for (int i = 1; i <= m; i++)
	{
		int u = bel[l[i]], v = bel[r[i]];
		if (u == v)
		{
			printf("1");
			continue;
		}
		int now = (dep[u] < dep[v] ? cnt[v] : cnt[u]);
		if (now & 1) printf("0");
		else printf("1");
	}
	printf("\n");
	init();
}

int main()
{
	scanf("%d", &t);
	while (t--) solve();
	return 0;
}
```
