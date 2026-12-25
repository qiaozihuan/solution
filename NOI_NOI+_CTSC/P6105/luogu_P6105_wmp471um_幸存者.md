介绍一个简单好写的做法，同时会给出严谨证明。

我们先将每个数变成模 $C$ 后的结果，也就是说设 $x=i\bmod C,y=j\bmod C$，考虑什么情况下 $(x,y)$ 可能成为答案。

若 $x+y\ge C$，显然只需要取最大值和次大值即可。下面我们只讨论 $x+y<C$ 的情况，此时只需要在 $x+y<C$ 的前提下让 $x+y$ 尽量大。

对于一个数 $x$，我们定义 $x$ 的最优匹配为集合中满足 $x+y<C$ 的最大的 $y$（$x$ 和 $y$ 可以相等，但不能是同一个元素）。

根据调整法，若最终 $(x,y)$ 可能成为答案，则 $x,y$ 一定都是对方的最优匹配，下面称这样的匹配为双向匹配。

因此我们只需要维护出任意时刻集合内元素的所有双向匹配，查询的时候答案就是其中的最大和。下面我会给出一个做法，并说明它是正确的。

我们维护一个集合 $S$，表示所有可能成为答案的匹配构成的集合。具体操作如下：

- 加入一个元素 $x$ 时，找到它的最优匹配 $y$，将 $(x,y)$ 加入 $S$ 中。
- 删除一个元素 $x$ 时，找到它被删除前的最优匹配 $y$，再找到删除 $x$ 后 $y$ 的最优匹配 $z$，并将 $(y,z)$ 加入 $S$ 中。

因为多余的数对不会影响答案，所以我们只需要证明，任意时刻所有双向匹配均在集合 $S$ 中。

考虑归纳，初始集合为空时显然成立。加入一个元素 $x$ 后，若新增双向匹配，则一定是 $x$ 与 $x$ 的最优匹配，故成立。

如果删除了一个元素 $x$ 后新增了双向匹配 $(a,b)$，则 $a,b$ 中必有一个数在删除 $x$ 前的最优匹配为 $x$，不妨设是 $a$，那么 $b\le x$。

若 $a$ 不等于 $x$ 被删除前的最优匹配 $y$，那么 $a<y$，所以 $b+a<b+y\le x+y<C$，这与删除 $x$ 后 $a$ 是 $b$ 的最优匹配矛盾，故 $a=y$。

因此我们一定将新增的双向匹配加入了集合，故结论成立。

找最优匹配可以用 multiset 维护数的集合，$S$ 可以用 priority_queue 维护，每次查询的时候依次取出堆顶判断直到合法。时间复杂度 $O(n\log n)$，跑得飞快。

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int n, m;
	cin >> n >> m;
	multiset<int> s;
	priority_queue<array<int, 3>> q;
	int ans = 0;
	for (int i = 1; i <= n; i++)
	{
		int op, x;
		cin >> op >> x;
		x = (x ^ ans) % m;
		if (op == 1)
		{
			auto it = s.lower_bound(m - x);
			if (it != s.begin())
			{
				int y = *--it;
				q.push({x + y, x, y});
			}
			s.insert(x);
		}
		else
		{
			s.erase(s.find(x));
			auto it = s.lower_bound(m - x);
			if (it != s.begin())
			{
				int y = *--it;
				it = s.lower_bound(m - y);
				if (it != s.begin())
				{
					it--;
					if (*it != y || it != s.begin())
					{
						if (*it == y) it--;
						int z = *it;
						q.push({y + z, y, z});
					}
				}
			}
		}
		if (s.size() < 2)
		{
			cout << "EE" << '\n';
			ans = 0;
		}
		else
		{
			ans = 0;
			while (!q.empty())
			{
				auto [w, x, y] = q.top();
				if ((x == y && s.count(x) >= 2) || (x != y && s.count(x) && s.count(y)))
				{
					ans = w;
					break;
				}
				q.pop();
			}
			ans = max(ans, (*s.rbegin() + *++s.rbegin()) % m);
			cout << ans << '\n';
		}
	}
	return 0;
}
```
