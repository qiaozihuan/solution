经典技巧。

枚举矩形是 $O(n^4)$ 的，但是一种比较好的枚举方法是 $O(n^3)$，我们可以枚举矩形的两行，然后枚举列。

对于本题，我们需要拼接两个矩形，枚举矩形需要记录的信息是两列一行，所以我们枚举两列然后枚举行记录信心，最后统计答案的时候枚举所有两个矩形可以相交的位置。

时间复杂度 $O(n^3)$。然后本题有点卡空间，可以只开一个数组记录上半矩形的信息，那么下半矩形的信息就可以现算现用了。

```cpp
#include <bits/stdc++.h>
#define N 310
using namespace std;
int n;
char mp[N][N];
int pre[N][N];
int mx1[N][N][N];
signed main()
{
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> mp[i] + 1;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++)
			if (mp[i][j] == '*')
				pre[i][j] = 1;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++)
			pre[i][j] += pre[i][j - 1];
	for (int l = 1; l <= n; l++)
		for (int r = l + 1; r <= n; r++)
		{
			int lst = -1;
			for (int i = 1; i <= n; i++)
			{
				if (~lst && !(pre[i][r] - pre[i][l - 1])) mx1[i][l][r] = (i - lst - 1) * (r - l - 1);
				if (lst == -1 && !(pre[i][r] - pre[i][l - 1])) lst = i;
				if (mp[i][r] == '*' || mp[i][l] == '*') lst = -1;
			}
		}
	for (int i = 1; i <= n; i++)
		for (int l = n; l; l--)
			for (int r = l + 1; r <= n; r++)
				mx1[i][l][r] = max({ mx1[i][l][r], mx1[i][l + 1][r], mx1[i][l][r - 1] });
	long long ans = 0;
	for (int l = 1; l <= n; l++)
		for (int r = l + 1; r <= n; r++)
		{
			int lst = -1;
			for (int i = n; i; i--)
			{
				if (~lst && !(pre[i][r] - pre[i][l - 1])) ans = max(ans, (long long)(mx1[i][l][r]) * (lst - i - 1) * (r - l - 1));
				if (lst == -1 && !(pre[i][r] - pre[i][l - 1])) lst = i;
				if (mp[i][r] == '*' || mp[i][l] == '*') lst = -1;
			}
		}
	if (ans) cout << ans;
	else puts("-1");
	return 0;
}
```
