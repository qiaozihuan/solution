。。。怎么想到呢？

首先，考虑一个弱化版的问题：
> 假设去掉需要打卡的限制，如何最快到达

哎呀，这也太弱化了吧，我们显然直接一直走正向通道即可。

考虑一下这个反向通道有什么用：

我们可以走打卡点时，不走 `打卡点 -> 正向通道`，而是走一个环去正向通道。

考虑这个反向通道的性质，容易发现，他一定是一段区间走反向通道。

:::info[例子]
![](https://cdn.luogu.com.cn/upload/image_hosting/8yydydx2.webp)

这里紫色是走反向通道的环，为 $[1,4]$。
:::

以及这个反向区间是可以相交的。

:::info[例子]
![](https://cdn.luogu.com.cn/upload/image_hosting/5iz93wtb.webp)

这里紫方框和橙方框都是一段环。
:::

考虑这个反向通道会带来什么贡献、有什么代价：

:::info[贡献]
对于走反向通道的一段区间 $[l,r]$：

1. 能够在 $l$ 处打卡，且从反向通道来到正向通道
2. 能够在 $r$ 处打卡，且正向通道从来到反向通道
3. 对于 $l < i < r$，可以走 `反向通道 -> 打卡点 -> 反向通道` 进行打卡
:::

:::info[代价]
对于走反向通道的一段区间 $[l,r]$：

1. 花费 $D_i + V_i$，且从反向通道来到正向通道
2. 花费 $U_i + E_i$，且正向通道从来到反向通道
3. 对于 $l < i < r$，如果走 `反向通道 -> 打卡点 -> 反向通道` 进行打卡，花费 $D_i + E_i$。
4. 对于每个 $l < i \le r$，花费 $T$ 以走 $i + 1 \to i$ 的反向通道
5. 对于每个 $l \le i < r$，花费 $T$ 以走 $i \to i + 1$ 的正向通道
:::

接下来正式考虑原问题。

首先，由于我们必须走正向通道，因此我们必然有 $(N + 1) \times T$ 的初始贡献，并且每次都走到正向通道站台上。

首先我们对于每个打卡点考虑：

1. 由正向通道到
2. 与反向通道有关

但是你会发现：直接考虑区间没有前途，枚举区间必须 $O(n^2)$，但剩下的显然无法 $O(1)$ 做。

因此我们对端点考虑。

但是，你就无法确保区间闭合，因此你还记录当前有几个区间未闭合即可。

:::success[代码]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 3e3 + 33;
const ll INF = 1e14;

int n, t;
int u[MAXN], v[MAXN], d[MAXN], e[MAXN];

ll dp[MAXN][MAXN];

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> t;
	for(int i = 1; i <= n; i++) {
		dp[0][i] = INF;
	}
	for(int i = 1; i <= n; i++) {
		cin >> u[i] >> v[i] >> d[i] >> e[i];
		for(int j = 0; j <= n; j++) { // 正向通道 -> 打卡点 -> 正向通道
			dp[i][j] = dp[i - 1][j] + u[i] + v[i];
		}
		for(int j = 1; j <= n; j++) { // 在反向通道区间内：反向通道 -> 打卡点 -> 反向通道
			dp[i][j] = min(dp[i - 1][j] + d[i] + e[i], dp[i][j]);
		}
		for(int j = 1; j <= n; j++) { // 为反向通道左端点 l：反向通道 -> 打卡点 -> 正向通道
			dp[i][j] = min(dp[i - 1][j - 1] + d[i] + v[i], dp[i][j]);
		}
		for(int j = n - 1; ~j; j--) { // 为反向通道右端点 r：正向通道 -> 打卡点 -> 反向通道
			dp[i][j] = min(dp[i - 1][j + 1] + u[i] + e[i], dp[i][j]);
		}
		for(int j = 1; j <= n; j++) { // 当前点可以为多个反向通道的左端点 l
			dp[i][j] = min(dp[i][j - 1] + d[i] + v[i], dp[i][j]);
		}
		for(int j = n - 1; ~j; j--) { // 当前点可以为多个反向通道的右端点 r
			dp[i][j] = min(dp[i][j + 1] + u[i] + e[i], dp[i][j]);
		}
		for(int j = 0; j <= n; j++) { // 反向通道的环的额外贡献
			dp[i][j] += 2 * j * t;
		}
	}
	cout << dp[n][0] + 1LL * (n + 1) * t;
	return 0;
}
```
:::
