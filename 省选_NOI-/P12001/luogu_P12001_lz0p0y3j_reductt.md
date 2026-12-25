来一个人傻常数大的做法。

题意可以简化为对于一个序列 $a$， 有几个素数 $p$ 满足至少一个 $a_i$ 能被 $p$ 整除。

我们直接树剖，用线段树维护一个连续区间内的答案。

具体地，可以使用 `bitset` 来维护每一个叶子节点能被哪几个质数整除，然后合并信息的时候直接把左右儿子的 `bitset` 或起来，使用 `count()` 函数统计有几个 `1`  即可。

听起来非常暴力，实际也非常暴力。[record](https://www.luogu.com.cn/record/211534054)


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define FOR(i, a, b) for(int i = (a); i <= (b); ++ i)
#define pb push_back

const int N = 1e5 + 10, M = 1e4 + 10;

unordered_map<int, int> rnk;
struct DS {
	int a[N], ll[N << 2], rr[N << 2], sum[N << 2]; bitset<M> w[N << 2];
	
	#define ls(x) (x << 1)
	#define rs(x) (x << 1 | 1)
	
	void readIn(int i, int x) { a[i] = x; }
	
	void up(int p) { w[p] = w[ls(p)] | w[rs(p)], sum[p] = w[p].count(); }
	
	void build(int l, int r, int p = 1) {
		ll[p] = l, rr[p] = r, sum[p] = 0;
		if(l == r) {
			int x = a[l];
			FOR(i, 2, x) if(x % i == 0) {
				w[p][rnk[i]] = 1;
				while(x % i == 0) x /= i;
			}
			sum[p] = w[p].count();
			return;
		}
		int mid = (l + r) >> 1;
		build(l, mid, ls(p)), build(mid + 1, r, rs(p)), up(p);
	}
	
	bitset<M> query(int l, int r, int p = 1) {
		if(l <= ll[p] && rr[p] <= r) return w[p];
		int mid = (ll[p] + rr[p]) >> 1; bitset<M> res;
		if(l <= mid) res |= query(l, r, ls(p));
		if(mid < r) res |= query(l, r, rs(p));
		return res;
	}
	
	#undef ls
	#undef rs
} ds;

int n, Q, a[N], siz[N], hson[N], top[N], dep[N], fa[N], dfn[N], dfn_cnt = 0;
vector<int> G[N], vec, primes; bitset<M> ans;

void dfs1(int u, int fa_) {
	fa[u] = fa_, dep[u] = dep[fa_] + 1, siz[u] = 1;
	for(int v: G[u]) {
		if(v == fa_) continue;
		dfs1(v, u), siz[u] += siz[v];
		if(siz[v] > siz[hson[u]]) hson[u] = v;
	}
}

void dfs2(int u, int t) {
	top[u] = t, dfn[u] = ++ dfn_cnt;
	if(!hson[u]) return;
	dfs2(hson[u], t);
	for(int v: G[u]) if(v != fa[u] && v != hson[u]) dfs2(v, v);
}

int query(int u, int v) {
	ans.reset();
	while(top[u] != top[v]) {
		if(dep[top[u]] < dep[top[v]]) swap(u, v);
		ans |= ds.query(dfn[top[u]], dfn[u]), u = fa[top[u]];
	}
	if(dep[u] < dep[v]) swap(u, v);
	ans |= ds.query(dfn[v], dfn[u]);
	return ans.count();
}

signed main() {
	FOR(x, 2, N - 1) {
		int ok = 1;
		for(int y = 2; y * y <= x; ++ y) if(x % y == 0) { ok = 0; break; }
		if(ok) primes.pb(x), rnk[x] = primes.size();
	}
	scanf("%lld%lld", &n, &Q);
	FOR(i, 1, n) scanf("%lld", &a[i]);
	FOR(i, 1, n - 1) {
		int u, v;
		scanf("%lld%lld", &u, &v);
		G[u].pb(v), G[v].pb(u);
	}
	dfs1(1, 0), dfs2(1, 1);
	FOR(i, 1, n) ds.readIn(dfn[i], a[i]);
	ds.build(1, n);
	while(Q --) {
		int u, v;
		scanf("%lld%lld", &u, &v);
		printf("%lld\n", query(u, v));
	}
	return 0;
}
```
