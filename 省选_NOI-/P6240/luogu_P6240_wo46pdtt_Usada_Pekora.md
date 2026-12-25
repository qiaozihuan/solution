由于两个背包合并实际上是单调序列做 Max-Add Convolution，复杂度一般是 $O(v^2)$，虽然也有 $O(v^{\frac{3}{2}})$ 的做法，但我们把区间的背包询问出来然后单点查的计划肯定是泡汤了。

枚举左端点，然后一直往右做背包不行，但是从一个点向两头分别扩展背包，然后询问跨越这个点的背包的单点值，这是可行的。

自然地，考虑分治，每次从终点开始往两头做背包，处理 $l'\in [l,mid],r'\in(mid,r]$ 的询问，复杂度 $O(nv\log n+q(v+\log n))$。

这个东西实际上支持做满足以下性质的问题：满足从一个点开始往两头扩展，以及支持查询分开来的两部分合起来的贡献。

由于和猫树很像所以很多人叫他猫树分治，其实我感觉猫树才是从这个里面来的，和点分治网格图分治本质相同。

代码如下，写的和大家不太一样。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mkp make_pair
typedef long long ll;
typedef unsigned long long ull;
using namespace std;
template<typename T> inline bool chkmin(T &x, const T &y) {
	return (y < x) && (x = y, true);
}
template<typename T> inline bool chkmax(T &x, const T &y) {
	return (x < y) && (x = y, true);
}
constexpr int N = 4e4 + 5, Q = 2e5 + 5;
int n, q, h[N], w[N], f[N][201], ans[Q];
vector<tuple<int, int, int>> qry[N];
inline void solve(int l, int r) {
	if (l == r) {
		for (auto [x, t, id] : qry[r]) {
			if (x == l)
				ans[id] = t >= h[x] ? w[x] : 0;
		}	
		return;
	}
	int mid = (l + r) >> 1;
	memset(f[mid], 0, sizeof f[mid]), memset(f[mid + 1], 0, sizeof f[mid + 1]);
	f[mid][h[mid]] = w[mid], f[mid + 1][h[mid + 1]] = w[mid + 1];
	for (int i = mid - 1; i >= l; i--) {
		memcpy(f[i], f[i + 1], 201 * sizeof(int));
		for (int j = h[i]; j <= 200; j++)
			chkmax(f[i][j], f[i + 1][j - h[i]] + w[i]);
	}
	for (int i = mid + 2; i <= r; i++) {
		memcpy(f[i], f[i - 1], 201 * sizeof(int));
		for (int j = h[i]; j <= 200; j++)
			chkmax(f[i][j], f[i - 1][j - h[i]] + w[i]);
	}
	for (int i = l; i <= r; i++) 
		for (int j = 1; j <= 200; j++)
			chkmax(f[i][j], f[i][j - 1]);
	for (int i = mid + 1; i <= r; i++) {
		for (auto [j, t, id] : qry[i]) {
			if (j >= l && j <= mid) {
				for (int k = 0; k <= t; k++)
					chkmax(ans[id], f[i][k] + f[j][t - k]);
			}
		}
	}
	solve(l, mid), solve(mid + 1, r);
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
		cin >> h[i];
	for (int i = 1; i <= n; i++)
		cin >> w[i];
	for (int i = 1; i <= q; i++) {
		int l, r, t;
		cin >> l >> r >> t;
		qry[r].pb(l, t, i);
	}
	solve(1, n);
	for (int i = 1; i <= q; i++)
		cout << ans[i] << '\n';
	return 0;
}
```
