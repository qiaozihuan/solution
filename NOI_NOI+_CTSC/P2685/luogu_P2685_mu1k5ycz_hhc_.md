# 题意概括

有一张连通图，可以任意删去一条边，使 $1$ 到 $n$ 的最短路**最大**。

$1≤n≤100000,1≤m≤200000$

# 思路

首先，我们有一个最开始的 $1$ 到 $n$ 的最短路，记为 $link$。

显然，我们只能删除 $link$ 上的边，不然这条边毫无贡献。

那么我们跑 $n$ 遍 dij，就得到了 P1186 的伪解和 P2176 的正解。时间复杂度 $O(n(n+m)\log m)$

接下来思路要延续就很难了，所以你要知道这两个转化：

1. 对于一个单源最短路，有性质：任意两点的最短路路径的重合部分一定是一段前缀。换言之，我们可以源点为根，构建一颗**最短路树**，每个节点以最短路与根相连。

2. 删去一条边，可以化为，让另一条边必须要走，将原先的边“架空”。

所以我们枚举哪条边 $(u,v)$ 被删除，然后它会对区间$[l_u,r_v-1]$ 这些边造成 $dis_{1,u}+w_{u,v}+dis_{v,n}$ 的贡献。

$l_u$ 为 $dis_{1,u}$ 与 $link$ 前缀分开的那个点，$r_v$ 同理。

线段树维护即可，注意只需查询一次，所以无需懒标记，最后 pushdown 一次即可。

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5 + 5;
const int M = 2e5 + 5;
const ll inf = 0x3f3f3f3f3f3f3f3f;
inline ll read()
{
	ll x = 0, f = 1;
	char c = getchar();
	while (!isdigit(c))
	{
		if (c == '-') f = -1;
		c = getchar();
	}
	while (isdigit(c))
	{
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x)
{
	if (x < 0)
	{
		x = -x;
		putchar('-');
	}
	if (x > 9) write(x / 10);
	putchar(x % 10 + '0');
}
struct edge
{
	int ed, nxt, w;
}b[M << 1];
struct node
{
	int l, r;
	ll v;
}tri[N << 2];
struct node_dij
{
	ll d;
	int id;
	friend bool operator > (const node_dij &a, const node_dij &b)
	{
		return a.d > b.d;
	}
};
bool vis[N], is_linkedge[M << 1];
int nbs[N], tot_edge, tot_link, n, m, id[N], tot, lik[N], l[N], r[N], qq[N << 1];
ll dis1[N], dis2[N], ans, cnt, res[N]; 
priority_queue<node_dij, vector<node_dij>, greater<node_dij> > q, emp;
inline void add_edge(int x, int y, int z)
{
	b[++tot_edge] = {y, nbs[x], z};
	nbs[x] = tot_edge;
}
void build(int l, int r, int p)
{
	tri[p].l = l, tri[p].r = r, tri[p].v = inf;
	if (l == r) return;
	int mid = (l + r) >> 1;
	build(l, mid, p << 1); build(mid + 1, r, p << 1 | 1);
}
void update(int l, int r, int p, ll c)
{
	
	if (tri[p].l >= l && tri[p].r <= r)
	{
		tri[p].v = min(tri[p].v, c);
		return;
	}
	int mid = (tri[p].l + tri[p].r) >> 1;
	if (l <= mid) update(l, r, p << 1, c);
	if (r > mid) update(l, r, p << 1 | 1, c);
}
void pushdown(int p)
{
	if (tri[p].l == tri[p].r) 
	{
		res[tri[p].l] = tri[p].v;
		return;
	}
	tri[p << 1].v = min(tri[p << 1].v, tri[p].v);
	tri[p << 1 | 1].v = min(tri[p << 1 | 1].v, tri[p].v);
	pushdown(p << 1); pushdown(p << 1 | 1);
}
void dij(int s, ll *dis)
{
	q = emp;
	for (int i = 1; i <= n; i++)
	{
		vis[i] = 0;
		dis[i] = inf;
	}
	dis[s] = 0;
	q.push({0, s});
	while (!q.empty())
	{
		int u = q.top().id;
		q.pop();
		if (vis[u]) continue;
		vis[u] = 1;
		for (int x = nbs[u]; x; x = b[x].nxt)
		{
			int v = b[x].ed, w = b[x].w;
			if (dis[v] > dis[u] + w)
			{
				dis[v] = dis[u] + w;
				q.push({dis[v], v});
			}
		}
	}
}
void get_link()
{
	int pos = 1;
	while (pos != n)
	{
		lik[++tot_link] = pos;
		id[pos] = tot_link;
		for (int x = nbs[pos]; x; x = b[x].nxt)
			if (dis2[pos] == dis2[b[x].ed] + b[x].w)
			{
				is_linkedge[x] = 1;
				pos = b[x].ed;
				break;
			}
	}
	lik[++tot_link] = n;
	id[n] = tot_link;
}
void get_tree(int src, int *arr, ll *dis)
{
	int head = 1, tail = 0;
	arr[lik[src]] = src;
	qq[++tail] = lik[src];
	while (head <= tail)
	{
		int u = qq[head++];
		for (int x = nbs[u]; x; x = b[x].nxt)
		{
			int v = b[x].ed;
			if (id[v] == 0 && arr[v] == 0 && dis[u] + b[x].w == dis[v])
			{
				qq[++tail] = v;
				arr[v] = src;
			}
		}
	}
}
int main()
{
	n = read(); m = read();
	for (int i = 1, u, v, w; i <= m; i++)
	{
		u = read(); v = read(); w = read();
		add_edge(u, v, w);
		add_edge(v, u, w);
	}
	dij(1, dis1);
	dij(n, dis2);
	get_link();
	for (int i = 1; i <= tot_link; i++) get_tree(i, l, dis1);
	for (int i = tot_link; i >= 1; i--) get_tree(i, r, dis2);
	build(1, tot_link, 1);
	for (int u = 1; u <= n; u++)
		for (int x = nbs[u]; x; x = b[x].nxt)
		{
			int v = b[x].ed;
			if (is_linkedge[x] || l[u] >= r[v] || l[u] <= 0 || r[v] <= 0) continue;
			update(l[u], r[v] - 1, 1, dis1[u] + b[x].w + dis2[v]);
		}
	pushdown(1);
	for (int i = 1; i < tot_link; i++)
	{
		if (ans < res[i])
		{
			ans = res[i];
			cnt = 1;
		}else if (ans == res[i]) cnt++;
	}
	if (ans == dis1[n]) cnt = m;
	write(ans), putchar(' '), write(cnt);
	return 0;
}
```
