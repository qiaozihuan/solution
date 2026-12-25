一道不算很难的贪心

# Thoughts：

首先题目对房间和订单的顺序没有要求，所以先排序。

由于房间和订单之间存在单射关系，

所以这里的 $ p_i $ 和 $ d_i $ 的值的绝对大小并不重要，只需要关注相对大小关系即可。

对于同一个房间，$ c_i $ 和 $ p_i $ 一定，肯定 $ v_i $ 越大越好。

所以考虑对订单按租金降序排序，

这样枚举到每一个订单时，无论匹配哪一个房间对于这个房间而言都是最优的。

故此时只需匹配一个满足条件的，维护费用尽量小的房间即可。

这里用 **multiset** 维护房间，以容量为第一关键字，维护费用为第二关键字升序排序。

用 **multiset** 是为了方便删除已经匹配的房间。

最后用一个优先队列存储每一条订单的收益，去除前 $ o $ 大相加即可。

注意每一单的收益一定非负，故需要特判。

# Analyses：

> - 总时间复杂度 $ \Theta (N \log{N M}) $。
> - 总空间复杂度 $ \Theta (N + M) $ 

# Code：

```cpp
/* reference : @ZLOJ.huhangqi */
/* construct : JUL 28'25 */
#include	<algorithm>
#include	<iostream>
#include	<vector>
#include	<queue>
#include	<set>
#define		int		long long
using namespace std;
using pii = pair<int,int>;
constexpr int maxn = 5e5+4;

int n, m, o;
pii a[maxn];
multiset<pii> st;
priority_queue<int> ans;

signed main (void)
{
	cin >> n >> m >> o;
	for (int c, p, i = 1; i <= n; i++)
	{
		cin >> c >> p;
		st.emplace(p, c);
	}
	for (int i = 1; i <= m; i++)
		cin >> a[i].first >> a[i].second;
	sort (a + 1, a + m + 1, greater<pii>());
	for (int i = 1; i <= m; i++)
	{
		auto it = st.lower_bound(pii (a[i].second, 0));
		if (it != st.end() && a[i].first > it->second)
		{
			ans.emplace(a[i].first - it->second);
			st.erase(it);
		}
	}
	int sum = 0;
	while (o-- && !ans.empty())
	{
		sum += ans.top();
		ans.pop();
	}
	cout << sum << endl;
	return 0;
}
```
