### 简要题意

给定一张图和序列 $a$，边 $i \to j$ 的权值是 $a_i + a_j$。现有 $m$ 种无向边 $x \to [l, r]$，求该图的最小生成树。

### 思路

那么对于点连向区间，可以在线段树上维护 $[l, r]$ 的 $a_i$ 所属连通块不同的最小、次小值，只需要判断 $[l, r]$ 的最小次小值哪个和 $x$ 不在一个连通块即可。

对于区间连向点，对于每一个点 $i \in [l, r]$ 维护其可达的所属连通块不同最小、次小值即可。对于 $[l, r] \to x$，令当前最小（或次小值）为 $t_i$，只需对每个 $i \in [l, r]$ 执行 $t_i \to \min \{ t_i, a_x \}$ 即可（更新最小值则将原信息传给次小值）。由于只需要区间修改、单点查询，于是可以用类似于标记永久化的思想，每次查询时求答案即可。

竞选史上最丑代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define pb push_back
#define fi first
#define se second
using namespace std;

const int N = 1e5 + 5;
int n, m, cnt, sum, l[N], r[N], x[N], a[N];
struct Node {
	int id1, id2, ans1, ans2;
	
	inline bool operator < (const Node &x) const {
		if(ans1 == x.ans1) return ans2 < x.ans2;
		else return ans1 < x.ans1;
	}
} ;
pair<int, int> ans[N];

namespace UFS {
	int fa[N], sz[N];

	inline void init() {
		fill(sz + 1, sz + 1 + n, 1);
		iota(fa + 1, fa + 1 + n, 1);
		return ;
	}

	inline int find(int x) {
		if(x != fa[x]) fa[x] = find(fa[x]);
		return fa[x];
	}

	inline void merge(int x, int y) {
		x = find(x), y = find(y);

		if(x == y) return ;
		if(sz[x] < sz[y]) swap(x, y);

		fa[y] = x;
		sz[x] += sz[y];

		return ;
	}
}

using namespace UFS;

namespace SGT {
	#define mid ((L + R) >> 1)
	#define son p, L, R
	#define lson ls(p), L, mid
	#define rson rs(p), mid + 1, R

	vector<pair<int, int> > Mn[N << 2];
	int mn[N << 2], smn[N << 2], idm[N << 2], idsm[N << 2];

	inline int ls(int p) {
		return p << 1;
	}

	inline int rs(int p) {
		return p << 1 | 1;
	}

	inline void psup(int p) {
		vector<pair<int, int> > tmp;
		tmp.pb({1e18, 0});
		tmp.pb({mn[ls(p)], idm[ls(p)]});
		tmp.pb({mn[rs(p)], idm[rs(p)]});
		tmp.pb({smn[ls(p)], idsm[ls(p)]});
		tmp.pb({smn[rs(p)], idsm[rs(p)]});

		sort(tmp.begin(), tmp.end());

		mn[p] = tmp[0].fi, idm[p] = tmp[0].se;

		for(int i = 1 ; i <= 4 ; ++ i) {
			if(idm[p] != tmp[i].se) {
				smn[p] = tmp[i].fi;
				idsm[p] = tmp[i].se;
				break ;
			}
		}

		return ;
	}

	inline void build(int p = 1, int L = 1, int R = n) {
		Mn[p].clear();
		idm[p] = idsm[p] = 0;
		mn[p] = smn[p] = 1e18;

		if(L == R) {
			mn[p] = a[L];
			idm[p] = find(L);
			return ;
		}

		build(lson), build(rson), psup(p);

		return ;
	}

	inline void add(int l, int r, int x, int id, int p = 1, int L = 1, int R = n) {
		if(l <= L && R <= r) {
			if(Mn[p].size() == 0) Mn[p].pb({x, id});
			else if(Mn[p].size() == 1) {
				if(Mn[p][0].second != id) Mn[p].pb({x, id});
				else if(Mn[p][0].first > x) {
					Mn[p].pop_back();
					Mn[p].pb({x, id});
				}
			}
			else {
				vector<pair<int, int> > tmp = Mn[p];
				Mn[p].clear();
				tmp.pb({x, id});

				sort(tmp.begin(), tmp.end());

				Mn[p].pb(tmp[0]);
				for(int i = 1 ; i <= 2 ; ++ i) {
					if(Mn[p][0].second != tmp[i].second) {
						Mn[p].pb(tmp[i]);
						break ;
					}
				}
			}
			
			return ;
		}

		if(l <= mid) add(l, r, x, id, lson);
		if(r > mid) add(l, r, x, id, rson);

		return ;
	}

