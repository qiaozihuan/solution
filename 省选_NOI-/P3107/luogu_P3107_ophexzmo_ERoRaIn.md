提供一下复杂度 $O(n^2)$ 的记搜解法。

思路是容斥，每个数字大于等于一半的方案数 减去 只由两个数字组成并且长度为偶数的方案数。

直接数位 dp 的话第二部分空间是 $O(n^3)$ 的，记录两个数字的出现次数。

这道题其实可以加强到 $3000$，这样的话就寄了。

有一个 trick：记一个数字，出现第一个 $+1$，出现第二个 $-1$ ，最后等于 $0$ 就行。

这样一看第一部分也可以这么写，于是一个 dfs 就行了。

写法上，记搜比递推更容易理解，~~理论上~~ 转移数量也更少，没有任何卡常跑到了最优解第 5 。

具体见代码： 

```cpp
#include<cstdio>
#include<cstring>
#include<algorithm>
#define int long long
using namespace std;

const int MAXN = 25;

int L, R;
int dp[MAXN][MAXN << 1][2][2];

int a[MAXN];
inline int dfs(int len, int cnt, int num1, int num2, bool ld, bool lim) {
	if (!len) return (cnt == MAXN);
	if (~dp[len][cnt][ld][lim]) return dp[len][cnt][ld][lim];
	int mx = lim ? a[len] : 9, t, res = 0;
	for (int i = 0; i <= mx; ++ i) {
		if (num2 != -1 && (!ld || i != 0) && i != num1 && i != num2)
			continue;
		if (i == 0 && ld) res += dfs(len - 1, cnt, num1, num2, ld, lim && (i == mx));
		else res += dfs(len - 1, cnt - 2 * (i == num1) + 1, num1, num2, 0, lim && (i == mx));
	}
	return (dp[len][cnt][ld][lim] = res); 
}
inline int Solve(int x) {
	int len = 0, ans = 0;
	while (x) a[++ len] = x % 10, x /= 10;
	for (int i = 0; i <= 9; ++ i) {
		memset(dp, -1, sizeof(dp));
		for (int j = 0; j <= len; ++ j)
			ans += dfs(len, MAXN + j, i, -1, 1, 1);
	}
	for (int i = 0; i < 9; ++ i)
		for (int j = i + 1; j <= 9; ++ j) {
			memset(dp, -1, sizeof(dp));
			ans -= dfs(len, MAXN, i, j, 1, 1);
		}
	return ans;
}

signed main()
{
	scanf ("%lld%lld", &L, &R);
	printf ("%lld\n", Solve(R) - Solve(L - 1));
	return 0;
}
```
