看到这个判断路径上颜色的集合是否相等，我们可以快速联想到星战，对于每个数随机赋权然后和哈希。

对于单次询问，答案显然具有单调性，考虑二分，设答案为 $x$，可以用和哈希转化成两条路径上 $\le x$ 的点的权值和是否相等，套路的把一条路径拆分成从根开始的四段，对于每个节点主席树维护值域，相当于在其父亲的版本上做一个单点修得到新的版本，查询主席树上二分即可，可以做到单 $\log$。

```cpp

#include <bits/stdc++.h>
#define int long long 
using namespace std;
const int N = 1e5 + 5;
const int K = 50;
int n, q, x, y, u1, v1, u2, v2, c[N], a[N], root[N], dep[N], f[N][K], cnt, t1, t2, s1, s2, ans;
struct Node {
	int ls, rs, val; 
}tree[N * K];
vector<int> G[N];
void pushup (int x) {
	tree[x].val = tree[tree[x].ls].val + tree[tree[x].rs].val;
	return ;
}
void build (int l, int r, int x) {
	cnt = max(cnt, x);
	if (l == r) {
		tree[x].val = ((l == c[1]) ? a[c[1]] : 0);
		return ;
	}
	int mid = l + r >> 1;
	tree[x].ls = (x << 1);
	tree[x].rs = (x << 1) + 1;
	build(l, mid, (x << 1));
	build(mid + 1, r, (x << 1) + 1);
	pushup(x);
	return ;
}
void update (int l, int r, int x, int cur, int val) {
	++ cnt;
	tree[cnt] = tree[cur];
	if (l == r) {
		tree[cnt].val += val;
		return ;
	}
	int mid = l + r >> 1;
	int CXM = cnt;
	if (x <= mid) {
		tree[cnt].ls = cnt + 1;
		update(l, mid, x, tree[cur].ls, val);	
	} else {
		tree[cnt].rs = cnt + 1;
		update(mid + 1, r, x, tree[cur].rs, val);		
	}
	pushup(CXM);
	return ;	
}
int Query (int l, int r, int MJ, int KB, int LBJ, int KD, int SC, int SGA, int AD, int PG) {
	if (l == r) {
		if (l < n) return l;
		else {
			int ls = tree[MJ].val + tree[KB].val - tree[LBJ].val - tree[KD].val;
			int rs = tree[SC].val + tree[SGA].val - tree[AD].val - tree[PG].val;
			if (ls == rs) return n + 1;
			else return n;
		}
	}
	int mid = l + r >> 1;
	int ls = tree[tree[MJ].ls].val + tree[tree[KB].ls].val - tree[tree[LBJ].ls].val - tree[tree[KD].ls].val;
	int rs = tree[tree[SC].ls].val + tree[tree[SGA].ls].val - tree[tree[AD].ls].val - tree[tree[PG].ls].val;
	if (ls != rs) {
		return Query(l, mid, tree[MJ].ls, tree[KB].ls, tree[LBJ].ls, tree[KD].ls, tree[SC].ls, tree[SGA].ls, tree[AD].ls, tree[PG].ls);
	} else {
		return Query(mid + 1, r, tree[MJ].rs, tree[KB].rs, tree[LBJ].rs, tree[KD].rs, tree[SC].rs, tree[SGA].rs, tree[AD].rs, tree[PG].rs);
	}
} 
void dfs (int x, int fa) {
	f[x][0] = fa;
	dep[x] = dep[fa] + 1;
	for (int i = 1; (1 << i) <= dep[x]; ++ i) {
		f[x][i] = f[f[x][i - 1]][i - 1];
	}
	if (x > 1) {
		root[x] = cnt + 1;
		update(1, n, c[x], root[fa], a[c[x]]);
	}
	for (int i = 0; i < G[x].size(); ++ i) {
		int nxt = G[x][i];
		if (nxt == fa) continue;
		dfs(nxt, x);
	}
}
int lca (int x, int y) {
	if (dep[x] > dep[y]) {
		swap (x, y);
	}
	for (int i = 19; i >= 0; -- i) {
		if (dep[f[y][i]] >= dep[x]) {
			y = f[y][i];
		}
	}
	if (x == y) {
		return x;
	}
	for (int i = 19; i >= 0; -- i) {
		if (f[x][i] != f[y][i]) {
			x = f[x][i], y = f[y][i];
		}
	}
	return f[x][0];
}
signed main () {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	mt19937 rnd(time(0));
	cin >> n;
	for (int i = 1; i < n; ++ i) {
		cin >> x >> y, G[x].push_back(y), G[y].push_back(x);
	}
	for (int i = 1; i <= n; ++ i) {
		cin >> c[i];
	}
	for (int i = 1; i <= n; ++ i) {
		a[i] = rnd();
	}
	cnt = 0;
	root[1] = 1; 
	build(1, n, 1);
	dfs(1, 0);  
	cin >> q;
	while (q --) {
		cin >> u1 >> v1 >> u2 >> v2;
		t1 = lca(u1, v1), s1 = f[t1][0];
		t2 = lca(u2, v2), s2 = f[t2][0];
		u1 = root[u1], v1 = root[v1], t1 = root[t1], s1 = root[s1];
		u2 = root[u2], v2 = root[v2], t2 = root[t2], s2 = root[s2];
		ans = Query(1, n, u1, v1, t1, s1, u2, v2, t2, s2);
		cout << ans - 1 << '\n';
	}
	return 0;
}
