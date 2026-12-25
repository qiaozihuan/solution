考虑怎么用最少的次数将 $s$ 变为 $t$，一次交换可以消除两个不同的位置，设不同位置数为 $x$，那么操作次数为 $\dfrac{x}{2}$。

于是问题变为求一个长为 $n$ 的极长 $1$ 段长度严格递增、$1$ 的个数与 $a$ 相同的序列 $t$，最小化 $a$ 与 $t$ 不同的位置数。

设 $dp_{i,j,k,0/1}$ 表示考虑前 $i$ 位，放了 $j$ 个 $1$，最后一个极长 $1$ 段长为 $k$，$i$ 放 $0/1$ 的极长 $1$ 段长度严格递增的序列与 $a$ 不同的位置数最小值。

那么设 $s_i$ 表示 $a$ 的前 $i$ 位中 $1$ 的个数：

$dp_{i,j,k,0}=\min(dp_{i-1,j,k,0},dp_{i-1,j,k,1})+[a_i=1]$

$dp_{i,j,k,1}=s_i-s_{i-k}+\min_{l=0}^{k-1}dp_{i-k,j-k,l}$

于是维护 $dp$ 数组前缀 $\min$ 为 $f_{i,j}$，第三维滚动一下就可以做到 $O(n^3)$ 时间，$O(n^2)$ 空间。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
string a;
int n, ans = 1e9, s[805], dp[805][805][2], f[805][805];
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> a, n = a.size(), a = ' ' + a, memset(dp, 0x3f, sizeof(dp)), memset(f, 0x3f, sizeof(f)), dp[0][0][0] = f[0][0] = 0;
	for(int i = 1; i <= n; i++)
		s[i] = s[i - 1] + a[i] - '0';
	for(int k = 0; k <= s[n]; k++) {
		for(int i = 1; i <= n; i++)
			for(int j = 0; j <= s[n]; j++) {
				dp[i][j][0] = min(dp[i - 1][j][0], dp[i - 1][j][1]) + a[i] - '0';
				if(k && k <= min(i, j))
					dp[i][j][1] = f[i - k][j - k] + k - s[i] + s[i - k];
			}
		for(int i = 1; i <= n; i++)
			for(int j = 0; j <= s[n]; j++)
				f[i][j] = min(f[i][j], dp[i][j][0]);
		ans = min({ans, dp[n][s[n]][0], dp[n][s[n]][1]});
	}
	cout << ans / 2;
	return 0;
}
```
