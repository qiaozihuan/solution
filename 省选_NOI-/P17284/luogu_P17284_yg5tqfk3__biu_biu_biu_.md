题意很清楚，不赘述。

我们容易发现以下性质：

- 若 $p_i = 1$，则 $p_{i-1},p_{i+1}\le 1$；
- 若 $p_i>1$，则 $p_{i-1}=p_{i+1}=0$；
- 若 $p_i=p_{i-1}=1$，则 $\sum\limits_{1\le x\le i} p_x=i$；

故考虑 $f_{i,j,0/1/2}$ 表示生成后的序列 $p$ 前 $i$ 项的和为 $j$，且 $p_i=0$ 或 $p_i=1$ 或 $p_i\ge 2$ 时的前 $i$ 项的答案。

则有转移 $f_{i,j,0}=\sum f_{i-1,j,k}$，$f_{i,j,1}=(f_{i-1,j-1,0}+[j>1]f_{i-1,j-1,1})\times x_i$，$f_{i,j,2}=\sum\limits_{2\le l\le j}f_{i-1,j-l,0}\times x_i^{l}$。

时间复杂度 $O(n^3)$，考虑优化。

这个显然是不能前缀和优化的，但是对于 $i$ 一定，$j\to j+1$，发现累计的答案 $ans'\to ans\times x_i+f_{i-1,j-1,0}\times x_i^{2}$，记录一下答案即可，时间复杂度 $O(n^2)$。

:::info[代码]

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 8000 + 5; 
const int mod = 1e9 + 7;
typedef long long ll;
ll qpow(ll x, ll y) {
	ll res = 1;
	while (y) {
		if (y & 1) res = (res * x) % mod;
		x = (x * x) % mod;
		y >>= 1;
	}
	return res;
}
ll a[N], n, dp[2][N][3];
int main() {
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	dp[0][0][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= n; j++) {
			dp[i & 1][j][0] = dp[i & 1][j][1] = dp[i & 1][j][2] = 0;
			dp[i & 1][j][0] = (dp[(i - 1) & 1][j][0] + dp[(i - 1) & 1][j][1] + dp[(i - 1) & 1][j][2]) % mod;
			if (j > 0) {
				dp[i & 1][j][1] = dp[(i - 1) & 1][j - 1][0] * a[i] % mod;
				if (i == j) {
					dp[i & 1][j][1] = (dp[i & 1][j][1] + dp[(i - 1) & 1][j - 1][1] * a[i]) % mod;
				}
			}
			if (j > 1) {
				dp[i & 1][j][2] = (dp[i & 1][j - 1][2] * a[i] % mod + dp[(i - 1) & 1][j - 2][0] * qpow(a[i], 2) % mod) % mod;
			}
		}
	}
	cout << (dp[n & 1][n][0] + dp[n & 1][n][1] + dp[n & 1][n][2]) % mod << '\n';
	return 0;
}
```



:::
