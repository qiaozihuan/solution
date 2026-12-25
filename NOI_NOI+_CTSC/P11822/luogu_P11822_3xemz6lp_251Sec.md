我们有显然的分段策略，就是结尾一个元素单独成段，接下来倒序遍历，一旦和大于上一段的和就开一个新段。

注意到如下事实：如果两次询问开了同一个段 $[l,r]$，那么 $[1,l-1]$ 的决策是一样的，可以记忆化。

实际上，我们可以说明，记忆化之后，状态数是 $O(n \sqrt n)$ 的：因为 $r-l \le \sqrt n$ 的状态只有 $O(n\sqrt n)$ 个，而 $r-l > \sqrt n$ 的状态，因为我们访问的总长度只有 $n^2$，因此这样的状态数也是 $O(n\sqrt n)$ 的。

我们找一个新段的时间复杂度是 $O(\log n)$ 的，因为要二分。总复杂度 $O(n \sqrt n \log n)$。

下面是一些卡常小技巧：首先不要用哈希表记忆化，而是只记忆化 $r-l \le \sqrt n$ 的状态，显然剩下的状态不记忆化复杂度也是对的，哈希表的常数过于大了。另外二分的上界不要设成 $n$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int B = 200;
int n;
ll a[100005];
int GetPre(int i, ll w) {
	int p = lower_bound(a, a + i + 1, a[i] - w) - a - 1;
	return p;
}
struct Node {
	ll ans, cnt;
};
Node f[100005][B + 5];
int g[100005], gC;
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%lld", a + i), a[i] += a[i - 1];
	memset(f, -1, sizeof(f));
	for (int i = 1; i <= n; i++) {
		int j = i;
		gC = 0;
		g[++gC] = j;
		ll las = 0, cnt = 0, ans = 0;
		while (j >= 0) {
			int k = GetPre(j, las);
			g[++gC] = k;
			if (j - k <= 200) {
				auto w = f[j][j - k];
				if (w.ans >= 0) {
					cnt = w.cnt, ans = w.ans;
					break;
				}
			}
			if (k >= 0) las = a[j] - a[k];
			j = k;
		}
		reverse(g + 1, g + gC + 1);
		for (int j = 2; j <= gC; j++) {
			if (g[j] - g[j - 1] <= B) f[g[j]][g[j] - g[j - 1]] = { ans, cnt };
			ans += (g[j] + 1) * ++cnt;
		}
		printf("%lld ", ans);
	}
	return 0;
}
```
