这不是一眼题吗。

发现状态量很少只有 $nmc$ 量级（$c$ 是最多连跳次数），直接记忆化搜索，每次如果还能跳跃就转移到跳跃后的位置，再加上不跳的自由下落或平地走一步的转移（取决于列是否为 $1$），直接做即可。

写一遍样例过不去。

哦原来起点是 $(0, 1)$ 啊。

哦原来行和列是反着输入的啊。

哦原来下落过程包含最高点啊。

哦原来 $n_{max}$ 是 $10^5$ 啊。

哦原来你最开始有 $1$ 连跳次数和 $1$ 高度不用额外买啊。

```cpp
#include <iostream>
#include <cstring>
#define int long long
using namespace std;
int n, m, c1, c2;
int a[50][100030];
bool vis[30][100010][10];
int dp[30][100010][10];
int dfs(int r, int c, int cc, int mxc, int ht) {
	if(r > n) return 0;
	else if(a[c][r] == -1) return -0x3f3f3f3f3f3f3f3fll;
	else if(vis[c][r][cc]) return dp[c][r][cc];
	int res1, res2;
	res1 = res2 = -0x3f3f3f3f3f3f3f3fll;
	if(c == 1) cc = 0;
	if(cc < mxc) {
		bool f = 0; int s = 0;
		for(int i = 1; i < ht; i++) {
			if(a[c + i][r + i] == -1) f = 1;
			else s += a[c + i][r + i];
		}
		if(!f) res1 = s + dfs(r + ht, c + ht, cc + 1, mxc, ht);
	}
	if(c == 1) res2 = dfs(r + 1, c, 0, mxc, ht);
	else res2 = dfs(r + 1, c - 1, cc, mxc, ht);
	vis[c][r][cc] = 1;
	return dp[c][r][cc] = max(res1, res2) + a[c][r];
}
signed main() {
	cin >> n >> m >> c1 >> c2;
	for(int i = 1; i <= m; i++)
		for(int j = 1; j <= n; j++)
			cin >> a[i][j];
	int ans = -0x3f3f3f3f3f3f3f3fll, ac, ah; ac = ah = -1;
	for(int mxc = 1; mxc <= 5; mxc++) {
		for(int ht = 1; ht * mxc < m; ht++) {
			memset(vis, 0, sizeof(vis));
			int res = dfs(0, 1, 0, mxc, ht) - c1 * (ht - 1) - c2 * (mxc - 1);
			if(ans < res) ans = res, ac = mxc, ah = ht;
		}
	}
	if(ans < 0) cout << "mission failed";
	else cout << ans << ' ' << ac << ' ' << ah;
	return 0;
}
```

/shit
