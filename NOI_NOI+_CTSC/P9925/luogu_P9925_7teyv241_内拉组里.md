有点像 [P11232 [CSP-S 2024] 超速检测](https://www.luogu.com.cn/problem/P11232) 的加强版。

# Thoughts：

首先所有线段按右端点升序排序，这个很显然的贪心。

赛时我的第一想法就是把原来一条一条线段加入改成两条两条加入，然后直接贪心就行了。

样例都过了，但是大样例都没过。当时没看出来这个策略哪里有 bug。

赛后想出了第二种策略：先按 **P11232** 的想法一条一条加入，算出最大不相交线段集 $ \mathbb{S} $，显然 $ u $ 最多有 $ \lvert \mathbb{S} \rvert $ 个。

此时只需要从 $ \mathbb{S} $ 中随意取出一条线段作为另外 $ \lvert \mathbb{S} \rvert - 1 $ 条线段 $ u $ 所对应的 $ v $，这样的答案是确定的，为 $ \lvert \mathbb{S} \rvert - 1 $。

由于 $ u $ 最多有 $ \lvert \mathbb{S} \rvert $ 个，故不可能存在 $ ans \gt \lvert \mathbb{S} \rvert $，需要考虑的就是是否存在 $ ans = \lvert \mathbb{S} \rvert $。

这就要回到前一种策略。

显然这里所有 $ v $ 都是不同的，并且必须且只能和与之对应的 $ u $ 相交。

:::info[简要证明一下]

:::

由于这里的 $ \lvert \mathbb{S} \rvert $ 并不唯一，并且 $ u $ 和 $ v $ 的限制并不对称，故不能事先确定 $ u $ 的集合，需要两个一起考虑决策。

整理一下限制条件。

对于 $ v $，
$$
\begin{cases}
	v_i \cap u_{i - 1} = \varnothing \\ 
    v_i \cap u_{i + 1} = \varnothing 
\end{cases}
$$
对于 $ u $，
$$
\begin{cases}
	u_i \cap u_{i - 1} = \varnothing \\ 
	u_i \cap v_{i - 1} = \varnothing \\ 
    u_i \cap u_{i + 1} = \varnothing \\ 
    u_i \cap v_{i + 1} = \varnothing 
\end{cases}
$$
由于线段都已排过序，实际上只需要考虑左侧的限制，剩下的交给下一次决策。

也就是说，可以整理成这三条限制。
$$
\begin{cases}
	v_i \cap u_{i - 1} = \varnothing \\ 
	u_i \cap u_{i - 1} = \varnothing \\ 
	u_i \cap v_{i - 1} = \varnothing 
\end{cases}
$$
显然 $ u $ 的限制比 $ v $ 多，并且包含了所有 $ v $ 的限制。也就是说，所有的 $ u $ 都可以作为对应的 $ v $，但反过来不行。

所以要优先决策 $ u $，对于不满足 $ u $  条件的，再考虑能否作为 $ v $ 加入。

这里优先决策 $ u $ 不代表 $ u $ 一定先于 $ v $ 被确定，因为 $ v $ 的限制条件更松，所以可能先选择 $ v $ 再选择 $ u $。

# Analyses：

> 总时间复杂度 $ \Theta (N \log{N}) $。
>
> 总空间复杂度 $ \Theta (N) $。

:::success[Code]

```cpp
/* reference : @Luogu.90693 */
/* construct : NOV 10-12'26 */
#include	<algorithm>
#include	<iostream>
#include	<vector>
#include	<tuple>
using namespace std;
using pii = pair<int,int>;
using t3i = tuple<int,int,int>;
constexpr int maxn = 5e5+4;

int n;
t3i a[maxn];
pii sg[maxn];

signed main (void)
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	// freopen ("zap.in", "r", stdin);
	// freopen ("zap.out", "w", stdout);
	cin >> n;
	for (int i = 1; i <= n; i++)
	{
		auto &[l, r] = sg[i];
		cin >> l >> r;
		a[i] = tie (r, l, i);
	}
	sort (a + 1, a + n + 1);
	int now = 0;
	vector<int> ans1;
	for (int i = 1; i <= n; i++)
	{
		auto [r, l, id] = a[i];
		if (now <= l)
		{
			ans1.emplace_back(id);
			now = r;
		}
	}
	int nowu = 0;
	int nowv = 0;
	vector<pii> ans2;
	for (int pre = 0, u = 0, v = 0, i = 1; i <= n; i++)
	{
		auto [r, l, id] = a[i];
		if (nowu > l)
			pre = id;
		else
		{
			if (!u && nowv <= l)		// choosing u
				u = id;
			else if (!v)				// choosing v
				v = id;
			if (u && v)
			{
				nowu = sg[u].second;
				nowv = sg[v].second;
				ans2.emplace_back(u, v);
				u = v = 0;
			}
		}
	}
	if (!ans2.back().second)
		ans2.pop_back();
	// cout << ans1.size() << ' ' << ans2.size() << endl;
	if (ans1.size() - 1 < ans2.size())
	{
		cout << ans2.size() << endl;
		for (auto [u, v] : ans2)
			cout << u << ' ' << v << endl;
	}
	else
	{
		cout << ans1.size() - 1 << endl;
		for (int i = 1; i < ans1.size(); i++)
			cout << ans1[i] << ' ' << ans1[0] << endl;
	}
	return 0;
}

/*
4
1 10
5 15
12 18
16 25

ans : 2
*/
```

:::
