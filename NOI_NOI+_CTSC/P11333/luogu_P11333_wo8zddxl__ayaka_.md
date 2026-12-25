### 思路

首先不难发现 DP 式。

$$ f_i=\min_{j=1}^{i-1} [f_j+(n-j)\times \max_{k=j+1}^i T_k]$$

然后发现这个 $j\times \max_{k=j+1}^i T_k$ 难以维护。不过注意到如果对于一个区间 $[l,r]$ 其最大值为 $T_p$，$T_p > T_{r+1}$，那把 $T_{r+1}$ 并入区间肯定是不明智的。具体读者可以自行思考。于是做一个前缀最大值数组 $a$，DP 式变为这样：

$$ f_i=\min_{j=1}^{i-1} [f_j+(n-j)\times a_j]$$

然后这就是显然的斜率优化 DP。套模板即可。如果不会斜率优化 DP 我推荐一下自己的[专栏](https://www.luogu.com.cn/article/w5pv3njr)。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n, a[2000005], dp[2000005], que[2000005], hd = 1, tl = 1;
int x(int h) {
	return h;
}
int y(int h) {
	return dp[h];
}
int q(int l, int r) {
	return (y(l) - y(r)) / (x(l) - x(r));
}
signed main() {
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		a[i] = max(a[i], a[i - 1]);
	}
	for (int i = 1; i <= n; i++) {
		while (tl - hd >= 1 && q(que[hd], que[hd + 1]) < a[i]) hd++;
		dp[i] = dp[que[hd]] + (n - que[hd]) * a[i];
		while (tl - hd >= 1 && q(que[tl], que[tl - 1]) >= q(que[tl], i)) tl--;
		que[++tl] = i;

	}
	cout << dp[n];
	return 0;
}
```
