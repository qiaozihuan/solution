对于「删边之后判断是否连通」问题的一般策略是使用线段树分治完成。

思考如何把删边转化为边的出现时间。由于询问之间互不影响，所以非常快速地想到集合 $S_i$ 中的边的出现时间为 $[1,i-1]$ 和 $[i+1,k]$。

这里采用启发式合并的可撤销并查集实现较为迅捷。

- 如何判断图是否保持连通？

有一个非常显然的方法，由于启发式合并是按大小合并，所以如果只有一个大小为 $n$ 的集合，那么这张图就是连通的。

时间复杂度为正常的线段树分治复杂度 $O(M\log^2N)$。

```cpp
#include <bits/stdc++.h>
#define rep(i, j, k) for(int i = j; i <= k; ++i)
#define pb push_back
#define PII pair<int, int>

using namespace std;
const int N = 5e5 + 5;
int n, m, k, u[N], v[N], ans[N], tag[N];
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
		tag[x] -= tag[y];
	}


	void undo(int last) {
		while(st.size() > last) {
			int x = st.top().first, y = st.top().second;
			st.pop();
			fa[x] = x, siz[y] -= siz[x];
			tag[x] += tag[y];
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

	void ask(int p, int l, int r) {
		int S = DSU.st.size();
		for(auto ed : e[p]) {
			int x = ed.first, y = ed.second;
			DSU.merge(x, y);
		}
		if(l == r) ans[l] = DSU.siz[DSU.get(1)] == n;
		else ask(ls, l, mid), ask(rs, mid + 1, r);
		DSU.undo(S);
	}
} SGT;

vector<int> f[N];

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr), cout.tie(nullptr);

	cin >> n >> m;
	DSU.init();
	rep(i, 1, m)
		cin >> u[i] >> v[i];
	cin >> k;
	rep(i, 1, k) {
		int sum, x;
		cin >> sum;
		rep(j, 1, sum) cin >> x, f[x].pb(i);
	}
	
	rep(i, 1, m) {
		int lt = 0;
		for(auto x : f[i])
			SGT.upd(1, 0, k, lt, x - 1, u[i], v[i]), lt = x + 1;
		if(lt <= k)
			SGT.upd(1, 0, k, lt, k, u[i], v[i]);
	}
	
	SGT.ask(1, 0, k);
	rep(i, 1, k) cout << (ans[i] ? "Connected" : "Disconnected") << '\n';
}
```
