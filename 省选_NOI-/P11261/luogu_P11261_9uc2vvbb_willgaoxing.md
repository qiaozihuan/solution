来一篇不用笛卡尔树的题解。

集训模拟赛切失败，纪念一下。

### Subtask 1：
暴力枚举 $l,r$，递推区间最小值，答案为 $\max(0,\lceil \frac{p}{r-l+1}\rceil - \min_{i=l}^{r}{h_i}+1)$。

赛时代码：
```cpp showLineNumbers
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
const int maxn = 1e5 + 10;
ll h[maxn];
int main() {
//	freopen("jade.in", "r", stdin);
//	freopen("jade.out", "w", stdout);
	ll n, p;
	cin >> n >> p;
	for (int i = 1; i <= n; i++) cin >> h[i];
	ll ans = 0;
	for (int l = 1; l <= n; l++) {
		ll mn = 1e9;
		for (int r = l; r <= n; r++) {
			mn = min(mn, h[r]);
			ll x = (p + r - l) / (r - l + 1);
			ans += max(0ll, mn - x + 1);
		}
	}
	cout << ans;
	return 0;
}

```

### 正解
对于区间 $[l,r]$，设最小值的**下标**为 $x$。我们分别计算包含 $x$ 和不包含 $x$ 的方案数。

对于不包含的，我们向下递归分治。

对于包含的，$[l,x]$ 有 $L=x-l+1$ 个数，$x,r$ 有 $R=r-x+1$。

假设 $L<R$（不满足交换一下），枚举左边选 $i$ 个数，那么总区间长度的取值范围就是 $[i,i+R-1]$（右边不选到右边全选）。

其贡献是 $\sum_{i=1}^{L}\sum_{j=i}^{i+R-1}{\max(0,h_x-\lceil \frac{p}{j}\rceil+1)}$。

观察一下，我们只用计算 $h_x-\lceil \frac{p}{j}\rceil+1\ge 0$ 的部分。

解得 $j\ge \lceil \frac{p}{h_x+1}\rceil$。

所以后面就变成了 $\displaystyle\sum_{j=\max(i,\lceil \frac{p}{x+1}\rceil)}^{i+R-1}{h_x-\lceil \frac{p}{j}\rceil+1}$，预处理 $\lceil \frac{p}{j}\rceil$ 的前缀和即可。


```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
const int maxn = 1e5 + 10;
ll h[maxn], lg[maxn], st[maxn][20], id[maxn][20];
ll n, p;
ll sum[maxn], ans;
ll calc(int l, int r, ll H) {
	l = max((ll)l, (p + H - 1) / H);
	if (l <= r) return H * (r - l + 1) - (sum[r] - sum[l-1]);
	return 0;
}
int query(int l, int r) {
	int k = lg[r-l+1];
	if (st[l][k] < st[r-(1<<k)+1][k]) return id[l][k];
	return id[r-(1<<k)+1][k];
}
void solve(int l, int r) {
	if (l > r) return;
	int u = query(l, r);
	solve(l, u - 1);
	solve(u + 1, r);
	int L = u - l + 1, R = r - u + 1;
	if (L > R) swap(L, R);
	for (int i = 1; i <= L; i++) ans += calc(i, i + R - 1, h[u] + 1);
}
int main() {
	cin >> n >> p;
	for (int i = 1; i <= n; i++) sum[i] = sum[i-1] + (p + i - 1) / i;
	lg[1] = 0;
	for (int i = 2; i <= n; i++) lg[i] = lg[i>>1] + 1;
	memset(st, 0x3f, sizeof(st));
	for (int i = 1; i <= n; i++) cin >> h[i], st[i][0] = h[i], id[i][0] = i;
	for (int j = 1; j < 20; j++) {
		for (int i = 1; i <= n; i++) {
			if (i + (1 << j) - 1 <= n) {
				st[i][j] = min(st[i][j-1], st[i+(1<<(j-1))][j-1]);
				if (st[i][j-1] < st[i+(1<<(j-1))][j-1]) {
					id[i][j] = id[i][j-1];
				} else id[i][j] = id[i+(1<<(j-1))][j-1];
			}
		}
	}
	solve(1, n);
	cout << ans;
	return 0;
}
```
