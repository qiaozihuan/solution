# Sol
首先发现对于每个点，他能贡献到的一个前缀具有单调性，就是对每个 $u$ 查出最早什么时候存在超过 $b_u$ 个蜻蜓到该点子树内，记为 $lim_u$。

想查询某时刻有多少蜻蜓经过了该点，单点加，子树求和即可。

对这个东西套一个整体二分，就求出了所有点的 $lim_u$。

一次查询相当于数一条点到根上的颜色数。

按时间戳倒过来处理，发现要支持的操作有动态激活一个点和查询。

如果一条链上同时出现了两个相同颜色的点，考虑只计算更高的点的贡献。

在激活某个点时，考虑它能否继续产生贡献，也就是他到祖先的链中是否存在一个点满足颜色与他相同，如果没有就激活该点。

直接查询看上去不太好做。直接在预处理 dfs 时处理出根到当前点的链中每个颜色的点被激活的最早时间即可，如果到 $u$ 时，存在颜色与 $u$ 相同的点比 $u$ 更早激活，那么 $u$ 就不需要被激活了。

这个只需要对每个颜色开个 multiset 然后 dfs 扫一遍就好。

现在保证了在激活某个点时他顶上没有相同颜色的点，但是此时还没有解决先激活下方点再激活上方点的问题。

在激活 $u$ 后，可以为 $u$ 的子树中所有点提供 $s_u$ 的贡献，为了避免重复贡献，需要把 $u$ 子树中所有颜色与 $u$ 相同的点的贡献全都删去。

这东西是简单的，只需要对每个颜色开一个 set 存下所有当前该颜色的有贡献的点，删去贡献时一定是删除一段 dfn 序的点。

最后的子树加，单点查是简单的。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5, M = 2e6 + 5;

int n, m;
int cnt[N], bel[N], a[M];
vector<int> e[N];
int c[N];
int lim[N];
int dfn[N], siz[N], tim, idfn[N];
multiset<int> ms[M];
set<int> s[M];
bool del[N];
vector<int> Add[M];
int ans[M];

void add(int x, int v) {
	if (!x) return;
	for (; x <= n; x += x & -x) c[x] += v;
}
int query(int x) {
	int res = 0;
	for (; x; x -= x & -x) res += c[x];
	return res;
}
int query(int l, int r) {
	return query(r) - query(l - 1);
}

void dfs1(int u, int fath) {
	dfn[u] = ++ tim, siz[u] = 1, idfn[tim] = u;
	for (auto v : e[u]) if (v != fath) {
		dfs1(v, u);
		siz[u] += siz[v];
	}
}

void solve(int l, int r, vector<int> &Q) {
	if (l == r) {
		for (auto i : Q) lim[i] = l;
		return;
	}
	int mid = (l + r) / 2;
	vector<int> L, R;
	for (int i = l; i <= mid; i ++) add(dfn[a[i]], 1);
	for (auto i : Q) {
		if (query(dfn[i], dfn[i] + siz[i] - 1) >= cnt[i]) L.push_back(i);
		else R.push_back(i);
	}
	solve(mid + 1, r, R);
	for (int i = l; i <= mid; i ++) add(dfn[a[i]], -1);
	solve(l, mid, L);
}

void dfs2(int u, int fath) {
	if (ms[bel[u]].size() && *ms[bel[u]].rbegin() >= lim[u]) del[u] = true;
	ms[bel[u]].insert(lim[u]);
	for (auto v : e[u]) if (v != fath) dfs2(v, u);
	ms[bel[u]].erase(ms[bel[u]].find(lim[u]));
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);

    cin >> n >> m;
    for (int i = 1; i <= n; i ++) cin >> cnt[i];
    for (int i = 1; i <= n; i ++) cin >> bel[i];
    for (int i = 1; i <= m; i ++) cin >> a[i];
    for (int i = 1; i < n; i ++) {
    	int u, v;
    	cin >> u >> v;
    	e[u].push_back(v), e[v].push_back(u);
    }
    dfs1(1, 0);
    vector<int> Q;
    for (int i = 1; i <= n; i ++) Q.push_back(i);
    solve(0, m, Q);
	dfs2(1, 0);
	for (int i = 1; i <= n; i ++) c[i] = 0;
	for (int i = 1; i <= n; i ++) if (!del[i]) Add[lim[i]].push_back(i);
	for (int i = m; i >= 1; i --) {
		for (auto u : Add[i]) {
			while (s[bel[u]].size()) {
				auto it = s[bel[u]].lower_bound(dfn[u]);
				if (it == s[bel[u]].end() || *it > dfn[u] + siz[u] - 1) break;
				int v = idfn[*it];
				s[bel[u]].erase(*it);
				add(dfn[v], -1), add(dfn[v] + siz[v], 1);
			}
			s[bel[u]].insert(dfn[u]);
			add(dfn[u], 1), add(dfn[u] + siz[u], -1);
		}
		ans[i] = query(dfn[a[i]]);
	}
	for (int i = 1; i <= m; i ++) cout << ans[i] << " \n"[i == m];

    return 0;
}
```
