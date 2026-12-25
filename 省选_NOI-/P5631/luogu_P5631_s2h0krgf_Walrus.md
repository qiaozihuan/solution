一般来说看到 mex 首先不会想到线段树分治，正常人都会去想怎么模拟怎么贪心，但 mex 也可以用到线段树分治上。

我们将 mex 转化为**边的出现时间**，然后建权值线段树。

具体地，mex 指的是集合内最小没有出现过的自然数，自然可以想到，如果一个集合 $S$ 的 mex 为 $x$，则其对应的出现时间即可转化为在 $[0, x-1]$ 和 $[x+1,\max(w_i)+1]$ 之间。$w_i$ 为边权。注意在求 mex 时最大边权要加一。

故做法显然可以枚举 $x$，把所有权值为 $x$ 的边删掉，看剩下的边能否构成原图的生成树。

如何判断是否是生成树？自然想到启发式合并的可撤销并查集，维护每一个集合的 $size$ 大小，若某个集合的大小为 $n$，则说明所有的点都被包括在内，也就是说只有一个连通块。故此连通块为原图的生成树。

时间复杂度为正常的线段树分治复杂度 $O(M \log^2 N)$。

```cpp
#include <bits/stdc++.h>
#define rep(i, j, k) for(int i = j; i <= k; ++i)
#define pb push_back
#define PII pair<int, int>

using namespace std;
const int N = 2e6 + 5;
int n, m, u[N], v[N], w[N];
vector<PII> e[N * 2];

struct Union {
	int fa[N], siz[N];
	stack<PII> st;
	
	void init() {
		rep(i, 1, n) fa[i] = i, siz[i] = 1;
	}
	
	int get(int x) {
		return x == fa[x] ? x : get(fa[x]);
	}
	
	void merge(int x, int y) {
		x = get(x), y = get(y);
		if(x == y) return;
		if(siz[x] > siz[y]) swap(x, y);
		st.push({x, y});
		fa[x] = y, siz[y] += siz[x];
	}
	
	void undo(int last) {
		while(st.size() > last) {
			int x = st.top().first, y = st.top().second;
			st.pop();
			fa[x] = x, siz[y] -= siz[x];
		}
	}
	
} DSU;

stack<PII> T;

struct SegmentTree {
	#define ls (p << 1)
	#define rs (p << 1 | 1)
	#define mid (l + r >> 1)
	
	void upd(int p, int l, int r, int L, int R, int u, int v) {
		if(L > r || l > R) return;
		if(L <= l && r <= R) 
			return e[p].pb({u, v}), void();
		upd(ls, l, mid, L, R, u, v), upd(rs, mid + 1, r, L, R, u, v);
	}
	
	int ask(int p, int l, int r) {
		int S = DSU.st.size();
		for(auto ed : e[p]) {
			int x = ed.first, y = ed.second;
			DSU.merge(x, y);
		}
		if(l == r) {
			if(DSU.siz[DSU.get(1)] == n) return l;
		}
		else {
			int tmp = ask(ls, l, mid);
			if(tmp) return tmp;
			tmp = ask(rs, mid + 1, r);
			if(tmp) return tmp;
		}
		DSU.undo(S);
		return 0;
	}
} SGT;

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr), cout.tie(nullptr);
	
	
	cin >> n >> m; DSU.init();
	int mx = 0;
	rep(i, 1, m) cin >> u[i] >> v[i] >> w[i], mx = max(mx, w[i]);
	
	++mx;//*
	
	rep(i, 1, m) SGT.upd(1, 0, mx, 0, w[i] - 1, u[i], v[i]), SGT.upd(1, 0, mx, w[i] + 1, mx, u[i], v[i]);
	cout << SGT.ask(1, 0, mx);
	
	
}
```
