考虑一个类似的问题。如果要求的是相同颜色的距离最大值而非不同，应该怎么做？

显然的根据直径合并的经典性质，对于每种颜色开一棵动态开点线段树，每个节点维护区间内这种颜色的直径端点。然后搞个 `multiset` 维护每棵线段树的根的答案即可。

现在考虑原题。发现在这个思路上改改就对了。具体地，我们还是维护每种颜色的直径。然后建立一棵外层线段树，以颜色为下标，维护每个区间内的最大异色答案，以及不关心颜色是否相同的直径端点。合并仍然考虑 $\dbinom{4}{2}=6$ 种方案即可。

由于线段树进行了动态开点，我们要求 $O(n \log n)$ 次 LCA，如果使用树剖或者倍增维护 LCA，复杂度到达了 $O(n \log^2 n)$，可能有些压力。这里使用 ST 表维护欧拉序的做法就可以做到 $O(n \log n)-O(1)$ 求 LCA。总复杂度为 $O(n \log n)$。题目时限很宽松，常数大一点理应也能通过。注意多测清空。

代码：

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <vector>
#include <array>
#include <set>
#include <map>
using namespace std;

using ll = long long;

const int N = 5e5 + 5, M = 1e6 + 5;

vector<pair<int, int>> G[N];

int q, col[N];

namespace RMQ
{
	int pos[M], idx, euler[M], dep[M], ra[M];
	int st[M][20];
	int LG2[M];
	void dfs(int u, int fa, int d)
	{
		euler[++idx] = u;
		dep[idx] = d;
		ra[idx] = u;
		if (!pos[u]) pos[u] = idx;
		for (auto& [j, w] : G[u])
		{
			if (j == fa) continue;
			dfs(j, u, d + 1);
			euler[++idx] = u;
			ra[idx] = u;
			dep[idx] = d;
		}
	}
	const static inline void Init() noexcept
	{
		for (int i = 1; i <= idx; i++)
		{
			ra[i] = pos[i] = euler[i] = dep[i] = 0;
			for (int j = 0; j < 20; j++) st[i][j] = 0;
		}
		idx = 0;
		dfs(1, 0, 1);
		for (int i = 1; i <= idx; i++) st[i][0] = i;
		for (int j = 1; j < 20; j++)
		{
			for (int i = 1; i + (1 << j) - 1 <= idx; i++)
			{
				if (dep[st[i][j - 1]] < dep[st[i + (1 << (j - 1))][j - 1]]) st[i][j] = st[i][j - 1];
				else st[i][j] = st[i + (1 << (j - 1))][j - 1];
			}
		}
	}
	const inline static int query(int l, int r) noexcept
	{
		if (l > r) swap(l, r);
		int len = r - l + 1, p = LG2[len];
		int x = st[l][p], y = st[r - (1 << p) + 1][p];
		return (dep[x] < dep[y] ? ra[x] : ra[y]);
	}
	const inline static int LCA(int u, int v) noexcept
	{
		return query(pos[u], pos[v]);
	}
}

int n;
ll dis[N];

void dfs(int u, int fa)
{
	for (auto& [j, w] : G[u])
	{
		if (j ^ fa)
		{
			dis[j] = dis[u] + w;
			dfs(j, u);
		}
	}
}

struct Query
{
	int op, x, c, d;
}qry[N];

inline ll querydis(int u, int v)
{
	int L = RMQ::LCA(u, v);
	return dis[u] + dis[v] - (dis[L] << 1ll);
}

int tmp[5];

class SegmentTree1
{
public:
	int idx;
	struct Node
	{
		int ls, rs, nu, nv;
	}tr[N * 30];
	void pushup(int u)
	{
		int ls = tr[u].ls, rs = tr[u].rs;
		tr[u].nu = tr[u].nv = 0;
		tmp[1] = tr[ls].nu, tmp[2] = tr[ls].nv, tmp[3] = tr[rs].nu, tmp[4] = tr[rs].nv;
		ll maxd = -1;
		int ru = 0, rv = 0;
		for (int i = 1; i <= 4; i++)
		{
			if (!tmp[i]) continue;
			for (int j = i; j <= 4; j++)
			{
				if (!tmp[j]) continue;
				ll d = querydis(tmp[i], tmp[j]);
				if (d > maxd)
				{
					maxd = d;
					ru = tmp[i], rv = tmp[j];
				}
			}
		}
		tr[u].nu = ru, tr[u].nv = rv;
	}
	int ins(int u, int l, int r, int x, bool v)
	{
		if (!u)
		{
			u = ++idx;
			tr[u].ls = tr[u].rs = tr[u].nu = tr[u].nv = 0;
		}
		if (l == r)
		{
			if (v)
			{
				tr[u].nu = tr[u].nv = x;
			}
			else tr[u].nu = tr[u].nv = 0;
			return u;
		}
		int mid = l + r >> 1;
		if (x <= mid) tr[u].ls = ins(tr[u].ls, l, mid, x, v);
		else tr[u].rs = ins(tr[u].rs, mid + 1, r, x, v);
		pushup(u);
		return u;
	}
}sgt1;

