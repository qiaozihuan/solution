过于套路了。

没强制在线，考虑离线扫描线。扫描 $r$ 从 $1$ 到 $n$。注意到序列上每个数在以 $r$ 为右端点的讯问中要么是 $0$，要么是之前最后一次包含这个区间的覆盖操作所覆盖的值。

使用颜色均摊段与树状数组就能直接维护这个信息了。复杂度 $O(n \log n)$。不卡常。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
#include <cmath>
#include <cstring>
#include <set>
#include <array>
#include <map>
using namespace std;

using ll = long long;

const int N = 5e5 + 5;

int n, m, q;
array<int, N> l, r, v;
array<ll, N> ans;
vector<pair<int, int>> qry[N];

class Fenwick_Tree
{
public:
	array<ll, N> tr;
	void update(int x, ll v)
	{
		if (!v) return;
		while (x < N)
		{
			tr[x] += v, x += x & -x;
		}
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

class ODT
{
public:
	struct Node
	{
		int l, r;
		mutable int v;
		int val;
		Node(int l, int r, int v, int val) :l(l), r(r), v(v), val(val) {}
		Node() = default;
		bool operator<(const Node& x) const noexcept
		{
			return l < x.l;
		}
	};
	set<Node> st;
	auto split(int x)
	{
		auto it = st.upper_bound(Node(x, 0, 0, 0));
		--it;
		if (it->l == x) return it;
		Node c = *it;
		st.erase(it);
		st.insert(Node(c.l, x - 1, c.v, c.val));
		return st.insert(Node(x, c.r, c.v, c.val)).first;
	}
	void assign(int l, int r, int c, int val)
	{
		auto itr = split(r + 1), itl = split(l);
		auto ri = itl;
		for (; itl != itr; ++itl)
		{
			bt.update(itl->v, 1ll * -itl->val * (itl->r - itl->l + 1));
		}
		bt.update(c, 1ll * val * (r - l + 1));
		st.erase(ri, itr);
		st.insert(Node(l, r, c, val));
	}
}odt;

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> m >> n >> q;
	for (int i = 1; i <= m; i++) cin >> l[i] >> r[i] >> v[i];
	for (int i = 1; i <= q; i++)
	{
		int l, r;
		cin >> l >> r;
		qry[r].emplace_back(l, i);
	}
	odt.st.insert(ODT::Node(1, n, 0, 0));
	for (int i = 1; i <= m; i++)
	{
		odt.assign(l[i], r[i], i, v[i]);
		for (auto& [l, id] : qry[i])
		{
			ans[id] = bt.query(N - 1) - bt.query(l - 1);
		}
	}
	for (int i = 1; i <= q; i++) cout << ans[i] << "\n";
	return 0;
}
```
