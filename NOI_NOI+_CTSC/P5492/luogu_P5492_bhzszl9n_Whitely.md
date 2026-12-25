看到数据范围想到状态压缩，用一个二进制数表示一个点集 $S$。

独立集的所有子集均为独立集，可以在 $T\in S$ 且 $|T|=|S|-1$ 的基础上尝试加入一个点进行转移。

而题目又要求最大，即那么：
1. $T$ 中取的也要是最大独立集；
2. $T$ 在尝试加入一个点后大小为 $S$ 中最大独立集大小。

对应有两个想法：
1. 记 $f_S$ 为只在 $S$ 中进行题目的过程，可以取到 $S$ 中最大独立集的概率；
2. 还要记录每个点集的最大独立集大小来判断是否可以从某个子集转移，记为 $sz_S$。

接下来考虑转移，对于 $S$，枚举一个点 $u\in S$，把 $u$ 及与其连边的所有点从 $S$ 中删除，设这个集合为 $T$，至此 $S$ 中最大独立集便可从 $T$ 中最大独立集加上点 $u$ 转移来，于是对于所有这样得出的 $T$：
1. $sz_u=\max_{T}\{sz_T+1\}$；
2. $f_u=\frac{\sum_{T}{\left([sz_T=sz_S-1]\cdot f_T\right)}}{|S|}$。

最终答案为 $f_{\{1,2,\dots n\}}$，复杂度为 $O(2^nn)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 21, P = 998244353;
vector<int> g[N];
ll f[1 << N]; int sz[1 << N];
ll qpow(ll x, int y) {
	ll res = 1;
	while (y) {
		if (y & 1) res *= x, res %= P;
		x *= x, x %= P, y >>= 1;
	}
	return res;
}
inline int inv(int x) { return qpow(x, P - 2); }
ll Inv[N];
signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int n, m; cin >> n >> m;
	for (int i = 1; i <= n; ++i) g[i].push_back(i);
	while (m--) {
		int u, v; cin >> u >> v;
		g[u].push_back(v), g[v].push_back(u);
	}
	f[0] = 1, sz[0] = 0;
	for (int i = 1; i <= n; ++i) Inv[i] = inv(i);
	for (int S = 1; S < (1 << n); ++S) {
		vector<int> V;
		int popcnt = 0;
		for (int i = 0; i < n; ++i) {
			if ((S >> i) & 1) V.push_back(i + 1), ++popcnt;
		}
		int invS = Inv[popcnt];
		for (int u : V) {
			int T = S;
			for (int v : g[u]) T &= (((1 << n) - 1) ^ (1 << v - 1));
			sz[S] = max(sz[S], sz[T] + 1);
		}
		for (int u : V) {
			int T = S;
			for (int v : g[u]) T &= (((1 << n) - 1) ^ (1 << v - 1));
			f[S] += (sz[T] == sz[S] - 1) * f[T] % P; f[S] %= P;
		}
		f[S] *= invS; f[S] %= P;
	}
	cout << f[(1 << n) - 1] << '\n';
	return 0;
}
```
