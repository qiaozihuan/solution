## 前置芝士

Ynoi 大学，以及弹飞绵羊。

---

记 $V$ 为值域。

题目其实就是要快速找到一个区间与 $x$ 的 $gcd(x,a_i) > 1$ 的位置的数并将它们除以 $\gcd$，然后做弹飞绵羊即可。

假如做过 Ynoi 大学的话就可以知道我们只需要给每个质因子维护一个链表（并查集实现）就行了，然后修改的时候把 $c$ 的质因子枚举去暴力删除就行，这个部分是 $n\log^2 V$ 的。

然后变成 $n \ln V$ 次修改的带权弹飞绵羊，套用弹飞绵羊的分块加个维护和就行，整体上是小常数根号 $\log$ 轻松过了。

不难发现 $O(n \ln V)$ 级别的修改，$O(m)$ 级别的查询可以平衡一下，$n,m$ 同阶，于是取块长 $B = \sqrt{\frac n {\ln V}}$ 就能做到 $n \sqrt {n\ln V}$ 的复杂度了。

常数相对较小，砍下了最优解。

贴个代码：

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; ++i)
#define drep(i, x, y) for (int i = x; i >= y; --i)
#define ll long long
#define pb push_back
#define IOS ios::sync_with_stdio(false), cin.tie(0), cout.tie(0)
using namespace std;
const int N = 250005, mod = 998244353;
int n, q; ll a[N], mul[N];
int L[N], R[N], pos[N], sq;
vector<int> fa[N], p[N];
ll w[N]; int g[N], v[N], f[N];
inline void rebuild(int b) {
	drep(i, R[b], L[b]) {
		a[i] = a[i] * mul[b] % mod;
		if(f[i] > R[b]) g[i] = f[i], w[i] = a[i];
		else {
			g[i] = g[f[i]];
			w[i] = w[f[i]] + a[i];
			if(w[i] >= mod) w[i] -= mod;
		}
	}
	mul[b] = 1;
}
inline ll qs(int x) {
	ll res = 0;
	while(x <= n) res += w[x] * mul[pos[x]] % mod, x = g[x];
	return res % mod;
}
vector<int> num;
bool vi[N];
inline void upd(int x, int y) {
	if(vi[x]) return;
	int z = __gcd(v[x], y);
	if(z > 1) {
		v[x] /= z, f[x] = x + x / v[x];
		vi[x] = 1; num.pb(x);
//		cout << "update : " << x << " " << f[x] << " to " << x + x / z << '\n';
		rebuild(pos[x]);
	}
}
int pr[N], cnt, mi[N], sz[N]; bool vis[N];
inline int find(int x, int y) {
	if(y >= sz[x] || fa[x][y] == y) return y;
	return fa[x][y] = find(x, fa[x][y]);
}
inline void prime(int n = N - 1) {
	vis[1] = 1;
	rep(i, 2, n) {
		if(!vis[i]) pr[++cnt] = i, mi[i] = i;
		rep(j, 1, cnt) {
			if(pr[j] * i > n) break;
			vis[pr[j] * i] = 1;
			mi[pr[j] * i] = pr[j];
			if(i % pr[j] == 0) break;
		}
	}
}
inline void update(int l, int r, int c) {
	int lst = c;
	num.clear();
	while(c > 1) {
		int x = mi[c];
		auto y = lower_bound(p[x].begin(), p[x].end(), l);
		while(c % x == 0) c /= x;
		if(y == p[x].end()) continue;
		int u = y - p[x].begin();
		for(int i = find(x, u); i < sz[x] && p[x][i] <= r; i = find(x, i + 1)) {
			int v = p[x][i];
			upd(v, lst);
			if(::v[v] % x) fa[x][i] = i + 1;
		}
	}
	for(int x : num) vi[x] = 0;
	c = lst;
	rep(i, pos[l] + 1, pos[r] - 1) mul[i] = mul[i] * c % mod;
	if(pos[l] == pos[r]) { rep(i, l, r) a[i] = a[i] * c % mod; rebuild(pos[l]); }
	else {
		rep(i, l, R[pos[l]]) a[i] = a[i] * c % mod; rebuild(pos[l]);
		rep(i, L[pos[r]], r) a[i] = a[i] * c % mod; rebuild(pos[r]);
	}
}
int main() {
	IOS;
	prime();
	cin >> n >> q;
	rep(i, 1, n) cin >> a[i], v[i] = i / __gcd(1ll * i, a[i]);
	sq = sqrt(n) / 8.5;
	sq = max(sq, 1);
	rep(i, 1, n) pos[i] = (i - 1) / sq + 1;
	rep(i, 1, pos[n]) L[i] = (i - 1) * sq + 1, R[i] = min(n, i * sq), mul[i] = 1;
	rep(i, 1, n) {
		int x = v[i];
		f[i] = i / v[i] + i;
		while(x > 1) {
			int p = mi[x];
			fa[p].pb(fa[p].size());
			::p[p].pb(i);
			while(x % p == 0) x /= p;
		}
	}
	rep(i, 1, pos[n]) rebuild(i);
	rep(i, 2, N - 1) {
		if(p[i].size()) {
			sz[i] = p[i].size();
			rep(j, 0, sz[i] - 1) fa[i][j] = j;
		}
	}
	while(q--) {
		int op, x, y, z;
		cin >> op >> x;
		if(op == 1) {
			cin >> y >> z;
			update(x, y, z);
		} else cout << qs(x) << '\n';
	}
	return 0;
}
``
