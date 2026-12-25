## [P10432](https://www.luogu.com.cn/problem/P10432)

~~首先认真读题，注意每个点都先有了一个未使用的连接设施。（本人太蠢了没看到懵了好久）~~

其实操作按不按顺序意思都一样。

我们思考有什么连接的方法。如果没有向上的提的操作，那么就是一个类似于最小生成树 (/?) 的东西，按顺序决策连边就行。

但是如果你提上去了，这时候就没有一定的决策顺序了，于是我们不得不发现一些性质。

>  注意到，当我们将一个点提上去以后，这个点就不会多建连接设施了。

如果将 $x$ 提上去到 $H_y+1$ 的高度并且向 $y$ 连边时，若 $C_y \le C_x$，那连 $x$ 非免费连接设施的点一定连 $y$ 非免费连接设施更优。否则，将 $y$ 连 $x$ 一定不差，至于已经连 $y$ 非免费设施的点，那也连 $x$ 非免费设施更好。

因此在同一个高度下新建连接设施的点一定是原本在这个高度下新建连接设施代价最小的。

这启发我们扫描高度进行 dp，但我们如何决定在哪个点为根呢？

> 一定在深度最小的点中新建免费设施最小的点为根。

因为你可以建免费设施，所以如果这个点还要提到根上面，不如直接让根连接这个点的免费连接设施，其他情况照样不影响，这样一定不劣。

但是 $H$ 值域是 $10^9$ 的，我们于是想到离散化。

考虑最极端情况，我们直接每个点只是疯狂地往上提，直到蹭到免费设施在连边，对涉及到的高度离散化就行了。

于是，设 $dp[i][j][k]$ 表示当前在 $i$ 高度，这层高度有 $j$ 个接口，推到 $i+1$ 高度的点有 $k$ 个。

1. 这一层多一个接口：

   $dp[i][j][k] + mnc[i] \to dp[i][j+1][k]$

2. 往上走一格：

   $dp[i][j][k] + K \times k \times (tmh[i+1]-tmh[i]) \to dp[i+1][j][max(k+cnt[i+1]-j,0)]$

$mnc[i]$ 表示原始在这一高度的点的最小增加接口的代价，$cnt[i]$ 表示原始在这一高度的点的数量，$tmh[i]$ 是个人离散化习惯（虽然好像这是没有必要的，因为当到一个有跨度的位置时是一定不会再向上提的，直接让上面那个点连这个点的免费接口就好了）。

复杂度 $O(n^3)$。

注意：有些值算的可能很大（？可能是我上面离散化那个操作太傻了），写的时候小心一点。

#### 代码：

```c++
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 310;
const ll lnf = 1e15;
int n;
int h[N];
int tmpx[N], cntx, cnt[N];
ll K, mnc[N], c[N];
ll dp[N * 2][N][N];
unordered_set<ll> use;
int main() {
	cin >> n >> K;
	for (int i = 1; i <= n; i++) {
		cin >> h[i] >> c[i];
		tmpx[i] = h[i];
		while (use.find(tmpx[i]) != use.end()) tmpx[i]++;
		use.insert(tmpx[i]);
	}
	sort(tmpx + 1, tmpx + 1 + n);
	tmpx[cntx = n + 1] = tmpx[n] + 1;
	for (int i = 1; i <= cntx; i++) mnc[i] = 1e9;
	for (int i = 1; i <= n; i++) {
		h[i] = lower_bound(tmpx + 1, tmpx + 1 + cntx, h[i]) - tmpx;
		mnc[h[i]] = min(mnc[h[i]], c[i]);
		cnt[h[i]]++;
	}
	memset(dp, 0x3f, sizeof(dp));
	dp[1][1][cnt[1] - 1] = 0;
	for (int i = 1; i < cntx; i++) {
		for (int j = 1; j <= n; j++) {
			for (int k = 0; k <= n; k++) {
				dp[i][j][k] = min(dp[i][j][k], lnf);
				dp[i][j + 1][k] = min(dp[i][j + 1][k], dp[i][j][k] + mnc[i]);
				int l = max(0, cnt[i + 1] + k - j);
				if ((__int128_t)K * k * (tmpx[i + 1] - tmpx[i]) < lnf) {
					dp[i + 1][j][l] =
						min(dp[i + 1][j][l], dp[i][j][k] + K * k * (tmpx[i + 1] - tmpx[i]));
				}
			}
		}
	}
	ll ans = 1e18;
	for (int i = 0; i <= n; i++) ans = min(ans, dp[cntx][i][0]);
	cout << ans << '\n';
	return 0;
}
```
