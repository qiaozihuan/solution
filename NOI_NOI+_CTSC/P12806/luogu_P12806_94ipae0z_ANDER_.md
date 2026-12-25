发现对距离的限制，可以转化为对两点 $z$ 轴距离的限制。

发现每条边断开的时间是一定的，要求路径最大值最小，求出之后就能用 Kruskal 重构树 $\Theta(q\log n)$ 回答询问。

考虑如何求每条边的答案。发现是平面图，重定向之后每个点的出度不超过 $5$。我们考虑暴力把所有操作都按照顺序挂在每个点上，在处理边的时候，暴力枚举一端的信息，然后用数据结构维护另一端的信息。不妨枚举一个点 $u$ 和其连出的点 $v$，我们暴力枚举 $v$ 中修改操作的相邻一段，在该区间中 $z_v$ 保持不变，通过二分找到 $u$ 中对应的操作区间。使用 ST 表维护区间最值，就能快速确定最早断裂时间是否在该区间内。确定之后再通过一次二分就能确定该区间内的具体位置了。注意特判答案在 $v$ 的操作中取到。

时空复杂度均为 $\Theta(n\log n)$，有 $5$ 倍常数。使用树剖卡卡空间就能无压通过。

做法细节很多，详见代码。

``` cpp 
#include<bits/stdc++.h>
#define endl '\n'
#define MSOD

using namespace std;
using ll = long long;
using i128 = __int128;

const int N = 1e6 + 5;


bool bk[N];
int n, m, k, q, tt;
int d[N], X[N], Y[N], p[N * 3], L[N * 3], to[N * 3], ed[N * 3], uu[N * 3], vv[N * 3], to1[N * 3], fa[N * 2];
ll bd[N * 3];
vector<int> g[N * 2];
vector<pair<int, int>> GG[N], G[N];
vector<pair<ll, int>> vn[N];
vector<ll> mn[21], mx[21];

int sz[N * 2], tp[N * 2], sn[N * 2], dep[N * 2];


void init() {
	tt = n;
	fill(bk + 1, bk + n + 1, false);
	fill(d + 1, d + n + 1, 0);
	iota(p + 1, p + m + 1, 1);
	fill(ed + 1, ed + m + 1, 2e9);
	iota(fa + 1, fa + n * 2 + 1, 1);
	fill(dep + 1, dep + n * 2 + 1, 0);
	for(int i = 1 ; i <= n ; i ++) G[i].clear(), GG[i].clear(), vn[i].clear();
	for(int i = 1 ; i <= n * 2 ; i ++) g[i].clear(), sn[i] = 0, dep[i] = 0;
	return;
}

int fnd(int x) {
	return (x == fa[x] ? x : fa[x] = fnd(fa[x]));
}

ll gmn(int l, int r) {
	if(l > r) return 1e18;
	int z = __lg(r - l + 1);
	return min(mn[z][l], mn[z][r - (1 << z) + 1]);
}
ll gmx(int l, int r) {
	if(l > r) return -1e18;
	int z = __lg(r - l + 1);
	return max(mx[z][l], mx[z][r - (1 << z) + 1]);
}
void gt(int u, int v, int id) { 
	i128 L_ = 0, R_ = 1e18, c = 1e18;
	i128 t1 = (i128)(X[u] - X[v]) * (X[u] - X[v]) + (i128)(Y[u] - Y[v]) * (Y[u] - Y[v]);
	while(L_ <= R_) {
		i128 mid = L_ + R_ >> 1;
		if(t1 + mid * mid <= (i128)L[id] * L[id]) c = mid, L_ = mid + 1;
		else R_ = mid - 1;
	}
	bd[id] = c;
	return;
}
void dfs(int u, int dd) {
	fa[u] = dd, sz[u] = 1, dep[u] = dep[dd] + 1;
	for(auto v : g[u]) {
		dfs(v, u);
		sz[u] += sz[v];
		if(sz[sn[u]] < sz[v]) sn[u] = v;
	}
	return;
}

void dfs1(int u, int ttp) {
	tp[u] = ttp;
	if(sn[u]) dfs1(sn[u], ttp);
	for(auto v : g[u]) {
		if(v == sn[u]) continue;
		dfs1(v, v);
	}
	return;
}

int lca(int u, int v) {
	while(tp[u] != tp[v]) {
		if(dep[tp[u]] > dep[tp[v]]) swap(u, v);
		v = fa[tp[v]];
	}
	if(dep[u] > dep[v]) swap(u, v);
	return u;
}

void TEST() {
	cin>>n;
	for(int i = 1 ; i <= n ; i ++) cin>>X[i]>>Y[i];
	cin>>m;
	init();
	for(int i = 1 ; i <= m ; i ++) {
		int u, v;
		cin>>u>>v>>L[i];
		uu[i] = u, vv[i] = v;
		gt(u, v, i);
		GG[u].push_back({v, i}), GG[v].push_back({u, i});
		d[u] ++, d[v] ++;
	}
	priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
	for(int i = 1 ; i <= n ; i ++) pq.push({d[i], i});
	while(!pq.empty()) {
		int u = pq.top().second, dg = pq.top().first;
		pq.pop();
		if(d[u] != dg) continue;
		bk[u] = true;
		for(auto i : GG[u]) {
			int v = i.first, id = i.second;
			if(bk[v]) continue;
			G[v].push_back({u, id}), to[id] = v, to1[id] = u, d[v] --, pq.push({d[v], v});
		}
	}
	cin>>k;
	for(int i = 1 ; i <= n ; i ++) vn[i].push_back({0, 0});
	for(int i = 1 ; i <= k ; i ++) {
		int v, h;
		cin>>v>>h;
		h += vn[v].back().first;
		vn[v].push_back({h, i});
	}
	for(int u = 1 ; u <= n ; u ++) {
		int c = vn[u].size();
		for(int i = 0 ; i < 21 ; i ++) mn[i].assign(c, 1e18), mx[i].assign(c, -1e18);
		for(int i = 0 ; i < c ; i ++) mn[0][i] = mx[0][i] = vn[u][i].first;
		for(int j = 1 ; 1 << j <= c ; j ++) {
			for(int i = 0 ; i + (1 << j) - 1 < c ; i ++) {
				mn[j][i] = min(mn[j - 1][i], mn[j - 1][i + (1 << j - 1)]);
				mx[j][i] = max(mx[j - 1][i], mx[j - 1][i + (1 << j - 1)]);
			}
		}
		for(auto _ : G[u]) {
			int i = _.second, v = _.first;
			for(int j = 1 ; j < (int)vn[v].size() ; j ++) {
				int pl = vn[v][j - 1].second, pr = vn[v][j].second - 1;
				ll val = vn[v][j - 1].first;
				int L_ = 0, R_ = (int)vn[u].size() - 1, ps1 = -1, ps2 = -1;
				while(L_ <= R_) {
					int mid = L_ + R_ >> 1;
					if(vn[u][mid].second <= pl) ps1 = mid, L_ = mid + 1;
					else R_ = mid - 1;
				}
				L_ = 0, R_ = (int)vn[u].size() - 1;
				while(L_ <= R_) {
					int mid = L_ + R_ >> 1;
					if(vn[u][mid].second <= pr) ps2 = mid, L_ = mid + 1;
					else R_ = mid - 1;
				}
				ll mn_ = 1e18, mx_ = -1e18;
				mn_ = min(mn_, gmn(ps1, ps2)), mx_ = max(mx_, gmx(ps1, ps2));
				if(max(abs(mn_ - val), abs(mx_ - val)) <= bd[i]) continue;
				ll chk = vn[u][ps1].first;
				if(abs(chk - val) > bd[i]) {ed[i] = vn[v][j - 1].second;break;}
				L_ = ps1, R_ = ps2;
				while(L_ <= R_) {
					int mid = L_ + R_ >> 1;
					if(max(abs(gmn(ps1, mid) - val), abs(gmx(ps1, mid) - val)) > bd[i]) ed[i] = vn[u][mid].second, R_ = mid - 1;
					else L_ = mid + 1;
				}
				break;
			}
			if(ed[i] != 2e9) continue;
			int now = vn[v].back().second;
			ll val = vn[v].back().first;
			int L_ = 0, R_ = (int)vn[u].size() - 1, ps = -1;
			while(L_ <= R_) {
				int mid = L_ + R_ >> 1;
				if(vn[u][mid].second <= now) ps = mid, L_ = mid + 1;
				else R_ = mid - 1;
			}
			L_ = ps, R_ = (int)vn[u].size() - 1;
			if(abs(vn[u][ps].first - val) > bd[i]) {ed[i] = now;continue;}
			while(L_ <= R_) {
				int mid = L_ + R_ >> 1;
				if(max(abs(gmn(ps, mid) - val), abs(gmx(ps, mid) - val)) > bd[i]) ed[i] = vn[u][mid].second, R_ = mid - 1;
				else L_ = mid + 1; 
			}		
		}
	}
	sort(p + 1, p + m + 1, [](int x, int y) {return ed[x] > ed[y];});
	for(int i = 1 ; i <= n ; i ++) bd[i] = 1e18;
	for(int i = 1 ; i <= m ; i ++) {
		int u = uu[p[i]], v = vv[p[i]];
		int fu = fnd(u), fv = fnd(v);
		if(fu == fv) continue;
		tt ++;
		fa[fu] = fa[fv] = tt, bd[tt] = ed[p[i]];
		g[tt].push_back(fu), g[tt].push_back(fv);
	}
	for(int i = 1 ; i <= tt ; i ++) fa[i] = 0;
	dfs(tt, 0);
	dfs1(tt, tt); 
	cin>>q;
	while(q --) {
		int u, v;
		cin>>u>>v;
		int lca_ = lca(u, v);
		cout<<(bd[lca_] > k ? -1 : bd[lca_])<<endl;
	}
	return;
}


signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
