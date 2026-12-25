对于一张图及其 MST 有比较显然的性质（边权互不相同）：非最小生成树树边的边的权值必须大于其树上两端点之间路径上的最大权值，不然可以替换出一个更小的 MST。

对于本题，我们已知一张图，且已知他的 MST 树边。我们对上述的偏序关系建图，即对每条非树边连边向它代表的树上路径。对这样的 dag 的任意一个拓扑序都是一个关于这个 MST 合法的赋值方案，但是还需要保证每条边的权值在 $[l_i,r_i]$ 之间。容易想到一个简单的贪心，对 dag 进行拓扑排序，从大到小填入，枚举当前填入的权值是 $p$，把拓扑排序队列里面 $r_i\ge p$ 的边拉出来，每次找到还没填入边权的 $l_i$ 最大的边填上 $p$，并更新入度进行拓扑，若该 $l_i>p$ 则无解。但是这个贪心并不完全正确，原因是如果一个非树边的 $l_i$ 反而小于他对应树上路径的某个树边，那么可能出现这条非树边到后面才填入导致树上路径被加入的时候 $p$ 已经小于 $l_i$。但是我们观察注意到这个 dag 只有两层，是一个非树边连向树边的二分图，所以我们稍微更改一下贪心，对于非树边我们记 $l'_i$ 是 $\max(l_i,\max_{p \in \text{path}(u_i,v_i)} l_p)$，然后把 $l'_i$ 作为非树边的关键字进行之前的贪心即可，这样可以保证每条树边被塞进队列的时刻尽量靠后。

求出 $l'_p$ 即树上路径最小值可以直接树剖和 st 表做到 1log。对于拓扑排序如果直接树剖线段树优化建图空间是 2log，感觉会爆，我没写。但是同样地，由于这个 dag 只有两层，我们直接维护树边的入度数组即可，一开始把所有非树边加入队列，每次拓扑一条边的时候会把一条路径的入度减一，然后把入度为 $0$ 的点入队并删除，这个直接用线段树维护区间减一查询区间最小值及其位置即可，删除直接单点修改为 $+\infin$，我写的时候直接顺手写了一个标记永久化代替 push tag，结果直接过了，复杂度 2log。代码比较臭长。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;

const int N = 5e5 + 10;
int n, m, L[N], R[N], W[N], cnt[N], pathmx[N];
pair<int, int> e[N];

namespace Sarasa {
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
	pair<int, int> tr[N << 2]; int tag[N << 2];
	void build(int p, int l, int r) {
		tag[p] = 0; if (l == r) { tr[p] = {cnt[l], l}; return ; }
		int mid = (l + r) >> 1;
		build(ls(p), l, mid), build(rs(p), mid + 1, r);
		tr[p] = min(tr[ls(p)], tr[rs(p)]);
	}
	void update(int p, int l, int r, int x, int y) {
		if (x <= l && y >= r) { tr[p].first --, tag[p] --; return ; }
		int mid = (l + r) >> 1;
		if (x <= mid) update(ls(p), l, mid, x, y);
		if (y > mid) update(rs(p), mid + 1, r, x, y);
		tr[p] = min(tr[ls(p)], tr[rs(p)]); tr[p].first += tag[p];
	}
	void reset(int p, int l, int r, int x) {
		if (l == r) { tr[p].first = 1e9; return ; }
		int mid = (l + r) >> 1;
		(x <= mid ? reset(ls(p), l, mid, x) : reset(rs(p), mid + 1, r, x));
		tr[p] = min(tr[ls(p)], tr[rs(p)]), tr[p].first += tag[p];
	}
}

