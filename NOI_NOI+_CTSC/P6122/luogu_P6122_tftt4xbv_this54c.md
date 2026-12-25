~~话说这是我第一道秒的紫贪心欸。~~

一篇不需要模拟费用流的题解（思路不是从模费上想）。

## Part I

首先一眼丁真一个贪心，每次基于上一次的答案，对于新加入的点找到**距离当前点最近的还有食物的点**作为去的点，计算增量。

不过这个贪心一眼假完了，因为如下例子。

![](https://cdn.luogu.com.cn/upload/image_hosting/pysgdxi5.png)

其中，右下角的小标识为食物数量，即 $c_i$。如果我们的前两只鼹鼠的分别在点 $1$ 与 $3$ 醒来，那么他们将分别前往 $2$ 与 $5$。不难发现，此时如果交换终点，那么答案会更优。

为什么呢？我们观察上面的例子，发现交换后等价于节省了路径交的两倍。即，如果存在两条相交且相交处方向相反，那么交换路径的非交部分，就能省掉交的大小的两倍。同时，我们发现一条路径可以与不止一条路径省下交。又因为省下的大小与交的大小成正比，所以我们可以将一个交的贡献放到每一条边上计算。即，当这条边存在反向路径时，正向走这条边的代价为 $1-2=-1$。同时，我们走完一条边时，需要更新新增加的正向路径的贡献并删去消耗的反向路径的贡献。

由于这是一颗完全二叉树，节点深度不大于 $\log n$，直接暴力跳父亲节点进行模拟和维护即可。时间复杂度 $O(m\log n)$。

## Part II

现在考虑证明。

不难发现，上述的过程与多源多汇费用流的 SSP 增广等价。因此，上述方法求出的答案就是最小费用最大流的答案，得证（有点太草率了）。

最后附上极其好些的代码。

```cpp
#include <bits/stdc++.h>
#define N 200010
#define ls x << 1
#define rs x << 1 | 1
using namespace std;
int val[N];
pair<int, int> dp[N];
int n, m, x;
int c[N], lg[N];
inline int e(const bool& op, const int& x) { return (op ? val[x] > 0:val[x] < 0) ? -1 : 1; }
inline const pair<int, int> operator+(const pair<int, int>& x, const int& y) { return { x.first + y,x.second }; }
inline void upda(const int& x)
{
	dp[x] = min(dp[ls] + e(1, ls), dp[rs] + e(1, rs));
	if (c[x] > 0) dp[x] = min(dp[x], { 0,x });
}
long long ans = 0;
int main()
{
	cin >> n >> m;
	lg[0] = -1;
	for (int i = 1; i <= n; i++) cin >> c[i], lg[i] = lg[i >> 1] + 1;
	for (int i = n + 1; i < N; i++) dp[i] = dp[i] = { 1e9,0 };
	for (int i = n; i; i--) upda(i);
	while (m--)
	{
		cin >> x;
		int p = x, alr = 0;
		pair<int, int> res = dp[x];
		while (p != 1)
		{
			alr += e(0, p);
			if (c[p >> 1]) res = min(res, { alr,p >> 1 });
			res = min(res, dp[p ^ 1] + e(1, p ^ 1) + alr);
			p >>= 1;
		}
		ans += res.first;
		int y = res.second;
		assert(c[y]);
		c[y]--;
		while (x) upda(x), val[x]++, x >>= 1;
		while (y) upda(y), val[y]--, y >>= 1;
		cout << ans << ' ';
	}
	return 0;
}
```
