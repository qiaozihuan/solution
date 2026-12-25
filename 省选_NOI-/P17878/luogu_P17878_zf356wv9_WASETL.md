可以二分答案。是否存在一种分割方案，使得中位数大于 $mid$，可以转化为是否存在一种方案，使得权值不小于 $mid$ 的块数严格大于权值小于 $mid$ 的块数。所以我们设一个子树的得分为子树内已经划分好的权值不小于 $mid$
的块数减权值小于 $mid$ 的块数，其中子树的根节点 $u$ 所在的块未闭合。

可以把 $u$ 子树内的分割方案按照不包括 $u$ 所在块的块数的奇偶性分类。对于同一奇偶性的方案，得分都是奇数或偶数，即差至少为 $2$。而 $u$ 所在的块的权值再大，都只能使一个块的得分由 $-1$ 变为 $+1$。所以我们只需要保留 $u$ 子树得分最大的方案，得分相同则保留 $u$ 所在块权值最大的方案。可以树形 dp，记录每个子树的得分和未闭合的块的权值。转移时，对于 $u$ 的每一个儿子 $v$，分讨 $(u, v)$ 是否断开进行转移。最后需要使根节点上面未闭合的块强制闭合，再计算答案看得分是否为正数。时间复杂度为 $O(n \log V)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 7;
typedef long long ll;
int c, T, head[N], ver[N << 1], nxt[N << 1], tot, n;
ll w[N], mid;
pair<int, ll> f[N][2];
void add(int u, int v) {
	ver[++ tot] = v, nxt[tot] = head[u], head[u] = tot;
	ver[++ tot] = u, nxt[tot] = head[v], head[v] = tot;
}
void chk(pair<int, ll> &pa, pair<int, ll> pb) {
	if(pa.first < pb.first) pa = pb;
	else if(pa.first == pb.first) pa.second = max(pa.second, pb.second);
}
void dfs(int u, int fa) {
	pair<int, ll> s[2], t[2];
	s[0] = {0, w[u]};
	s[1] = {-1e9, 0};
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(v == fa) continue;
		dfs(v, u);
		t[0] = s[0], t[1] = s[1];
		s[0] = s[1] = {-1e9, 0};
		for(int p = 0; p < 2; p ++)
			for(int q = 0; q < 2; q ++) {
				chk(s[p], {t[p ^ q].first + f[v][q].first, t[p ^ q].second + f[v][q].second});
				chk(s[p], {t[p ^ q ^ 1].first + f[v][q].first + (f[v][q].second >= mid ? 1 : -1)
					, t[p ^ q ^ 1].second});
			}
	}
	f[u][0] = s[0], f[u][1] = s[1];
}
bool check() {
	dfs(1, 0);
	return f[1][0].first + (f[1][0].second >= mid ? 1 : -1) > 0;
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> c >> T;
	while(T --) {
		for(int i = 1; i <= n; i ++) head[i] = 0;
		tot = 1;
		cin >> n;
		for(int i = 1; i <= n; i ++) cin >> w[i];
		for(int i = 1; i < n; i ++) {
			int u, v; cin >> u >> v;
			add(u, v);
		}
		ll l = -1e18, r = 1e18;
		while(l < r) {
			mid = l + r + 1>> 1;
			if(check()) l = mid;
			else r = mid - 1;
		}
		cout << l << '\n';
	}
	return 0;
}
```
:::
