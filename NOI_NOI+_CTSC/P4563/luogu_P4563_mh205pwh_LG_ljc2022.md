## 题目大意

有一条 $\tt{n}$ 个点的折线段，每在一个右边的点上设置守卫可以向左边比它低的点进行监视，求监视所有区间 $[l, r]$ 所需的最小守卫数量的异或和。

关键点：**只能监视所有他能看得到的横坐标不超过他所在位置的亭子。** 

## 解题思路

~~题目废话真多~~

首先第一步读懂题目，本人理解能力很菜，直到 MikeZ 把图画出来才搞懂

画出九条可怜的登山图，很容易发现从右向左枚举更容易计算，因为所有的保镖都只能往左边看。很显然最右边的 $\tt{r}$ 号点必须放置一个，因为最右边的点没有更右边的进行监视。

这样一来，思路就打开了。把这个监视站能监视的所有点在手画的图上标记出来，很容易发现原本未监视的点被分成了几段区间。并且**区间之间互不干扰**

$\tt{Q}$：为什么分出来的区间一定互不干扰，即右边的区间不可能监视左边的区间？

$\tt{A}$：不难发现分隔两段区间的都是比两段区间内所有的点更高的点，即两段区间位于“山谷”当中。设分隔区间中最高的山峰为 $mount1$，左边区间最高峰为 $mount2$，若可以监视，则 $h[mount1] < h[mount2]$，那么监视到 $mount1$ 的监视站必然会监视到 $mount2$，此亭必定会被标记不位于剩下的区间中，因此矛盾，区间之间不会干扰。

一眼区间 $\tt{DP}$。设 $dp[l, r]$ 表示区间 $l, r$ 雇佣人数的最小值。初始化 $dp[i][i] = 1$，从右向左枚举节点，每一次判断最远能监视到的亭子。判断时比较斜率即可。斜率公式：

$$k = \frac{h[a] - h[c]}{a - c}$$

设最远为 $\tt{point}$，那么该点右边可能位于“山谷”中，所以转移时加上 $dp[point + 1][j]$，左侧必定位于“山谷”中，则应决策在该山上设置监视站或是在左边设置监视站，取其中代价小的即可。

转移方程：$dp[i][j] = dp[point + 1][j] + min(dp[i][point - 1], dp[i][point])$

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, mount[50005], dp[5005][5005], ans, point;
bool check_func_k(int a, int b, int c)
{
	double tx = (mount[a] - mount[c]) * 1.0 / (a - c), ty = (mount[b] - mount[c]) * 1.0 / (b - c);
	return tx < ty ? true : false;
}
int main()
{
	
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%d", &mount[i]);
	for (int j = 1; j <= n; j++)
	{
		dp[j][j] = 1;
		ans ^= dp[j][j];
		point = -1e8;
		for (int i = j - 1; i >= 1; i--) //从右向左枚举	
		{
			if (point == -1e8) point = i;
			if (check_func_k(i, point, j) == true) point = i; //更新更远的点
			dp[i][j] = dp[point + 1][j] + min(dp[i][point - 1], dp[i][point]);
			ans ^= dp[i][j];
		}
	}
	printf("%d", ans);
	
	return 0;
}
``````