class SegmentTree2
{
public:
	struct Node
	{
		int l, r, nu, nv;
		ll maxn;
	}tr[N << 2];
	void pushup(int u)
	{
		tr[u].maxn = max(tr[u << 1].maxn, tr[u << 1 | 1].maxn);
		tr[u].nu = tr[u].nv = 0;
		ll maxd = -1;
		int ru = 0, rv = 0;
		int ls = u << 1, rs = u << 1 | 1;
		tmp[1] = tr[ls].nu, tmp[2] = tr[ls].nv, tmp[3] = tr[rs].nu, tmp[4] = tr[rs].nv;
		for (int i = 1; i <= 4; i++)
		{
			if (!tmp[i]) continue;
			for (int j = i; j <= 4; j++)
			{
				if (!tmp[j]) continue;
				ll d = querydis(tmp[i], tmp[j]);
				if (col[tmp[i]] ^ col[tmp[j]])
				{
					tr[u].maxn = max(tr[u].maxn, d);
				}
				if (d > maxd)
				{
					maxd = d, ru = tmp[i], rv = tmp[j];
				}
			}
		}
		tr[u].nu = ru, tr[u].nv = rv;
	}
	void build(int u, int l, int r)
	{
		tr[u] = { l, r, 0, 0, 0ll };
		if (l == r) return;
		int mid = l + r >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
	}
	void update(int u, int x, int nu, int nv)
	{
		if (tr[u].l == tr[u].r)
		{
			tr[u].nu = nu, tr[u].nv = nv, tr[u].maxn = 0ll;
			return;
		}
		int mid = tr[u].l + tr[u].r >> 1;
		if (x <= mid) update(u << 1, x, nu, nv);
		else update(u << 1 | 1, x, nu, nv);
		pushup(u);
	}
	pair<int, int> query(int u, int x)
	{
		if (tr[u].l == tr[u].r) return make_pair(tr[u].nu, tr[u].nv);
		int mid = tr[u].l + tr[u].r >> 1;
		if (x <= mid) return query(u << 1, x);
		return query(u << 1 | 1, x);
	}
}sgt2;
int rt[N], t;

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	for (int i = 2; i < M; i++) RMQ::LG2[i] = RMQ::LG2[i >> 1] + 1;
	cin >> t;
	while (t--)
	{
		for (int i = 1; i <= n; i++) G[i].clear(), G[i].shrink_to_fit(), col[i] = 0;
		n = 1;
		cin >> q >> col[1];
		for (int i = 1; i <= q; i++) rt[i] = 0;
		sgt1.idx = 0;
		for (int i = 1; i <= q; i++)
		{
			cin >> qry[i].op >> qry[i].x >> qry[i].c;
			if (qry[i].op == 0)
			{
				cin >> qry[i].d;
				n++;
				col[n] = qry[i].c;
				G[qry[i].x].emplace_back(n, qry[i].d);
				G[n].emplace_back(qry[i].x, qry[i].d);
			}
		}
		dfs(1, 0);
		RMQ::Init();
		int rn = n;
		rt[col[1]] = sgt1.ins(rt[col[1]], 1, n, 1, 1);
		sgt2.build(1, 1, q);
		sgt2.update(1, col[1], 1, 1);
		n = 1;
		for (int i = 1; i <= q; i++)
		{
			if (qry[i].op == 0)
			{
				n++;
				rt[col[n]] = sgt1.ins(rt[col[n]], 1, rn, n, 1);
				int nu = sgt1.tr[rt[col[n]]].nu, nv = sgt1.tr[rt[col[n]]].nv;
				sgt2.update(1, col[n], nu, nv);
			}
			else
			{
				int x = qry[i].x;
				rt[col[x]] = sgt1.ins(rt[col[x]], 1, rn, x, 0);
				int nu = sgt1.tr[rt[col[x]]].nu, nv = sgt1.tr[rt[col[x]]].nv;
				sgt2.update(1, col[x], nu, nv);
				col[x] = qry[i].c;
				rt[col[x]] = sgt1.ins(rt[col[x]], 1, rn, x, 1);
				nu = sgt1.tr[rt[col[x]]].nu, nv = sgt1.tr[rt[col[x]]].nv;
				sgt2.update(1, col[x], nu, nv);
			}
			cout << sgt2.tr[1].maxn << "\n";
		}
	}
	return 0;
}
```
