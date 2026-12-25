根据经典套路我们知道对于固定的 $r$，$v_l = \gcd \limits_{i=l}^r a_i$ 只有本质不同的 $O(\log V)$ 个值，按照 $r$ 扫描线维护所有本质不同的 $v_l$ 以及其最靠左的 $l$。我们知道答案选择的区间 $[l',r']$ 满足 $l'=l$ 或者在 $r'$ 时有 $v_{l'-1} \neq v_{l'}$。总共有 $O(n \log V)$ 个有效区间，询问矩形 $\max$，直接扫描线维护可以做到 $O(n \log V \log n)$，可以通过。

注意到扫描线过程中本质要做 $O(n \log V)$ 次前缀 chkmax，查询 $O(n)$ 次后缀 $\max$。维护单调栈可以做到总复杂度 $O(n \log V)$。

$O(n \log n \log V)$ 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

constexpr int N = 2e5 + 5;

int n, q;
array<int, N> a, l, r;
array<ll, N> ans, s; 
array<vector<int>, N> qry, ql;

class Fenwick_Tree
{
public:
	array<ll, N> tr;
	inline void update(int u, ll x)
	{
		while (u < N) tr[u] = max(tr[u], x), u += u & -u;	
	} 
	inline ll query(int u)
	{
		ll res = 0;
		while (u) res = max(res, tr[u]), u -= u & -u;
		return res;
	}
}fwt;

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> q; 
	for (int i = 1; i <= n; i++) 
	{
		cin >> a[i];
		s[i] = s[i - 1] + a[i];
	}
	for (int i = 1; i <= q; i++)
	{
		cin >> l[i] >> r[i];
		qry[r[i]].emplace_back(i);
		ql[l[i]].emplace_back(i);
	}
	vector<pair<int, int>> pos;
	for (int i = 1; i <= n; i++)
	{
		pos.emplace_back(i, a[i]);
		for (auto &[x, y] : pos) y = gcd(y, a[i]);
		vector<pair<int, int>> npos;
		int lst = -1;
		for (auto &[x, y] : pos)
		{
			if (y != lst) npos.emplace_back(x, y);
			lst = y; 
		}
		pos.swap(npos);
		for (auto &[x, y] : pos)
		{
			fwt.update(n - x + 1, y * (s[i] - s[x - 1]));
		}
		for (auto &id : qry[i]) 
		{
			ans[id] = fwt.query(n - l[id] + 1);
			ans[id] = max(ans[id], (s[r[id]] - s[l[id] - 1]) * prev(upper_bound(pos.begin(), pos.end(), make_pair(l[id], (int)1e9)))->second);
		}
	}
	vector<pair<int, int>>().swap(pos);
	for (int i = n; i >= 1; i--)
	{
		pos.emplace_back(i, a[i]);
		for (auto &[x, y] : pos) y = gcd(y, a[i]);
		vector<pair<int, int>> npos;
		int lst = -1;
		for (auto &[x, y] : pos)
		{
			if (y != lst) npos.emplace_back(x, y);
			lst = y; 
		}
		pos.swap(npos);
		for (auto &id : ql[i]) 
		{
			for (auto &[x, y] : pos)
			{
				if (x <= r[id]) ans[id] = max(ans[id], (s[x] - s[i - 1]) * y);
			}
		}
	}
	for (int i = 1; i <= q; i++) cout << ans[i] << "\n";
	return 0;
}
```