	inline Node query(int l, int r, int p = 1, int L = 1, int R = n) {
		if(l <= L && R <= r) return {idm[p], idsm[p], mn[p], smn[p]};

		vector<pair<int, int> > tmp;
		Node res = {0, 0, (int)1e18, (int)1e18}, Res = {0, 0, (int)1e18, (int)1e18};

		if(l <= mid) res = query(l, r, lson);
		if(r > mid) Res = query(l, r, rson);

		tmp.pb({1e18, 0});
		tmp.pb({res.ans1, res.id1});
		tmp.pb({res.ans2, res.id2});
		tmp.pb({Res.ans1, Res.id1});
		tmp.pb({Res.ans2, Res.id2});

		sort(tmp.begin(), tmp.end());

		res = {0, 0, (int)1e18, (int)1e18};
		res.ans1 = tmp[0].first, res.id1 = tmp[0].second;

		for(int i = 1 ; i <= 4 ; ++ i) {
			if(res.id1 != tmp[i].second) {
				res.ans2 = tmp[i].first;
				res.id2 = tmp[i].second;
				break ;
			}
		}

		return res;
	}

	inline Node Query(int x, int p = 1, int L = 1, int R = n) {
		vector<pair<int, int> > tmp;
		Node res = {0, 0, (int)1e18, (int)1e18}, Res = {0, 0, (int)1e18, (int)1e18};

		tmp.pb({1e18, 0});
		for(auto i : Mn[p])
			tmp.pb(i);

		sort(tmp.begin(), tmp.end());

		res.ans1 = tmp[0].first, res.id1 = tmp[0].second;

		for(int i = 1 ; i < (int)tmp.size() ; ++ i) {
			if(res.id1 != tmp[i].second) {
				res.ans2 = tmp[i].first;
				res.id2 = tmp[i].second;
				break ;
			}
		}

		if(L == R) return res;

		if(x <= mid) Res = Query(x, lson);
		else Res = Query(x, rson);

		tmp.clear();

		tmp.pb({1e18, 0});
		tmp.pb({res.ans1, res.id1});
		tmp.pb({res.ans2, res.id2});
		tmp.pb({Res.ans1, Res.id1});
		tmp.pb({Res.ans2, Res.id2});

		sort(tmp.begin(), tmp.end());

		res = {0, 0, (int)1e18, (int)1e18};
		res.ans1 = tmp[0].first, res.id1 = tmp[0].second;

		for(int i = 1 ; i <= 4 ; ++ i) {
			if(res.id1 != tmp[i].second) {
				res.ans2 = tmp[i].first;
				res.id2 = tmp[i].second;
				break ;
			}
		}

		return res;
	}

	#undef mid
	#undef son
	#undef lson
	#undef rson
}

using namespace SGT;

signed main() {
	ios_base :: sync_with_stdio(NULL);
	cin.tie(nullptr);
	cout.tie(nullptr);

	cin >> n >> m;
	for(int i = 1 ; i <= n ; ++ i)
		cin >> a[i];
	for(int i = 1 ; i <= m ; ++ i)
		cin >> x[i] >> l[i] >> r[i];

	init();

	while(cnt < n - 1) {
		build();
		for(int i = 1 ; i <= n ; ++ i)
			ans[i] = {1e18, 0};

		for(int i = 1 ; i <= m ; ++ i) {
			int pos = find(x[i]);

			Node res = query(l[i], r[i]);

			if(res.id1 != pos) ans[pos] = min(ans[pos], {a[x[i]] + res.ans1, res.id1});
			else if(res.id2 != pos) ans[pos] = min(ans[pos], {a[x[i]] + res.ans2, res.id2});

			add(l[i], r[i], a[x[i]], find(x[i]));
		}

		for(int i = 1 ; i <= n ; ++ i) {
			int pos = find(i);
			Node res = Query(i);

			if(pos == 0) continue ;
			
			if(res.id1 != pos) ans[pos] = min(ans[pos], {a[i] + res.ans1, res.id1});
			else if(res.id2 != pos) ans[pos] = min(ans[pos], {a[i] + res.ans2, res.id2});
		}

		for(int i = 1 ; i <= n ; ++ i) {
			if(i == find(i) && ans[i].second && i != find(ans[i].second)) {
				++ cnt;
				sum += ans[i].first;
				merge(i, ans[i].second);
			}
		}
	}

	cout << sum;

	return 0;
}
```
