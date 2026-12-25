## Solution
观察题目，$K$ 的取值显然具有单调性，容易想到二分。

考虑设计判断函数。有一种显然的贪心思路：对于前几个洒水器，我们希望它们第一个不能覆盖到的花越往右越好。但是有一种额外的情况，即两个洒水器组合在一起，左边的朝右，右边的朝左，这种情况我们单独考虑。

设计 $\operatorname{dp}$ 状态 $f_{i,0/1}$ 表示对于前 $i$ 个洒水器，第 $i$ 个洒水器朝左或朝右时，第一个未被覆盖到的花的位置。可以二分出某个位置以后第一个未被覆盖到的花的位置。具体可见代码。

方案是好构造的。开一个前驱数组存储一个位置是从哪里转移过来的即可。

时间复杂度 $O(n\log^2n)$。
## Code
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 100005;
int n,m,s[N],f[N],dp[N][2],nxt[N];
pair<int,int>pre[N][2];
bool check(int k)
{
	dp[0][0] = dp[0][1] = 1;
	for (int i = 1; i <= n; i++)
	{
		dp[i][0] = dp[i][1] = 0;
		if (f[dp[i-1][0]] >= s[i]-k) dp[i][0] = nxt[i],pre[i][0] = {i-1,0};
		if (i > 1)
		{
			if (s[i-1] > s[i]-k)
			{
				if (f[dp[i-2][0]] >= s[i]-k)
					dp[i][0] = upper_bound(f+1,f+m+1,s[i-1]+k)-f,pre[i][0] = {i-2,0};
				else if (f[dp[i-2][1]] >= s[i]-k)
					dp[i][0] = upper_bound(f+1,f+m+1,s[i-1]+k)-f,pre[i][0] = {i-2,1};
			}
			else
			{
				if (f[dp[i-1][1]] >= s[i]-k && nxt[i] > dp[i][0])
					dp[i][0] = nxt[i],pre[i][0] = {i-1,1};
			}
		}
		if (f[dp[i-1][0]] >= s[i]) dp[i][1] = upper_bound(f+1,f+m+1,s[i]+k)-f,pre[i][1] = {i-1,0};
		else if (f[dp[i-1][1]] >= s[i]) dp[i][1] = upper_bound(f+1,f+m+1,s[i]+k)-f,pre[i][1] = {i-1,1};
	}
	if (dp[n][0] == m+1 || dp[n][1] == m+1) return 1;
	return 0;
}
signed main()
{
	ios_base::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++)
		cin >> s[i];
	for (int i = 1; i <= m; i++)
		cin >> f[i];
	f[m+1] = 1599999999;
	for (int i = 1; i <= n; i++)
		nxt[i] = upper_bound(f+1,f+m+1,s[i])-f;
	int l = 0,r = max(s[n],f[m]);
	while (l < r)
	{
		int mid = (l+r)/2;
		if (check(mid)) r = mid;
		else l = mid+1;
	}
	bool t = check(l);
	if (!t)
	{
		cout << -1;
		return 0;
	}
	pair<int,int>k;
	if (dp[n][0] == m+1) k = {n,0};
	else k = {n,1};
	stack<char>ans;
	cout << l << '\n';
	for (; k.first; k = pre[k.first][k.second])
	{
		if (pre[k.first][k.second].first == k.first-2) ans.push('L'),ans.push('R');
		else if (k.second == 0) ans.push('L');
		else ans.push('R');
	}
	while (!ans.empty()) cout << ans.top(),ans.pop();
	return 0;
}
```
