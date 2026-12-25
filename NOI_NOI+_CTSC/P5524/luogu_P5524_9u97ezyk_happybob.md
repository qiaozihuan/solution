在 Ynoi 里算很简单的了。

考虑没有交换操作怎么做。显然每个单点查询只会被之前最后一次包含这个位置的区间覆盖所影响。查询是朴素的二维数点，没啥难度。

现在考虑交换操作是什么。对于每个单点查询，如果之前最后一次涉及到这个点的操作是区间覆盖，那么还是按照之前的做法就行。如果是交换操作，相当于在这个交换操作之前求对应交换的那个值是什么。但是如果你直接把这个单点查询放到之前的那个位置是行不通的，这样复杂度不对。考虑用个并查集维护就行了。

现在所有询问都是二维数点这样的问题。可以在线主席树或者离线树状数组。显然树状数组常数更小。总复杂度 $O(n \log n)$。这种做法应该可以无压力通过，不太需要卡常。


```cpp
#include <iostream>
#include <array>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <queue>
using namespace std;

using ll = long long;

const int N = 1e6 + 5, M = 2 * N;

int n, m, q;
array<int, N> ret, mp;
array<int, M> ra;
int idx;
array<ll, N> ans;
array<array<int, 2>, N> id, lst;

struct Query
{
	int op, l, r, x;
	Query() = default;
	Query(int op, int l, int r, int x) :op(op), l(l), r(r), x(x) {}
};

array<Query, N> qry;

class Union_Find
{
public:
	array<int, M> fa;
	void Init()
	{
		for (int i = 0; i < M; i++) fa[i] = i;
	}
	int find(int u)
	{
		return (fa[u] == u ? u : fa[u] = find(fa[u]));
	}
	void merge(int u, int v)
	{
		fa[find(u)] = find(v);
	}
}uf;

class SegmentTree
{
public:
	struct Node
	{
		int l, r, tag;
	};
	array<Node, N << 2> tr;
	void pushdown(int u)
	{
		if (tr[u].tag)
		{
			tr[u << 1].tag = tr[u << 1 | 1].tag = tr[u].tag;
			tr[u].tag = 0;
		}
	}
	void build(int u, int l, int r)
	{
		tr[u] = { l, r, 0 };
		if (l == r) return;
		int mid = l + r >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
	}
	void update(int u, int l, int r, int t)
	{
		if (tr[u].l >= l and tr[u].r <= r)
		{
			tr[u].tag = t;
			return;
		}
		pushdown(u);
		int mid = tr[u].l + tr[u].r >> 1;
		if (l <= mid) update(u << 1, l, r, t);
		if (r > mid) update(u << 1 | 1, l, r, t);
	}
	int query(int u, int x)
	{
		if (tr[u].l == tr[u].r) return tr[u].tag;
		pushdown(u);
		int mid = tr[u].l + tr[u].r >> 1;
		if (x <= mid) return query(u << 1, x);
		return query(u << 1 | 1, x);
	}
}sgt;

class Fenwick_Tree
{
public:
	array<ll, N> tr;
	void update(int x, ll v)
	{
		while (x < N) tr[x] += v, x += x & -x;
	}
	ll query(int x)
	{
		ll res = 0;
		while (x)
		{
			res += tr[x];
			x -= x & -x;
		}
		return res;
	}
}bt;

vector<pair<int, int>> ve[N];

auto main() -> int
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m >> q;
	sgt.build(1, 1, n);
	uf.Init();
	for (int i = 1; i <= m; i++)
	{
		cin >> qry[i].op >> qry[i].l;
		if (qry[i].op == 1) cin >> qry[i].r;
		else if (qry[i].op == 2) cin >> qry[i].r >> qry[i].x;
		id[i][0] = ++idx;
		ra[idx] = i;
		if (qry[i].op == 1)
		{
			id[i][1] = ++idx;
			ra[idx] = i;
		}
	}
	for (int i = 1; i <= m; i++)
	{
		if (qry[i].op == 2)
		{
			sgt.update(1, qry[i].l, qry[i].r, i);
			continue;
		}
		else if (qry[i].op == 3)
		{
			lst[i][0] = max(sgt.query(1, qry[i].l), mp[qry[i].l]);
		}
		else
		{
			lst[i][0] = max(sgt.query(1, qry[i].l), mp[qry[i].l]);
			lst[i][1] = max(sgt.query(1, qry[i].r), mp[qry[i].r]);
			mp[qry[i].l] = mp[qry[i].r] = i;
		}
	}
	for (int i = m; i >= 1; i--)
	{
		if (qry[i].op == 2) continue;
		else if (qry[i].op == 3)
		{
			int pos = lst[i][0];
			if (qry[pos].op == 2 || !pos) uf.merge(id[i][0], id[pos][0]);
			else
			{
				int k = (qry[i].l == qry[pos].l ? 1 : 0);
				uf.merge(id[i][0], id[pos][k]);
			}
		}
		else
		{
			int pos = lst[i][0];
			if (qry[pos].op == 2 || !pos) uf.merge(id[i][0], id[pos][0]);
			else
			{
				int k = (qry[i].l == qry[pos].l ? 1 : 0);
				uf.merge(id[i][0], id[pos][k]);
			}
			pos = lst[i][1];
			if (qry[pos].op == 2 || !pos) uf.merge(id[i][1], id[pos][0]);
			else
			{
				int k = (qry[i].r == qry[pos].l ? 1 : 0);
				uf.merge(id[i][1], id[pos][k]);
			}
		}
	}
	for (int i = 1; i <= m; i++)
	{
		lst[i][0] = 0;
		ret[i] = 0;
		if (qry[i].op == 3)
		{
			int fa = ra[uf.find(id[i][0])];
			lst[i][0] = fa;
			ret[i] = qry[fa].x;
		}
	}
	for (int i = 1; i <= q; i++)
	{
		int l, r;
		cin >> l >> r;
		ll ans = 0ll;
		ve[r].emplace_back(i, l);
	}
	for (int i = 1; i <= m; i++)
	{
		if (qry[i].op == 3 && ret[i]) bt.update(lst[i][0], ret[i]);
		for (auto& [id, l] : ve[i]) ans[id] = (bt.query(N - 1) - bt.query(l - 1));
	}
	for (int i = 1; i <= q; i++) cout << ans[i] << "\n";
	return 0;
}
```
