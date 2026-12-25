本来以为树剖过不了 $3\times 10^5$ 的，结果过了，还是树剖好。（但是除了树剖本题我想不到别的做法）

我们考虑没有这个“拉黑”操作的时候答案应当是什么。

我们去维护一个堆，处理的是当前可能当 CEO 的人的集合。然后我们清楚一个根，就加上它的儿子进入集合。模拟即可。

然后我们去考虑拉黑操作相当于什么。其实就是对于一棵以其为根的子树内的所有点全都不做考虑。

对于一个节点 $u$ 而言，我们可以对哪些节点做拉黑操作？显然是除了 $1$ 到 $u$ 这条链上的点以外的所有点都可以考虑。

那我们就变成了求这些可以被拉黑的点所对应的子树中比它先出优先队列的数量的最大值。

这个直接做很不好做，我们考虑离线，边处理每个点的出堆边处理每个子树内已经有多少个点走了。

那就转换成了链上加，补集查。补集这个东西看上去做不了，但是树剖以后原集合是 $O(\log n)$ 个区间，那转换成补集，就变成了 $O(\log n)$ 个区间镂空。那直接做就好了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 3e5 + 5;

vector<int> G[N];
int dep[N], son[N], siz[N], father[N];
int top[N], dfn[N], num;
int n, q; 

void dfs1(int u, int fa) {
	dep[u] = dep[fa] + 1, father[u] = fa, siz[u] = 1;
	for(auto v : G[u]) {
		if(v == fa) continue;
		dfs1(v, u); siz[u] += siz[v];
		if(siz[v] > siz[son[u]]) son[u] = v;
	}
}
void dfs2(int u, int topx) {
	top[u] = topx; dfn[u] = ++num;
	if(!son[u]) return; dfs2(son[u], topx);
	for(auto v : G[u]) {
		if(v == father[u] || v == son[u]) continue;
		dfs2(v, v); 
	}
}

struct node {
	int l, r;
	int maxn, tag;
} tree[N << 2];
#define lc (k * 2)
#define rc (k * 2 + 1)
#define mid (tree[k].l + tree[k].r >> 1)
void pushup(int k) { tree[k].maxn = max(tree[lc].maxn, tree[rc].maxn); }
void add_tag(int k, int v) { tree[k].maxn += v; tree[k].tag += v; }
void pushdown(int k) { add_tag(lc, tree[k].tag), add_tag(rc, tree[k].tag); tree[k].tag = 0; }
void build(int k, int l, int r) {
	tree[k].l = l, tree[k].r = r;
	if(l == r) return;
	build(lc, l, mid), build(rc, mid + 1, r);
}
void modify(int k, int l, int r) {
	if(tree[k].l >= l && tree[k].r <= r) { add_tag(k, 1); return; }
	pushdown(k);
	if(r <= mid) modify(lc, l, r);
	else if(l > mid) modify(rc, l, r);
	else modify(lc, l, mid), modify(rc, mid + 1, r);
	pushup(k);  
}
int query(int k, int l, int r) {
	if(tree[k].l >= l && tree[k].r <= r) return tree[k].maxn;
	pushdown(k);
	if(r <= mid) return query(lc, l, r);
	else if(l > mid) return query(rc,l, r);
	else return max(query(lc, l, mid), query(rc, mid + 1, r));
}
void modify_in_path(int x, int y) {
	while(top[x] != top[y]) {
		if(dep[top[x]] < dep[top[y]]) swap(x, y);
		modify(1, dfn[top[x]], dfn[x]);
		x = father[top[x]];
	}
	if(dfn[x] > dfn[y]) swap(x, y);
	modify(1, dfn[x], dfn[y]);
}
int query(int x) {
	vector<pair<int, int> > vec;
	vec.push_back({0, 0});
	while(x) {
		vec.push_back({dfn[top[x]], dfn[x]});
		x = father[top[x]];
	} vec.push_back({n + 1, n + 1});
	sort(vec.begin(), vec.end(), less<pair<int, int> >());
	int maxn = 0;
	for(int i = 1; i < vec.size(); i++) {
		if(vec[i - 1].second + 1 > vec[i].first - 1) continue;
		maxn = max(maxn, query(1, vec[i - 1].second + 1, vec[i].first - 1));
	}
	return maxn;
}

int id[N], ans[N], v[N];

void solve() {
	cin >> n >> q;
	for(int i = 2; i <= n; i++) {
		int p; cin >> p;
		G[p].push_back(i);
	} dfs1(1, 0); dfs2(1, 1);
	build(1, 1, n);
	for(int i = 1; i <= n; i++) cin >> v[i];
	for(int i = 1; i <= q; i++) {
		int x; cin >> x; id[x] = i;
	}
	priority_queue<pair<int, int> > pq; pq.push({v[1], 1});
	int idx = 0;
	while(!pq.empty()) {
		auto [p, x] = pq.top(); pq.pop();
		if(id[x]) ans[id[x]] = idx - query(x);
		modify_in_path(1, x);
		for(auto y : G[x]) { pq.push({v[y], y}); }
		idx++;
	}
	for(int i = 1; i <= q; i++)
		cout << ans[i] << " \n"[i == q];
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
