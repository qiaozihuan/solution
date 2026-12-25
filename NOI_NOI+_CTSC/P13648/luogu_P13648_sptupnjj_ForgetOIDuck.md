### 题意

给定一张 $n$ 个点的 DAG。求 $k$ 的最小值，使得所有选 $k$ 个点的点集中都至少存在一对点可达。

### 思路

先做传递闭包，问题转化为求一个 $k-1$ 的最大值使得存在一个大小为 $k-1$ 的点集两两不可达。

这不是独立集吗？你被吓哭了于是准备润。突然发现这个 DAG 是个偏序集！问题转化成求偏序集的最长反链。

于是根据 Dilworth 定理，最长反链 $=$ 最小链覆盖 $=n~-$ 二分图的最大匹配。

具体地，我们将每个点拆成入点和出点，原图中的边 $(u,v)$ 对应二分图中从 $u$ 的出点到 $v$ 的入点的边，然后求最大匹配。

这个为什么是对的呢？我们想着将一堆点通过尽量多的合并缩成尽量少的链，一个匹配就对应着一次合并。

那么每个点作为出点和入点被匹配至多各一次，也就是说这个点只会在一条链上出现。最大合并次数就是这个二分图的最大匹配。

被合并一次就少一个点，所以链的个数 $=n~-$ 合并次数。

时间复杂度 $O(n^3)$。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef int ll;
ll n, x[502], y[502], s[502], mc[502], ans;
bitset<502> w[502], st;
bool fd(ll x) {
	for (ll y = 1; y <= n; y ++ ) {
		if (! w[x][y]) continue;
		if (! st[y]) {
			st[y] = 1;
			if ((! mc[y]) || fd(mc[y])) return mc[y] = x, 1;
		}
	}
	return 0;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for (ll i = 1; i <= n; i ++ ) cin >> x[i] >> y[i] >> s[i];
	for (ll i = 1; i <= n; i ++ ) for (ll j = 1; j <= n; j ++ )
		if (i != j && y[i] < y[j] && max(abs(x[i] - x[j]), abs(y[i] - y[j])) <= max(s[i], s[j])) w[i][j] = 1;
	for (ll k = 1; k <= n; k ++ ) for (ll i = 1; i <= n; i ++ ) for (ll j = 1; j <= n; j ++ ) w[i][j] = w[i][j] | (w[i][k] & w[k][j]);
	for (ll i = 1; i <= n; i ++ ) st = 0, ans += fd(i);
	cout << (ans ? n - ans + 1 : -1);
}
```
