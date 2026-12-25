由于我们要恰好选择 $l$ 重量的物品，所以我们考虑先将所有物品都选择，然后逐渐向 $l$ 靠近，有点模拟退火的那种感觉。

然后如果总量 $>l$，那就少选一些重量为正的，因为要选择的物品个数尽可能多，所以我们先少选那些最重的。

如果总量 $<l$ 同理。最后我们就能将总量控制在 $[l-m,l+m]$ 的范围之内。

因为如果我们超出了这个范围，在保证有解的情况下，一定还能继续删除一个重量的绝对值 $\le m$ 的物品。

然后我们考虑将一些物品删除，再加入一些物品，使得总重量动态平衡至 $l$。由于每个物品的操作至少会产生 $1$ 的贡献，所以我们至多操作 $m$ 次就可以在保证有解的情况下算出答案。故我们总操作次数不会超过 $m^2$，由于正负都有，所以我们设为 $2\times m^2$。

我们只需要枚举每个物品，然后判断能否加入和删除，如果可以的话就跑一遍完全背包，记得要用二进制优化。

```c++
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1000;
int m;
ll l, a[N], b[N];
ll fu, zheng, cnt;
ll top, dp[N*N];//dp[i]表示和l的差值为i的时候的最大取数目
void solve(ll sum, ll shu, ll x) {//对和的影响、取物品的个数影响、最多用几个
	if (sum > 0) {
		for (int i = 1; x >= 1; x -= i, i <<= 1) {
			int now = min(1ll * i, x);
			for (int j = top; j >= now * sum; j--) {
				dp[j] = max(dp[j], dp[j - now * sum] + shu * now);
			}
		}
	} else {
		for (int i = 1; x >= 1; x -= i, i <<= 1) {
			int now = min(1ll * i, x);
			for (int j = 0; j - now * sum <= top; j++) {
				dp[j] = max(dp[j], dp[j - now * sum] + shu * now);
			}
		}
	}
}
int main() {
	scanf("%d%lld", &m, &l);
	for (int i = 0; i <= 2 * m; i++) {
		scanf("%lld", &a[i]);
		b[i] = a[i];
		if (i < m) fu += a[i] * (i - m);
		else zheng += a[i] * (i - m);
	}
	if (l > zheng || l < fu) {
		printf("impossible");
		return 0;
	}
	ll now = zheng + fu;
	if (now > l) {
		for (int i = 2 * m; i > m; i--) {
			cnt = now - l;
			b[i] -= min(cnt / (i - m), a[i]);
			now -= (a[i] - b[i]) * (i - m);
		}
	} else if (now < l) {
		for (int i = 0; i < m; i++) {
			cnt = l - now;
			b[i] -= min(cnt / (m - i), a[i]);
			now += (a[i] - b[i]) * (m - i);
		}
	} 
	memset(dp, -0x3f, sizeof(dp));
	//sum在[l-m,l+m]里
	top = m * m * 2;
	now = m * m + now - l;
	dp[now] = 0;
	for (int i = 0; i <= 2 * m; i++) {
		dp[now] += b[i];
	} 
	for (int i = 0; i <= 2 * m; i++) {
		if (i == m) continue;
		if (b[i] > 0) {
			solve(-(i - m), -1, min(b[i], top));
		}
		if (b[i] < a[i]) {
			solve(i - m, 1, min(a[i] - b[i], top));
		}
	}
	if (dp[m * m] < 0) printf("impossible");
	else printf("%lld", dp[m * m]);
	return 0;
}
```
