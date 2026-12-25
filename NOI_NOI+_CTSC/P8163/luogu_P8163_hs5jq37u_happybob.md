考虑有向线段和询问都是从左往右怎么办。

记 $f_{i,j}$ 表示从点 $i$ 出发，乘至多 $2^j$ 次车能到达的最右位置。倍增，从小到大枚举 $j$ 并维护线段树即可。

询问时，考虑从大到小枚举 $x$，尝试走 $2^x$ 步并判断是否会超过目标位置。最终步数加 $1$ 即为答案。

存在反向的询问与线段时，额外维护 $g_{i,j}$ 表示从点 $i$ 出发至多 $2^j$ 次到达的最左位置。显然转移对于 $j$ 来说是无后效性的，于是套用上述做法即可。总复杂度 $O((n+q) \log^2 n+m \log n)$。

将线段树换为线性 RMQ 可做到 $O((n+q+m)\log n)$。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <array>
#include <set>
#include <map>
using namespace std;

constexpr int N = 1e5 + 5;
array<int, N> lft, rt;

int n, m, q, k;

array<vector<pair<int, int>>, N> vl, vr;

class SegmentTree
{
public:
	struct Node
	{
		int l, r, maxn;
	};
	array<Node, N << 2> tr;
	void pushup(int u)
	{
		tr[u].maxn = max(tr[u << 1].maxn, tr[u << 1 | 1].maxn);
	}
	void build(int u, int l, int r)
	{
		tr[u] = { l, r, (int)-1e9 };
		if (l == r) return;
		int mid = l + r >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
	}
	void update(int u, int x, int v)
	{
		if (tr[u].l == tr[u].r)
		{
			tr[u].maxn = v;
			return;
		}
		int mid = tr[u].l + tr[u].r >> 1;
		if (x <= mid) update(u << 1, x, v);
		else update(u << 1 | 1, x, v);
		pushup(u);
	}
	int query(int u, int l, int r)
	{
		if (tr[u].l >= l and tr[u].r <= r) return tr[u].maxn;
		int mid = tr[u].l + tr[u].r >> 1, res = (int)-1e9;
		if (l <= mid) res = query(u << 1, l, r);
		if (r > mid) res = max(res, query(u << 1 | 1, l, r));
		return res;
	}
};

array<SegmentTree, 19> fs, gs;
array<array<int, 19>, N> f, g;

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> k >> m;
	for (int i = 1; i <= m; i++)
	{
		int a, b;
		cin >> a >> b;
		if (a < b)
		{
			int r = min(a + k - 1, b - 1);
			vl[a].emplace_back(b, 1);
			vl[r + 1].emplace_back(b, -1);
		}
		else
		{
			swap(a, b);
			int l = max(a + 1, b - k + 1);
			vr[b].emplace_back(a, 1);
			vr[l - 1].emplace_back(a, -1);
		}
	}
	for (int i = 1; i <= n; i++) lft[i] = rt[i] = i;
	multiset<int> st;
	for (int i = 1; i <= n; i++)
	{
		for (auto&& [x, op] : vl[i])
		{
			if (op == 1) st.emplace(x);
			else st.erase(st.find(x));
		}
		if (st.size()) rt[i] = max(rt[i], *st.rbegin());
	}
	st.clear();
	for (int i = n; i >= 1; i--)
	{
		for (auto&& [x, op] : vr[i])
		{
			if (op == 1) st.emplace(x);
			else st.erase(st.find(x));
		}
		if (st.size()) lft[i] = min(lft[i], *st.begin());
	}
	fs[0].build(1, 1, n), gs[0].build(1, 1, n);
	for (int i = 1; i <= n; i++)
	{
		f[i][0] = rt[i], g[i][0] = lft[i];
		fs[0].update(1, i, rt[i]);
		gs[0].update(1, i, -lft[i]);
	}
	for (int j = 1; j < 19; j++)
	{
		fs[j].build(1, 1, n), gs[j].build(1, 1, n);
		for (int i = 1; i <= n; i++) g[i][j] = (int)1e9;
		for (int i = 1; i <= n; i++)
		{
			int l = -gs[j - 1].query(1, i, i), r = fs[j - 1].query(1, i, i);
			f[i][j] = fs[j - 1].query(1, l, r);
			g[i][j] = -gs[j - 1].query(1, l, r);
			fs[j].update(1, i, f[i][j]);
			gs[j].update(1, i, -g[i][j]);
		}
	}
	cin >> q;
	while (q--)
	{
		int s, t;
		cin >> s >> t;
		int l = s, r = s;
		int ans = 0;
		for (int i = 18; i >= 0; i--)
		{
			int y = fs[i].query(1, l, r), x = -gs[i].query(1, l, r);
			if (x <= t && t <= y) continue;
			ans += (1 << i);
			l = x, r = y;
		}
		int y = fs[18].query(1, l, r), x = -gs[18].query(1, l, r);
		if (!(x <= t && t <= y)) cout << "-1\n";
		else cout << ans + 1 << "\n";
	}
	return 0;
}
```
