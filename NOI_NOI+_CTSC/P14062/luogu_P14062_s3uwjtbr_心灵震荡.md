一个排列有序的充要条件：**对于每个 $i\in [1,n]$，把 $\le i$ 的数变成 $0$，把 $>i$ 的数变成 $1$，序列都是有序的**。

于是我们可以把序列转 01，对每个 01 序列需要的排序次数取最大值。

转 01 带来的好处是，距离最大的逆序对只有唯一一个。对于 01 序列，每次操作要么让它不变，要么交换最大间隔逆序对。因此，我们可以每次找到最大间隔逆序对，然后删掉它。假设最后一次删掉的是 $(i,j)$，那么其一定在第 $j−i$ 级排序后有序。

至于找到最大间隔逆序对，相当于每次从左往右找第一个 $1$，从右往左找第一个 $0$。若当前 01 序列中有 $i$ 个 $0$，找到位置 $\le i$ 的最靠右的 $1$ 和位置 $>i$ 的最靠左的 $0$，最后一步交换的一定是这两个位置，于是这个 01 序列会在【这两位置之差】次排序后有序。直接用 set 一类的数据结构维护，时间复杂度 $O(n \log n)$，无法通过本题。

考虑查询 $\le i$ 的最靠右的 $1$ 位置。可以放到平面上做，转化为若干个点 $(j, p_j)$，对 $1, 2, \cdots, n$ 查询 $j \ge i, p_j < i$ 的最大的 $j$。容易发现对于 $i \le j_1 < j_2$，若 $p_{j_1} < p_{j_2}$，则 $j_2$ 一定劣。所以倒着对下标扫描线，动态维护 $p_j$ 递增的单调栈即可。

另一种情况类似。

时间复杂度 $O(\sum n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 4e6 + 5;

int n, p[N], g[N], ans, x[N], y[N], stk[N], top, pos;

void solve()
{
	cin >> n; ans = 0;
	for(int i = 1; i <= n; i++)
		cin >> p[i], g[p[i]] = i;
	top = pos = 0;
	for(int i = n; i >= 1; i--)
	{
		while(top && p[i] < p[stk[top]]) top--;
		pos = min(pos, top);
		stk[++top] = i;
		while(pos < top && p[stk[pos + 1]] < i) pos++;
		y[i] = stk[pos];
	}
	top = pos = 0;
	for(int i = 1; i <= n; i++)
	{
		while(top && i > p[stk[top]]) top--;
		pos = min(pos, top);
		while(pos < top && p[stk[pos + 1]] >= i) pos++;
		x[i] = stk[pos];
		while(top && p[i] > p[stk[top]]) top--;
		stk[++top] = i;
		pos = min(pos, top);
	}
	
	for(int i = n; i >= 1; i--)
	{
		if(!x[i] || !y[i]) continue;
		ans = max(ans, n - (y[i] - x[i]));
	}
	cout << ans << '\n';
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
