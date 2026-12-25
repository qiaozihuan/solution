难度远没有紫，自认为只有青。

# Thoughts：

**Hint**：二分答案

考虑二分最终留下的贵族舞蹈技巧 $ mid $。

对于一个确定的队列，可以将所有人的舞蹈技巧重新定义为 $ [D_i \ge mid] $。

即：所有 $ D_i \ge mid $ 的贵族舞蹈技巧为 $ 1 $，所有 $ D_i \lt mid $ 的为 $ 0 $。

那么最终留下的贵族舞蹈技巧必须为 $ 1 $。

显然对于一个确定的 $ mid $，不是所有贵族都可以定义为 $ 1 $，但是操作流程是固定的。

具体来说，这里将操作过程中从队列中弹出三人再压入一人的过程视为将这三人合并为一个人。

那么对于每一个人，其包含的所有人中至少需要 $ f_i $ 人最初就被定义为 $ 1 $，才能使该人在当下被定义为 $ 1 $。

对于这里的**至少**一词，不难想到贪心。

也就是说要尽可能构造形如 $ 110 $ 的三个人将其合并，合并后的 $ f_i $ 就是这类两个 $ 1 $ 的 $ f_j $ 之和。

最后的合法性 **check** 只需将合并完最后一个人的 $ f_i $ 和排列顺序自由的 $ N - M $ 位贵族的 $ D_i \ge X $ 的数量比较即可。

# Analyses：

> 总时间复杂度 $ \Theta (N \log{N}) $。
>
> 总空间复杂度 $ \Theta (N) $。

:::success[Code]

```cpp
/* construct : AUG 11-12'26 */
#include	<algorithm>
#include	<iostream>
#include	<vector>
#include	<queue>
using namespace std;
constexpr int maxn = 1e5+4;

namespace pts8
{
	int a[maxn];
	int d[maxn];
	int n, m, ans;
	
	void dfs (int dep)
	{
		if (dep > n - m)
		{
			queue<int> q;
			for (int i = 1; i <= n; i++)
				q.emplace(a[i]);
			while (q.size() > 1)
			{
				int a = q.front(); q.pop();
				int b = q.front(); q.pop();
				int c = q.front(); q.pop();
				q.emplace(a ^ b ^ c ^ max ({a, b, c}) ^ min ({a, b, c}));
			}
			ans = max (ans, q.front());
			return ;
		}
		for (int i = 1; i <= n; i++) if (!a[i])
		{
			a[i] = d[dep];
			dfs (dep + 1);
			a[i] = 0;
		}
	}
	
	signed main (void)
	{
		cin >> n >> m;
		for (int d, p, i = 1; i <= m; i++)
		{
			cin >> d >> p;
			a[p] = d;
		}
		for (int i = 1; i <= n - m; i++)
			cin >> d[i];
		dfs (1);
		cout << ans << endl;
		return 0;
	}
}

namespace pts100
{
	int n, m;
	int a[maxn];
	vector<int> rem;
	
	inline int check (int mid)
	{
		queue<int> q;
		for (int i = 1; i <= n; i++)
		{
			if (!a[i])
				q.emplace(1);
			else if (a[i] >= mid)
				q.emplace(0);
			else
				q.emplace(maxn);
		}
		while (q.size() > 1)
		{
			int a = q.front(); q.pop();
			int b = q.front(); q.pop();
			int c = q.front(); q.pop();
			q.emplace(a + b + c - max ({a, b, c}));
		}
		return q.front() <= rem.end() - lower_bound (rem.begin(), rem.end(), mid);
	}
	
	signed main (void)
	{
		cin >> n >> m;
		for (int d, p, i = 1; i <= m; i++)
		{
			cin >> d >> p;
			a[p] = d;
		}
		for (int d, i = m; i < n; i++)
		{
			cin >> d;
			rem.emplace_back(d);
		}
		sort (rem.begin(), rem.end());
		int l = 1;
		int r = max (*max_element (a + 1, a + n + 1), rem.back());
		while (l <= r)
		{
			int mid = (l + r) >> 1;
			if (check (mid))
				l = mid + 1;
			else
				r = mid - 1;
		}
		cout << l - 1 << endl;
		return 0;
	}
}

signed main (void)
{
	return pts100::main ();
}
```

:::
