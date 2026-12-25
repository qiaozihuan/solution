诈骗题。

询问是无意义的，设同层距离最远的两个节点的距离为 $maxn$。则当询问大于或小于 $maxn$ 时显然都是平凡的。具体地说：

- 小于 $maxn$ 时，显然无解。
- 大于 $maxn$ 时，每层节点的顺序可以随便排，因此答案是每层节点个数的阶乘的乘积。

考虑等于 $maxn$ 时的做法。同样的，我们从小到大枚举深度 $i$，设深度为 $i$ 的点的最近公共祖先为 $u_i$。在从 $i\to i+1$ 时，$u_i\to u_{i+1}$ 的深度必然是单调不降的，因此这里 $u$ 的势能是最大深度。同时，注意到第 $i$ 层中能够转移到第 $i+1$ 层中的点在 $u_i\to u_{i+1}$ 这条路径上一定可以被刻画成一段以 $u_{i+1}$ 结尾的子路径。所以，可以一个指针维护维护这个子路径的顶端，用该指针进行转移。

设有 $cnt$ 个点可以从 $i$ 转移到 $i+1$，第 $i$ 层总共有 $x$ 个点，则显然方案数为 $cnt(x-1)!$。最后一层再乘上深度最大的节点个数的阶乘即可。

时间复杂度单老哥。

::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;
using ull = unsigned long long;
using uint = unsigned int;
using i128 = __int128;

using PII = pair<int, int>;
using PLL = pair<ll, ll>;

#define fi first
#define se second

constexpr ll inf = (1ll << 62);
constexpr int N = 5e5 + 10, mod = 1e9 + 7;

template <typename T> void chkmax(T& a, T b) { a = max(a, b); }
template <typename T> void chkmin(T& a, T b) { a = min(a, b); }

template <typename T>
struct BIT {
	int n;
	vector<T> bit;

	BIT(int _n) : n(_n) {
		bit.resize(n);
	}

	int lowbit(int x) {
		return x & (-x);
	}

	void update(int x, T k) {
		for (int i = x; i < n; i += lowbit(i)) {
			bit[i] += k;
		}
	}

	T sum(int x) {
		T ans = 0;
		for (int i = x; i; i -= lowbit(i)) {
			ans += bit[i];
		}
		return ans;
	}

	T query(int l, int r) {
		return sum(r) - sum(l - 1);
	}

	void clear() {
		for (int i = 1; i < n; i++) {
			bit[i] = 0;
		}
	}
};

ll qpow(ll base, int x) {
	ll res = 1;
	while (x) {
		if (x & 1) res = res * base % mod;
		x >>= 1;
		base = base * base % mod;
	}
	return res;
}

vector<int> fact(N);

void solve() {
	int n, q, tot = 0;
	cin >> n >> q;
	vector<int> minn(n, 0), nxt(n), depth(n), dfn(n), sz(n);
	vector<array<int, 21>> f(n);
	vector<vector<int>> adj(n), pos(n + 1);
	BIT<int> bit(n + 1);
	for (int i = 1; i < n; i++) {
		int u, v;
		cin >> u >> v;
		u--; v--;
		adj[u].emplace_back(v);
		adj[v].emplace_back(u);
	}
	vector<int> k(q);
	for (int i = 0; i < q; i++) {
		cin >> k[i];
	}

	auto dfs = [&](auto self, int u, int fa) -> void {
		dfn[u] = ++tot;
		sz[u] = 1;
		f[u][0] = fa;
		for (int i = 1; i <= 20; i++) {
			if (~f[u][i - 1]) {
				f[u][i] = f[f[u][i - 1]][i - 1];
			}
		}
		if (adj[u].size() == 1 && ~fa) {
			minn[u] = depth[u];
		}
		for (auto v : adj[u]) {
			if (v == fa) continue;
			depth[v] = depth[u] + 1;
			self(self, v, u);
			sz[u] += sz[v];
			chkmax(minn[u], minn[v]);
		}
	};

	auto LCA = [&](int u, int v) -> int {
		if (depth[u] < depth[v]) swap(u, v);
		for (int i = 20; ~i; i--) {
			if (~f[u][i] && depth[f[u][i]] >= depth[v]) {
				u = f[u][i];
			}
		}
		if (u == v) return u;
		for (int i = 20; ~i; i--) {
			if (~f[u][i] && f[u][i] != f[v][i]) {
				u = f[u][i];
				v = f[v][i];
			}
		}
		return f[u][0];
	};

	dfs(dfs, 0, -1);
	for (int i = 0; i < n; i++) {
		pos[depth[i]].emplace_back(i);
	}

	auto add = [&](int d, int x) -> void {
		for (auto i : pos[d]) {
			bit.update(dfn[i], x);
		}
	};

	int cur = 0, maxn = 0;
	ll res = 1, ans = 1;
	for (int i = 1; i <= n; i++) {
		if (!pos[i].size()) break;

		auto check = [&](int cur) -> bool {
			int cnt = 0;
			if (cur && adj[cur].size() == 1) return false;
			for (auto v : adj[cur]) {
				if (depth[v] < depth[cur]) continue;
				cnt += (minn[v] >= i);
			}
			if (cnt >= 2) return false;
			return true;
		};

		auto find_next = [&](int cur) -> int {
			for (auto v : adj[cur]) {
				if (depth[v] < depth[cur]) continue;
				if (minn[v] >= i) return v;
			}
		};

		int target = pos[i].front();
		for (int j = 1; j < pos[i].size(); j++) target = LCA(target, pos[i][j]);
		while (cur != target) {
			nxt[cur] = find_next(cur);
			cur = nxt[cur];
		}
		chkmax(maxn, (i - depth[cur]) * 2);
		res = res * fact[pos[i].size()] % mod;
	}
	cur = 0;
	for (int i = 1; i <= n; i++) {
		if (!pos[i].size()) {
			ans = ans * fact[pos[i - 1].size()] % mod;
			break;
		}
		
		auto check = [&](int u) -> bool {
			return ((i - depth[u]) * 2 - 1) > maxn;
		};

		while (check(cur)) {
			cur = nxt[cur];
		}
		add(i - 1, 1);
		ans = ans * fact[pos[i - 1].size() - 1] % mod * bit.query(dfn[cur], dfn[cur] + sz[cur] - 1) % mod;
		add(i - 1, -1);
	}
	for (int i = 0; i < q; i++) {
		if (k[i] < maxn) cout << "0";
		else if (k[i] == maxn) cout << ans;
		else cout << res;
		cout << " \n"[i == q - 1];
	}
}

int main() {
	fact[0] = 1;
	for (int i = 1; i < N; i++) {
		fact[i] = 1ll * fact[i - 1] * i % mod;
	}
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int t = 1;
	cin >> t;
	while (t--) {
		solve();
	}
	return 0;
}
```
::::
