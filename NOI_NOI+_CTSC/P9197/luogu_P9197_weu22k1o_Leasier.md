感觉我一直不是很会这种排列计数的题啊 /oh

------------

**连续段 dp 的套路。**

考虑把原问题转化为 $(i, a_i)$ 所画出的折线图长度之和 $\leq l$。

从横坐标的角度不便讨论，不妨考虑讨论纵坐标上每段的贡献。

**注意到从 $v + 1 \to v$ 时对应所有折线段的贡献只跟下顶点在 $y = v$ 及其上方的连续折线段个数及其是否作为开头 / 结尾段有关。**

考虑对**连续段信息** dp。首先对 $a$ 排序，设 $dp_{i, j, k, l = 0/1/2}$ 表示考虑到 $y = a_i$ 及其上方的所有折线段，顶点在 $y = a_i$ 下方的连续段条数为  $j$，当前讨论到的所有折线段的贡献之和为 $k$，作为开头 / 结尾段的点已被确定了 $l$ 个。

转移时需要讨论以下三种情况以及其涉及边界的情况：

- 开一个不在端点处的新连续段。
- 延续此前的某个连续段。
- 合并此前的某两个连续段。

具体转移方式请自行推导或参考代码。

时间复杂度为 $O(n^2l)$。

代码：
```cpp
#include <iostream>
#include <algorithm>

using namespace std;

const int mod = 1e9 + 7;
int a[107], dp[1007][107][1007][3];

int main(){
	int n, l, ans = 0;
	cin >> n >> l;
	for (int i = 1; i <= n; i++){
		cin >> a[i];
	}
	sort(a + 1, a + n + 1);
	dp[n][1][0][0] = dp[n][1][0][2] = 1;
	dp[n][1][0][1] = 2;
	for (int i = n - 1; i >= 1; i--){
		int t = n - i;
		for (int j = 1; j <= t; j++){
			for (int k = 0; k <= l; k++){
				for (int x = 2; x >= 0; x--){
					int k_ = k + (a[i + 1] - a[i]) * (j * 2 - x);
					if (k_ > l) break;
					dp[i][j + 1][k_][x] = (dp[i][j + 1][k_][x] + 1ll * dp[i + 1][j][k][x] * (j - x + 1) % mod) % mod;
					if (x < 2) dp[i][j + 1][k_][x + 1] = (dp[i][j + 1][k_][x + 1] + dp[i + 1][j][k][x] * (2 - x) % mod) % mod;
					dp[i][j][k_][x] = (dp[i][j][k_][x] + 1ll * dp[i + 1][j][k][x] * (j * 2 - x) % mod) % mod;
					dp[i][j][k_][x + 1] = (dp[i][j][k_][x + 1] + 1ll * dp[i + 1][j][k][x] * (2 - x) % mod) % mod;
					if (j > 1) dp[i][j - 1][k_][x] = (dp[i][j - 1][k_][x] + 1ll * dp[i + 1][j][k][x] * (j - 1) % mod) % mod;
				}
			}
		}
	}
	for (int i = 0; i <= l; i++){
		ans = (ans + dp[1][1][i][2]) % mod;
	}
	cout << ans;
	return 0;
}
```
