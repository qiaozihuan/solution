原来我卡了一个下午原因是没开那个见祖宗了。

对于该题，我们可以使用 dij 与 dp 结合的方式来完成。

我们用 $mn_i$ 来表示走过 $i$ 距离的最少花费，那我们就可以通过 dij 求出 $mn_i$。

我们用 $dp_i$ 来表示确定目标位置在 $[1,i]$ 中的哪一个的最少花费，那我们就有转移方程：

$$dp_i=\min(dp_i,\max(dp_j,dp_{i-j})+mn_j)$$

原理很简单，就是走过 $j$ 距离后确定目标位置在哪一侧然后类似于递归调用 $dp$ 值即可。

记得初始化为 $10^{18}$。

```c++
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 11000;
int c, t, n, m, a[N], b[N], vis[N];
ll mn[N];
ll dp[N];//dp[i]表示找出[1,i]目标位置的最小花费
struct node {
	int u;
	ll dis;
	bool operator < (const node& cmp) const {
		return dis > cmp.dis;
	}
};
bool check(int k) {
	return k >= 0 && k <= 2000;
}
inline int read() {
	int x = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9') {
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9') {
		x = x * 10 + ch - '0';
		ch = getchar();
	}
	return x;
}
signed main() {
	c = read(), t = read();
	while (t--) {
		n = read(), m = read();
		for (int i = 1; i <= m; i++) {
			a[i] = read();
		}
		for (int i = 1; i <= m; i++) {
			b[i] = read();
		}
		for (int i = 1; i <= 2000; i++) mn[i] = 1e18, vis[i] = 0;
		priority_queue<node> q;
		for (int i = 1; i <= m; i++) {
			q.push({a[i], b[i]});
		}
		while (!q.empty()) {
			node f = q.top();
			q.pop();
			if (vis[f.u]) continue;
			vis[f.u] = 1;
			mn[f.u] = f.dis;
			for (int i = 1; i <= m; i++) {
				int now1 = f.u + a[i], now2 = f.u - a[i];
				if (check(now1)) {
					if (mn[now1] > f.dis + b[i]) {
						mn[now1] = f.dis + b[i];
						q.push({now1, f.dis + b[i]});
					}
				}
				if (check(now2)) {
					if (mn[now2] > f.dis + b[i]) {
						mn[now2] = f.dis + b[i];
						q.push({now2, f.dis + b[i]});
					}
				}
			}
		}
		for (int i = 1; i <= n; i++) dp[i] = 1e18;
		dp[1] = 0;
		for (int i = 2; i <= n; i++) {
			for (int j = 1; j <= min(i - 1, 2000); j++) {
				dp[i] = min(dp[i], max(dp[j], dp[i - j]) + mn[j]);
			}
		}
		if (dp[n] != 1e18) printf("%lld\n", dp[n]);
		else printf("-1\n");
	}
	return 0;
}
```
