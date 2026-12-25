## Analysis
本题解非线段树合并，提供一种**树上启发式**合并做法。

首先我们把询问变成差分，在 $u$ 到 $v$ 的路径上添加 $z$（这里 $z$ 不可数学上相加）。即为 $u$ 添加 $z$，$v$ 添加 $z$，$lca$ 减少 $z$，$fa_{lca}$ 减少 $z$。这样我们就处理出了所有询问，现在对于节点 $p$ 的答案变成了 $p$ 子树中出现次数最多的颜色，变回了我们的[经典问题](https://www.luogu.com.cn/problem/CF600E)。

不同于经典问题，我们有一个删除的操作，所以还需要记录一个全局的 set 记录答案，处理好添加删除操作。

有个问题是既然 $z$ 不可简单数学相加，我们怎么处理？其实直接对每个节点开一个 vector 记录就好了，每次处理节点 $u$ 时遍历 $u$ 的整个 vector 依次添加删除即可。

时间复杂度 $O(n \log^2 n)$。

## Code
```cpp
#include <bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int, int>
#define il inline
#define rep(i, a, b) for(int i = (a); i <= (b); i ++)
#define qep(i, a, b) for(int i = (a); i >= (b); i --)
using namespace std;

const int N = 100005;
const int L = 17;
int n, q, son[N], sz[N], ans[N]; 
vector <int> g[N];
int f[N][18], dep[N], cnt[N]; 
vector <int> a[N];

struct node {
	int a, b;
	bool operator < (const node &x) const {
		if(a != x.a) return a > x.a;
		return b < x.b;
	}
};
set <node> s; 
stack <int> st;

il void add(int u, int v) {
	g[u].push_back(v);
	g[v].push_back(u);
}

void dfs(int u, int fa) {
	dep[u] = dep[fa] + 1;
	f[u][0] = fa; sz[u] = 1;
	rep(i, 1, L) f[u][i] = f[f[u][i - 1]][i -  1];
	for(int &v : g[u]) {
		if(v == fa) continue;
		dfs(v, u);
		sz[u] += sz[v];
		if(sz[son[u]] < sz[v]) son[u] = v;
	}
}

il int lca(int u, int v) {
	if(dep[u] < dep[v]) swap(u, v);
	qep(i, L, 0) if(dep[u] - (1 << i) >= dep[v]) u = f[u][i];
	if(u == v) return u;
	qep(i, L, 0) if(f[u][i] != f[v][i]) u = f[u][i], v = f[v][i];
	return f[u][0];
}

il void sol(int x) {
	if(x == 0) return;
	if(x > 0) {
		if(s.count({cnt[x], x})) s.erase({cnt[x], x}); 
		cnt[x] ++;
		s.insert({cnt[x], x});
	}
	else {
		x = -x;
		if(s.count({cnt[x], x})) s.erase({cnt[x], x}); 
		cnt[x] --;
		s.insert({cnt[x], x});
	}
}

il void op(int x, int f) {
	if(f == 1) st.push(x);
	for(int &i : a[x]) sol(i * f);
}

il void cls() {
	while(!st.empty()) op(st.top(), -1), st.pop();
}

void upd(int u, int fa) {
	op(u, 1);
	for(int &v : g[u]) {
		if(v == fa) continue;
		upd(v, u);
	}
}

void dsu(int u, int fa) {
	for(int &v : g[u]) {
		if(v == fa || v == son[u]) continue;
		dsu(v, u); cls();
	}
	if(son[u]) dsu(son[u], u);
	for(int &v : g[u]) {
		if(v == fa || v == son[u]) continue;
		upd(v, u); 
	}
	op(u, 1); 
	ans[u] = s.begin() -> b;
}

signed main() {
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	cin.tie(0) -> ios::sync_with_stdio(0);
	cin >> n >> q;
	rep(i, 1, n - 1) {
		int a, b; cin >> a >> b;
		add(a, b);
	}
	dfs(1, 0);
	while(q --) {
		int x, y, z; cin >> x >> y >> z;
		int tmp = lca(x, y); 
		a[x].push_back(z); 
		a[y].push_back(z);
		a[tmp].push_back(-z);
		a[f[tmp][0]].push_back(-z);
	}
	s.insert({0, 0}); dsu(1, 0);
	rep(i, 1, n) cout << ans[i] << '\n';
	return 0;
}
```
