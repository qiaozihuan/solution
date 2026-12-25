这是一道二分加贪心的题目。

我们先二分最少需要多少天能吃完，然后我们思考怎么去检查答案。

使用贪心的策略，先考虑挑剔的人。一个挑剔的人我们再肯定想让他吃尽可能贵的食物，这样剩下的美味程度低的菜价格也会低。然后我们就可以让贫穷的人去吃剩下的菜，穷人吃完之后剩下的菜我们让既不贫穷也不挑剔的人吃，最后再判断是否吃完这些菜即可。

然后其实并不需要用数据结构，直接排序即可。下面是代码，复杂度 $O(n \log n \log m)$，需要开 O2。

```cpp
#include <bits/stdc++.h>

#define ll long long
#define lll __int128

using namespace std;

namespace FastRead
{
	void read() {}

	template<typename T1, typename ...T2>
	void read(T1 &n, T2 &...m)
	{
		T1 op = 1;
		char c;
		while (isdigit(c = getchar()) == false)
			if (c == '-')
				op = -1;
		n = c ^ 48;
		while (isdigit(c = getchar()))
			n = (n << 1) + (n << 3) + (c ^ 48);
		n *= op;
		read(m...);
	}
}

using FastRead::read;

namespace Solve
{
	const int MaxN = 5e4, MaxM = 2e5;
	
	ll a[MaxN + 10], b[MaxN + 10], n, m, p, q;
	
	bool cmp(ll a, ll b)
	{
		return a > b;
	}
	
	struct Dish
	{
		ll d, p;
	} d[MaxM + 10];
	
	bool cmp1(Dish a, Dish b)
	{
		if (a.d != b.d)
			return a.d > b.d;
		else
			return a.p > b.p;
	}
	
	bool cmp2(Dish a, Dish b)
	{
		if (a.p != b.p)
			return a.p < b.p;
		else
			return a.d < b.d;
	}
	
	bool chk(ll day)
	{
		sort(d + 1, d + m + 1, cmp1);
		ll k = 0;
		for (ll i = 1; i <= p && k < m; ++i)
		{
			for (ll j = 1; j <= day && k < m; ++j)
			{
				if (d[k + 1].d >= a[i] && k < m)
					++k;
				else
					break;
			}
		}
		sort(d + k + 1, d + m + 1, cmp2);
		for (ll i = 1; i <= q && k < m; ++i)
		{
			for (ll j = 1; j <= day && k < m; ++j)
			{
				if (d[k + 1].p <= b[i] && k < m)
					++k;
				else
					break;
			}
		}
		return (m - k) <= (n - p - q) * day;
	}
	
	void Sol()
	{
		read(n, m, p, q);
		for (ll i = 1; i <= m; ++i)
			read(d[i].d, d[i].p);
		for (ll i = 1; i <= p; ++i)
			read(a[i]);
		for (ll i = 1; i <= q; ++i)
			read(b[i]);
		sort(a + 1, a + p + 1, cmp);
		sort(b + 1, b + q + 1);
		ll l = 1, r = m, ans = -1;
		while (l <= r)
		{
			ll mid = (l + r) >> 1;
			if (chk(mid))
				ans = mid, r = mid - 1;
			else
				l = mid + 1;
		}
		printf("%lld\n", ans);
	}
}

using Solve::Sol;

int main()
{
	Sol();
	return 0;
}


```
