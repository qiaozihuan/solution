考虑阈值分治，对于小于等于 $\sqrt V$ 的质因子维护树上差分，对于 $>\sqrt V$ 的质因子每个数最多只有一个，于是是树上路径数颜色的板子，树上莫队即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define u32 unsigned int
#define u64 unsigned ll
#define i128 __int128
#define i16 short
#define db double
#define lb long db
#define fv inline void
#define u16 unsigned i16
#define rep(i, x, y) for (int i = (x); i <= (y); ++i)
#define drep(i, x, y) for (int i = (x); i >= (y); --i)
#define pb push_back
#define pii pair<int, int>
#define fi first
#define se second
#define mem(a, b) memset((a), b, sizeof(a))
#define ALL(a) (a).begin(), (a).end()
#define fastio ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
template <typename T> inline void cmin(T &x, T y) { if(x > y) x = y; }
template <typename T> inline void cmax(T &x, T y) { if(x < y) x = y; }
template <typename T> struct LSH {
	vector<T> b; LSH() { b.clear(); }
	inline void ins(T x) { b.pb(x); }
	inline void build() { sort(ALL(b)), b.erase(unique(ALL(b)), b.end()); }
	inline int q(T x) { return lower_bound(ALL(b), x) - b.begin(); }
	inline T operator[](int x) { return b[x]; }
};
void Fin(string s) { freopen((s + ".in").c_str(), "r", stdin); }
void Fout(string s) { freopen((s + ".out").c_str(), "w", stdout); }
const int N = 100005, SQ = 315;
int n, q, len, a[N], vis[N], p[N], id[N], tot, val[N], s[70][N];
vector<int> vec[N], G[N];
int res[N];
struct Tree {
	int fa[N], top[N], dep[N], son[N], siz[N];
	void dfs1(int u, int f) {
		fa[u] = f, dep[u] = dep[f] + 1;
		siz[u] = 1;
		for(int v : G[u]) {
			if(v == f) continue;
			dfs1(v, u), siz[u] += siz[v];
			if(siz[v] > siz[son[u]]) son[u] = v;
		}
	}
	void dfs2(int u, int t) {
		top[u] = t;
		if(son[u]) dfs2(son[u], t);
		for(int v : G[u]) {
			if(v == fa[u] || v == son[u]) continue;
			dfs2(v, v);
		}
	}
	inline int lca(int u, int v) {
		while(top[u] != top[v]) {
			if(dep[top[u]] < dep[top[v]]) swap(u, v);
			u = fa[top[u]];
		}
		return dep[u] < dep[v] ? u : v;
	}
} T;
inline void dfs(int i, int u, int f) {
	s[i][u] += s[i][f];
	for(int v : G[u]) {
		if(v == f) continue;
		dfs(i, v, u);
	}
}
int f1[N], f2[N], cnt[N], sum[N], ans, pos[N], sq = 200;
inline void dfs2(int u, int f) {
	a[++len] = u, f1[u] = len;
	for(int v : G[u]) {
		if(v == f) continue;
		dfs2(v, u);
	}
	a[++len] = u, f2[u] = len;
}
inline void del(int x) {
	if(!val[x]) return;
	cnt[x]--;
	if(cnt[x] == 1) ans += (++sum[val[x]] == 1);
	if(cnt[x] == 0) ans -= (--sum[val[x]] == 0);
}
inline void add(int x) {
	if(!val[x]) return;
	cnt[x]++;
	if(cnt[x] == 1) ans += (++sum[val[x]] == 1);
	if(cnt[x] == 2) ans -= (--sum[val[x]] == 0);
}
struct node {
	int l, r, x, id;
} Q[N];
int main() {
//	Fin("T589103");
//	Fout("sb");
	vis[1] = 1;
	int lim = 0;
	rep(i, 2, N - 1) {
		if(!vis[i]) {
			for(int j = i << 1; j < N; j += i)
				vis[j] = 1;
			p[++tot] = i, id[i] = tot;
			lim += (i <= SQ);
		}
	}
	fastio; cin >> n >> q;
	rep(i, 1, n) cin >> a[i];
	rep(i, 2, n) {
		int u, v;
		cin >> u >> v;
		G[u].pb(v), G[v].pb(u);
	}
	T.dfs1(1, 0), T.dfs2(1, 1);
	rep(i, 1, n) {
		for(int j = 1; j * j <= a[i]; ++j) {
			const auto ins = [&](int x) { 
				if(vis[x]) return;
				if(x > SQ) val[i] = x;
				else s[id[x]][i]++;
			};
			if(a[i] % j == 0) ins(j);
			if(a[i] % j == 0 && j * j != a[i]) ins(a[i] / j);
		}
	}
	rep(i, 1, lim) dfs(i, 1, 0);
	dfs2(1, 0);
	rep(i, 1, q) {
		int u, v;
		cin >> u >> v;
		if(f1[v] < f1[u]) swap(u, v);
		int L = T.lca(u, v), ans = 0;
		rep(i, 1, lim) ans += (s[i][u] + s[i][v] - s[i][L] - s[i][T.fa[L]] > 0);
		res[i] += ans;
		if(L == u) Q[i].l = f1[u], Q[i].r = f1[v], Q[i].x = 0;
		else Q[i].l = f2[u], Q[i].r = f1[v], Q[i].x = L; Q[i].id = i;
	}
	rep(i, 1, len) pos[i] = (i - 1) / sq + 1;
	int l = 1, r = 0;
	sort(Q + 1, Q + 1 + q, [&](node x, node y) {
		if(pos[x.l] == pos[y.l]) return x.r < y.r;
		return x.l < y.l;
	});
	rep(i, 1, q) {
		while(r < Q[i].r) add(a[++r]);
		while(l > Q[i].l) add(a[--l]);
		while(r > Q[i].r) del(a[r--]);
		while(l < Q[i].l) del(a[l++]);
		if(Q[i].x) add(Q[i].x);
		res[Q[i].id] += ans;
		if(Q[i].x) del(Q[i].x);
	}
	rep(i, 1, q) cout << res[i] << '\n';
	return 0;
}
```
