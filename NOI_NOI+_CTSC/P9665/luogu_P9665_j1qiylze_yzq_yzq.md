典题，应该没有黑。

首先这个题离线过后树就是确定的了，然后考虑怎么做。

首先考虑一个子问题，给定一棵树和一个点集 $S$。要 $S$ 动态加，删点，然后求最大的 $u,v\in S,\text{dist}(u,v)$ 。

经典结论把点集 $S,T$ 合并后变成 $U$ ，$U$ 的直径的两个端点一定是 $S,T$ 的直径的端点中的一个点。

但是这样不好做删点，考虑用一颗线段树去维护，每个节点存 $[l,r]$ 的直径，然后加上欧拉序求 lca 是单 log 的。

然后考虑原问题怎么做，令颜色为 $i$ 的点构成的点集为 $S_i$ 假如我们已经知道 $S_i$ 的直径考虑怎么求答案。

考虑以颜色为下标开一颗线段树，每个节点存 $[l,r]$ 的直径以及 $[l,r]$ 中最远的颜色不同的点对，然后 pushup 的时候只需要把左儿子的直径与右儿子的直径合并入答案，这是单 log 的。

然后只需要维护每个颜色 $S_i$ 的直径，不难发现是上边那个子问题，改成动态开点线段树即可。

总复杂度 $Q\log Q$ 。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define i16 short
#define u16 unsigned i16
#define rep(i, x, y) for(int i = (x); i <= (y); ++i)
#define drep(i, x, y) for(int i = (x); i >= (y); --i)
#define ull unsigned ll
#define pb push_back
#define pii pair<int, int>
#define fi first
#define se second
#define mem(a, b) memset((a), b, sizeof (a))
#define ALL(a) (a).begin(), (a).end()
#define fastio ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
template<typename T> inline void cmin(T &x, T y) { if(x > y) x = y; }
template<typename T> inline void cmax(T &x, T y) { if(x < y) x = y; }
template<typename T> struct LSH {
	vector<T> b; LSH() { b.clear(); } 
	inline void ins(T x) { b.pb(x); }
	inline void build() { sort(ALL(b)), b.erase(unique(ALL(b)), b.end()); }
	inline int q(T x) { return lower_bound(ALL(b), x) - b.begin(); }
	inline T operator [](int x) { return b[x]; }
};
const int N = 500005;
int q, col[N], n = 1, op[N], X[N], Y[N];
vector<pii> G[N];
struct RMQ {
	int st[N << 1][20], lg[N << 1], f[N], m, a[N << 1], dep[N];
	ll dis[N];
	inline void add(int x, int y, int w) {
		G[x].pb({y, w}), G[y].pb({x, w}); }
	inline void dfs(int u, int fa) {
		dep[u] = dep[fa] + 1;
		a[++m] = u, f[u] = m;
		for(auto [v, w] : G[u]) {
			if(v == fa) continue;
			dis[v] = dis[u] + w;
			dfs(v, u), a[++m] = u;
		}
	}
	inline int Max(int x, int y) { return dep[x] < dep[y] ? x : y; }
	inline void build() {
		m = 0, dfs(1, 0);
		rep(i, 2, m) lg[i] = lg[i >> 1] + 1;
		rep(i, 1, m) st[i][0] = a[i];
		rep(j, 1, lg[m]) rep(i, 1, m - (1 << j) + 1)
			st[i][j] = Max(st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
	}
	inline int lca(int x, int y) {
		x = f[x], y = f[y];
		if(x > y) swap(x, y);
		int s = lg[y - x];
		return Max(st[x][s], st[y - (1 << s) + 1][s]);
	}
	inline ll dist(int x, int y) {
		return dis[x] + dis[y] - (dis[lca(x, y)] << 1);
	}
} D;
struct info {
	int u, v; ll d;
	info() { u = v = d = 0; }
	info(int x) { u = v = x, d = 0; }
	info(int x, int y) { u = x, v = y, d = D.dist(x, y); }
} t[N << 2], v[N << 2], T[N << 5];
inline void print(info x) {
	cout << x.u << " " << x.v << " " << x.d;
}
inline info max(const info &x, const info &y) { return x.d < y.d ? y : x; }
inline info operator +(const info &x, const info &y) {
	if(!x.u) return y; if(!y.u) return x;
	info z = max(x, y);
	z = max(z, info(x.u, y.u));
	z = max(z, info(x.u, y.v));
	z = max(z, info(x.v, y.u));
//	cout << "Merge : ", print(x), cout << ' ', print(y), cout << '\n';
//	print(max(z, info(x.v, y.v))), cout << " %%\n";
	return max(z, info(x.v, y.v));
}
inline info operator ^(const info &x, const info &y) {
	if(!x.u || !y.u) return info();
	info z = info(x.u, y.u);
	z = max(z, info(x.u, y.v));
	z = max(z, info(x.v, y.u));
	return max(z, info(x.v, y.v));
}
int rt[N], ls[N << 5], rs[N << 5], idx = 0;
inline void upd(int &p, int x, bool f, int l = 1, int r = n) {
	if(!p) p = ++idx, ls[p] = rs[p] = 0, T[p] = info();
	if(l == r) return (f ? T[p] = info(x) : T[p] = info()), void();
	int mid = (l + r) >> 1;
	x <= mid ? upd(ls[p], x, f, l, mid) : upd(rs[p], x, f, mid + 1, r);
	T[p] = T[ls[p]] + T[rs[p]];
}
int m = 1;
inline void up(int x) {
	t[x] = t[x << 1] + t[x << 1 | 1];
	v[x] = max(v[x << 1], max(v[x << 1 | 1], t[x << 1] ^ t[x << 1 | 1]));
}
inline void update(int x, bool f) {
	int c = col[x]; 
	upd(rt[c], x, f);
	t[c + m] = T[rt[c]];
//	cout << "T : " << rt[c] << " = ", print(T[rt[c]]), cout << '\n';
	for(c += m; (c >>= 1); ) up(c);
}
int main() {
	fastio; 
	int ts; cin >> ts;
	while(ts--) {
		idx = 0;
		cin >> q >> col[1], n = 1;
		rep(i, 1, q) rt[i] = 0;
		rep(i, 1, q) {
			cin >> op[i] >> X[i] >> Y[i];
			if(!op[i]) {
				++n, col[n] = Y[i];
				int w; cin >> w;
				D.add(X[i], n, w);
			}
		}
		D.build(); m = 1;
//		cout << D.dist(1, 2) << " check distance\n";
		while(m <= q) m <<= 1;
		rep(i, 1, (m << 1)) t[i] = info(), v[i] = info();
		update(1, 1); int id = 1;
		rep(i, 1, q) {
			if(!op[i]) update(++id, 1);
			else update(X[i], 0), col[X[i]] = Y[i], update(X[i], 1);
//				cout << v[1].u << " " << v[1].v << " " << v[1].d << '\n';
			cout << v[1].d << '\n';
		}
		rep(i, 1, n) G[i].clear();
	}
	return 0;
}
```
