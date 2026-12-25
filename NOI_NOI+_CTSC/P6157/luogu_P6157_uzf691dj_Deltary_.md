题意的一次选择可以抽象为对给定序列 $w$，求 $w_x \bmod w_y $ 的最大值

首先需要明确，$w_x$ 与 $w_y$ 应该分别为数列的严格次大值和最大值，此时答案为 $w_x$。考虑反证，如果存在大于此方案的方案，答案只可能为 $w_y$，但 $w_y$ 为数列最大值，$\forall i \in [1, n]$ 均有 $w_y \bmod w_i < w_y$，因此不存在最优解。

然后就比较简单了。对于小 A，线段树加树链剖分维护树上权值**最大值**和**严格次大值**。对于小 B，用一个 set 或者 multiset 直接维护，每次先去掉小 A 选择的两个点对应的权值，然后再取剩余的两个最大值和严格次大值。修改直接在线段树和 set 上修改即可。时间复杂度 $O(n \log^2 n)$。

代码实现比较丑致歉。

::::info[代码]

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>
#include <set>
#include <map>
#define ls (u << 1)
#define rs (u << 1 | 1)
using namespace std;
using i64 = long long;
using u64 = unsigned long long;

const int N = 3e5 + 10;
const int inf = 1e9;

int n, Q, val[N];
int siz[N], son[N], fa[N], dep[N];
int tot, dfn[N], rdfn[N], top[N];
vector <int> G[N];
set <int> cmp;
set <int> st;
map <int, int> cnt;

namespace SEG {
	struct Msg {
		int v1, v2;
		Msg() : v1(0), v2(0) {}
		Msg(int v1, int v2) : v1(v1), v2(v2) {}
		Msg operator + (const Msg &p) const {
			cmp.clear();
			cmp.insert(-v1); cmp.insert(-v2); cmp.insert(-p.v1); cmp.insert(-p.v2);
			int r1 = *cmp.begin(); cmp.erase(*cmp.begin());
			return Msg(-r1, cmp.size() ? -*cmp.begin() : 0);
		}
	};
	struct Msg t[N << 2];
	
	void Pushup(int u) {
		return t[u] = t[ls] + t[rs], void();
	}
	
	void Build(int u, int l, int r) {
		if(l == r) return t[u] = Msg(val[rdfn[l]], 0), void();
		int mid = (l + r) >> 1;
		Build(ls, l, mid); Build(rs, mid + 1, r);
		return Pushup(u);
	}
	
	Msg Query(int u, int l, int r, int L, int R) {
		if(L <= l && r <= R) return t[u];
		int mid = (l + r) >> 1; Msg res;
		if(L <= mid) res = res + Query(ls, l, mid, L, R);
		if(R > mid) res = res + Query(rs, mid + 1, r, L, R);
		return res;
	}
	
	void bmodify(int u, int l, int r, int x, int y) {
		if(l == r) {
			int vl = t[u].v1;
			t[u] = Msg(vl + y, 0);
			return void();
		}
		int mid = (l + r) >> 1;
		if(x <= mid) bmodify(ls, l, mid, x, y);
		else bmodify(rs, mid + 1, r, x, y);
		return Pushup(u);
	}
}

void dfs1(int u, int f) {
	siz[u] = 1, fa[u] = f, dep[u] = dep[f] + 1;
	for(auto v : G[u]) {
		if(v == f) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if(siz[v] > siz[son[u]]) son[u] = v;
	}
	return void();
}

void dfs2(int u, int f, int t) {
	dfn[u] = ++tot, rdfn[tot] = u, top[u] = t;
	if(son[u]) dfs2(son[u], u, t);
	for(auto v : G[u]) {
		if(v == son[u] || v == f) continue;
		dfs2(v, u, v);
	}
	return void();
}

void solve() {
	cin >> n;
	for(int i = 1; i < n; i++) {
		int u, v; cin >> u >> v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	for(int i = 1; i <= n; i++) cin >> val[i], st.insert(-val[i]), cnt[val[i]]++;
	dfs1(1, 0);
	dfs2(1, 0, 1);
	SEG::Build(1, 1, n);
	cin >> Q;
	while(Q--) {
		int opt, u, v; cin >> opt >> u >> v;
		if(opt == 0) {
			SEG::bmodify(1, 1, n, dfn[u], v);
			cnt[val[u]]--; if(!cnt[val[u]]) st.erase(-val[u]); 
			if(!cnt[val[u] + v]) st.insert(-(val[u] + v)); cnt[val[u] + v]++;
			val[u] += v;
		} else {
			SEG::Msg res;
			while(top[u] != top[v]) {
				if(dep[top[u]] < dep[top[v]]) swap(u, v);
				res = res + SEG::Query(1, 1, n, dfn[top[u]], dfn[u]);
				u = fa[top[u]];
			}
			if(dep[u] < dep[v]) swap(u, v);
			res = res + SEG::Query(1, 1, n, dfn[v], dfn[u]);
			if(res.v2 == 0) {
				cout << "-1\n";
			} else {
				cnt[res.v1]--, cnt[res.v2]--;
				int tmp[3], tot = 0;
				for(auto i : st) {
					int x = -i;
					if(cnt[x] > 0) tmp[++tot] = x;
					if(tot >= 2) break;
				}
				cnt[res.v1]++, cnt[res.v2]++;
				cout << res.v2 << ' ' << tmp[2] << '\n';
			}
		}
	}
	return void();
}

int main() {
	ios::sync_with_stdio(false); cin.tie(nullptr);
	int T = 1;
	while(T--) solve();
	return 0;
}
```
::::
