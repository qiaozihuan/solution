显然要把 $x$ 和 $y$ 的贡献分开考虑，以 $x$ 为例，那么对于一条路径，只有横着走的部分会产生贡献，也就是说对于两个点，它们的贡献就是它们之间跨越列的次数最少的路径所跨越的次数。

在两个相邻的竖直的极长连续段之间连边，由于原图和其补图都是四连通的，意味着一定没有环，那么把图建出来就是一棵树，一对点的贡献就是它们所在段在树上的距离，计算每条横向边被经过的次数，即 $\text{siz}(n-\text{siz})$ 之和即可。

容易发现行与列的贡献是独立的，分 $x,y$ 两次计算即可。

这个题为什么 `gp_hash_table` 这么慢啊，`unordered_map` 反而能过。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5 + 5;
int n, x[N], y[N], s[N]; ll ans;
unordered_map<ll, int> mp;
vector<pair<int, int> > G[N];
#define to(x, y) ll(x) * INT_MAX + y
void dfs(int u, int fa) {
	s[u] = 1;
	for (auto [v, w] : G[u]) if (v != fa) dfs(v, u), s[u] += s[v], ans += -w & (ll)s[v] * (n - s[v]);
}
void solve() {
	for (int i = 1; i <= n; i++) mp[to(x[i], y[i])] = i;
	for (int i = 1, j; i <= n; i++) {
		if (j = mp[to(x[i] + 1, y[i])]) G[i].emplace_back(j, 0), G[j].emplace_back(i, 0);
		if ((j = mp[to(x[i], y[i] + 1)]) && (!mp[to(x[i] - 1, y[i])] || !mp[to(x[i] - 1, y[i] + 1)])) G[i].emplace_back(j, 1), G[j].emplace_back(i, 1);
	}
	dfs(1, 0), mp.clear();
	for (int i = 1; i <= n; i++) G[i].clear();
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> x[i] >> y[i];
	solve(); for (int i = 1; i <= n; i++) swap(x[i], y[i]); solve();
	cout << ans % 1000000000;
}
```
