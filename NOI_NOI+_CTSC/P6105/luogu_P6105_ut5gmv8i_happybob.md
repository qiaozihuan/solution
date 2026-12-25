以为 $C$ 不是常数想了半天想不出来。

正解应该很容易思考。先将插入的所有数对 $C$ 取模。一个容易的思考方向是如果固定了 $i$，$j$ 会怎么选。显然分类讨论，若 $i+j < C$，即 $j<C-i$ 时，$(i+j)\bmod C=i+j$，故 $j$ 应该选小于 $C-i$ 的最大值。若 $i+j \geq C$，$j$ 必然会取模 $C$ 意义下的最大值。所以对于结果的两个数 $(i,j)$，要么 $i,j$ 分别是集合内的最大和次大值，要么 $i+j \leq C$。

最大值和次大值是可以用 `set` 简单维护的。问题现在是 $i+j \leq C$ 的部分。观察最优解的性质。发现对于 $i$ 来讲，最优的必然是 $j$，同时对于 $j$ 来说最优的必然是 $i$，也就是说这个是双向的关系。考虑动态维护双向关系集合。加入一个数直接在 `set` 上做二分就能找到其对应的最优的数，判断是否为双向关系即可。删除同理。同时维护一个 `multiset` 表示所有双向关系的答案。总复杂度 $O(n \log n)$，应该可以无压力通过。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <queue>
#include <array>
#include <map>
#include <set>
using namespace std;

using ll = long long;

const int N = 5e5 + 5;

int n;
ll c, lst;
set<ll> st;
map<ll, int> cnt;
map<ll, int> mtc;
multiset<ll> ans;

inline ll qry(ll x)
{
	// x+y<c => y<c-x
	if (!st.size()) return -1ll;
	auto it = st.lower_bound(c - x);
	if (it == st.begin()) return -1ll;
	--it;
	if (*it == x)
	{
		if (it == st.begin()) return -1ll;
		--it;
	}
	return *it;
}

void ins(ll x)
{
	x %= c;
	if (cnt[x])
	{
		if (++cnt[x] == 2) ans.insert((x + x) % c);
		return;
	}
	cnt[x] = 1;
	ll y = qry(x);
	st.insert(x);
	if (y != -1 && qry(y) == x)
	{
		if (mtc.count(y))
		{
			ans.erase(ans.find((y + mtc[y]) % c));
			mtc.erase(mtc[y]);
		}
		mtc[x] = y, mtc[y] = x;
		ans.insert((x + y) % c);
	}
}

inline ll getmatch(ll x)
{
	ll y = qry(x);
	if (y == -1) return -1ll;
	if (qry(y) == x) return y;
	return -1ll;
}

void del(ll x)
{
	x %= c;
	if (cnt[x] >= 2)
	{
		if (--cnt[x] == 1) ans.erase(ans.find((x + x) % c));
		return;
	}
	cnt[x] = 0;
	if (mtc.count(x))
	{
		ans.erase(ans.find((x + mtc[x]) % c));
		ll y = mtc[x];
		if (mtc[y] != x) exit(-1);
		st.erase(x);
		ll g = getmatch(y);
		if (g != -1)
		{
			if (mtc.count(g))
			{
				ans.erase(ans.find((g + mtc[g]) % c));
				mtc.erase(g);
			}
			mtc[y] = g, mtc[g] = y;
			ans.insert((y + g) % c);
		}
		else if (g == -1) mtc.erase(y);
		mtc.erase(x);
	}
	else
	{
		st.erase(x);
	}
}

void query()
{
	ll res = -1ll;
	if (st.size() >= 2) res = (*(--st.end()) + *(--(--st.end()))) % c;
	if (ans.size()) res = max(res, *ans.rbegin());
	//cout << "Size: " << ans.size() << "\n";
	if (res == -1ll)
	{
		cout << "EE\n";
		lst = 0ll;
	}
	else
	{
		cout << (lst = res) << "\n";
	}
}

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> c;
	while (n--)
	{
		int op;
		ll x;
		cin >> op >> x;
		x ^= lst;
		//cout << "real: " << x << "\n";
		if (op == 1)
		{
			ins(x);
		}
		else del(x);
		query();
	}
	return 0;
}
```
