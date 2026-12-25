如果 $X$ 很小的话，我们完全可以定义 $dp_{pos,sum}$ 表示到第 $pos$ 位的当前数组模 $X$ 的值为 $sum$ 的数字个数，朴素地数位 dp 即可。但是 $X\le 10^{11}$。

考虑根号分治。发现当 $X$ 很大的时候暴力是极快的。于是我们 $L=10^5$ 左右。如果 $X\ge L$ 直接暴力，否则 $X\le 10^5$，数位 dp 可以做了。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 5;
int a[15], cnt, chu;
bool vis[15];
int dp[15][N]; // pos sum 
int dfs(int pos, int sum, bool limit, bool f1) {
	if(pos == 0) return sum == 0;
	if(!limit and !f1 and ~dp[pos][sum]) return dp[pos][sum];
	int up = (limit ? a[pos] : 9), ans = 0;
	for(int i = 0;i <= up; ++i)
		if(vis[i] or (i == 0 and f1))
		ans += dfs(pos - 1, (sum * 10 + i) % chu, limit and i == up, f1 and i == 0);
	if(!limit and !f1) dp[pos][sum] = ans;
	return ans;
}
int solve(int x) {	
	memset(dp, -1, sizeof dp);
	cnt = 0;
	while(x) a[++cnt] = x % 10, x /= 10;
	return dfs(cnt, 0, 1, 1); 
}
int l, r;
string s; int ans;
signed main() {
	cin >> chu >> l >> r;
	cin >> s;
	for(int i = 0;i < s.size(); ++i) vis[s[i] - '0'] = 1;
	if(chu <= 1e5) return printf("%lld", solve(r) - solve(l - 1)), 0;
	for(int i = chu;i <= r;i += chu) {
		if(i < l) continue ;
		int cnt = i; bool f = 1;
		while(cnt) {
			f &= vis[cnt % 10];
			cnt /= 10;
		}
		ans += f;
	}
	cout << ans;
	return 0;	
}
/* 根号分治
对于 x >= 10^5 直接暴力找然后判断
否则 x 已经非常小了，直接 dp 即可 
*/ 
```
