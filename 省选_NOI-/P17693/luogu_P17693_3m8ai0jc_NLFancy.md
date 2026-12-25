牛牛题。

需要数 $a$ 的个数，考虑从前往后一个一个填数。

需要满足的限制是 $x_v\le i$ 或者前缀最大值大于等于 $y_v$。

需要记录的信息只有前缀最大值，设 $dp_{i,j}$ 表示前 $i$ 个位置已经填好了，当前的前缀最大值是 $j$ 的不同情况个数。

每个位置直接算有多少种可以可行方案是不行的，因为限制会把前面的东西数重，考虑反面。

首先，$x_v>i$ 且 $y_v>j$ 的是肯定不能用的，不管怎么样都放不进去，这样的 $v$ 的个数记为 $cnt1$。

考虑什么情况会更新最大值什么情况不会。

如果 $v>j$ 且 $x_v\le i$ 或者 $v>j$ 且 $y_v\le j$ 的时候就会更新最大值，这样的 $v$ 的个数记为 $cnt2$。

如果 $v<j$ 且 $x_v\le i$ 或者 $v<j$ 且 $y_v\le j$ 的时候就不会更新最大值。

上面的部分是 $i-1$ 维上 $dp$ 的一个区间和，而下面的部分的可行方案数是 $(n-i+1)-cnt1-cnt2$。

最后需要的就是快速计算 $cnt1,cnt2$，不难发现对于每个 $v$ 可行的 $j$ 都是一个区间，因此考虑前缀和即可。

时间复杂度和空间复杂度都是 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e3 + 5, mod = 998244353;
int n, x[N], y[N], dp[N][N], cn[N], sm[N], ans;
void solve() {
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> x[i];
	for(int i = 1; i <= n; i++) cin >> y[i];
    memset(dp, 0, sizeof dp);
    for(int i = 0; i <= n; i++) dp[0][i] = 1;
    for(int i = 1; i <= n; i++) {
    	for(int j = 0; j <= n; j++) cn[j] = sm[j] = 0;
    	for(int j = 1; j <= n; j++) {
    		if(x[j] > i) cn[0]++, cn[y[j]]--;
            if(x[j] <= i) sm[0]++, sm[j]--;
            else if(y[j] < j) sm[y[j]]++, sm[j]--;
		}
		for(int j = 1; j <= n; j++) cn[j] += cn[j - 1], sm[j] += sm[j - 1];
		for(int j = i; j <= n; j++) dp[i][j] = (dp[i - 1][j] + mod - dp[i - 1][j - 1]) % mod * max(0ll, n - i + 1 - cn[j] - sm[j]) % mod;
        for(int j = i; j <= n; j++) {
            if(x[j] <= i) dp[i][j] = (dp[i][j] + dp[i - 1][j - 1]) % mod;
            else if(y[j] < j) dp[i][j] = (dp[i][j] + dp[i - 1][j - 1] + mod - dp[i - 1][y[j] - 1]) % mod;
        }
        for(int j = 0; j < i; j++) dp[i][j] = 0;
		for(int j = i; j <= n; j++) dp[i][j] = (dp[i][j] + dp[i][j - 1]) % mod;
    }
    cout << dp[n][n] << "\n";
}
signed main() {
	int T;
	cin >> T;
	while(T--) solve();
	return 0;
}
/*
*/
```