namespace Tree {
	vector<pair<int, int> > G[N];
	int dfn[N], depth[N], fa[N], sz[N], top[N], inv[N], pos[N], hson[N], dfncnt, mx[20][N], lg2[N];
	void DFS1(int u, int f) {
		depth[u] = depth[fa[u] = f] + 1; sz[u] = 1; 
		for (auto [v, id] : G[u]) if (v != f) {
			pos[v] = id, DFS1(v, u), sz[u] += sz[v];
			if (sz[v] > sz[hson[u]]) hson[u] = v;
		}
		return ;
	}
	void DFS2(int u, int f) {
		dfn[u] = ++ dfncnt; inv[dfncnt] = u;
		if (hson[u]) top[hson[u]] = top[u], DFS2(hson[u], u);
		for (auto [v, id] : G[u]) if (v != f && v != hson[u])
			top[v] = v, DFS2(v, u);
	}
	int LCA(int u, int v) {
		while (top[u] != top[v]) {
			if (depth[top[u]] > depth[top[v]]) u = fa[top[u]];
			else v = fa[top[v]];
		}
		return (depth[u] > depth[v] ? v : u);
	}
	void DFS3(int u, int f) {
		for (auto [v, id] : G[u]) if (v != f) DFS3(v, u), cnt[dfn[u]] += cnt[dfn[v]];
	}
	int qmax(int l, int r) {
		int t = lg2[r - l + 1];
		return max(mx[t][l], mx[t][r - (1 << t) + 1]);
	}
	int querymx(int u, int v) {
		int res = 0;
		while (top[u] != top[v]) {
			if (depth[fa[top[u]]] > depth[fa[top[v]]]) swap(u, v);
			res = max(res, qmax(dfn[top[v]], dfn[v])); v = fa[top[v]];
		}
		if (depth[u] > depth[v]) swap(u, v);
		if (u != v) res = max(res, qmax(dfn[u] + 1, dfn[v]));
		return res;
	}
	void init() {
		for (int i = 1; i < n; i ++) 
			G[e[i].first].push_back({e[i].second, i}), G[e[i].second].push_back({e[i].first, i});
		top[1] = 1; DFS1(1, 0), DFS2(1, 0);
		for (int i = 2; i <= n; i ++) mx[0][dfn[i]] = L[pos[i]], lg2[i] = lg2[i >> 1] + 1;
		for (int k = 1; k < 19; k ++) for (int i = 1; i + (1 << k) - 1 <= n; i ++)
			mx[k][i] = max(mx[k - 1][i], mx[k - 1][i + (1 << (k - 1))]);
		for (int i = n; i <= m; i ++) {
			int p = LCA(e[i].first, e[i].second);
			cnt[dfn[e[i].first]] ++, cnt[dfn[e[i].second]] ++; cnt[dfn[p]] -= 2;
			pathmx[i] = max(L[i], querymx(e[i].first, e[i].second));
		}
		DFS3(1, 0); cnt[dfn[1]] = 1e9; Sarasa::build(1, 1, n);
	}
	void modify(int u, int v) {
		while (top[u] != top[v]) {
			if (depth[fa[top[u]]] > depth[fa[top[v]]]) swap(u, v);
			Sarasa::update(1, 1, n, dfn[top[v]], dfn[v]); v = fa[top[v]];
		}
		if (depth[u] > depth[v]) swap(u, v);
		if (u != v) Sarasa::update(1, 1, n, dfn[u] + 1, dfn[v]);
	}
	int getid() {
		if (Sarasa::tr[1].first) return -1;
		int u = inv[Sarasa::tr[1].second];
		Sarasa::reset(1, 1, n, dfn[u]); return pos[u];
	}
	void clear() {
		dfncnt = 0;
		for (int i = 1; i <= n; i ++)
			dfn[i] = depth[i] = cnt[i] = pos[i] = hson[i] = top[i] = sz[i] = fa[i] = inv[i] = 0,
			G[i].clear();
		for (int k = 0; k < 20; k ++) for (int i = 1; i <= n; i ++) mx[k][i] = 0;
	}
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	int _; cin >> _; 
	while (_ --) {
		cin >> n >> m;
		for (int i = 1; i <= m; i ++)
			cin >> e[i].first >> e[i].second >> L[i] >> R[i], pathmx[i] = L[i];
		Tree::init(); 
		priority_queue<pair<int, int> > deg0, pq;
		for (int i = n; i <= m; i ++) deg0.push({R[i], i});
		bool flag = true;
		for (int p = m; p >= 1; p --) {
			for (int u = Tree::getid(); u != -1; u = Tree::getid())
				deg0.push({R[u], u});
			while (!deg0.empty() && deg0.top().first >= p) {
				int u = deg0.top().second; deg0.pop(); pq.push({pathmx[u], u});
			}
			if (pq.empty()) { flag = false; break; }
			int u = pq.top().second; pq.pop(); W[u] = p;
			if (L[u] > p) { flag = false; break; }
			if (u >= n) Tree::modify(e[u].first, e[u].second);
		}
		if (flag) {
			cout << "YES\n";
			for (int i = 1; i <= m; i ++) cout << W[i] << " \n"[i == m];
		} else cout << "NO\n";
		Tree::clear();
	}
	return 0;
}
```
