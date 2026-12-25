### 思路
要求 $a \to b$ 的路径上最小的边权最大，不难想到，我们肯定是去修改 $v$ 最小的几段路径，我们考虑去找到一个值，然后去升级所有 $v$ 小于等于这个值的路径，使得花费的价值小于 $e$，贪心可知这是最优答案。对于这个值，我们可以在树上主席树上二分。考虑求出了这个值，但是他并不一定是真正的答案，因为有可能有升级后的道路还是小于这个值，我们考虑拿这个值跟路径上所有道路的 $s$ 值取个最小值就是真正的答案。证明：如果 $s$ 最小值不在被升级的道路上，则 $s$ 最小值大于我们二分到的值，此时跟二分到的值取最小值是正确答案，否则被升级过的话取最小值也是正确答案。

实现没有写过树上主席树的可以先去写[这题](https://www.luogu.com.cn/problem/P2633)。
### 代码
```cpp
#include<ext/pb_ds/assoc_container.hpp>
#include<bits/stdc++.h>
#define ll long long

using namespace std;

const int N = 1e5 + 1;

int n, q, fa[N][17], dep[N], w[N][17], rot[N], idx, ans, ss[N], tot, book[N], V;

__gnu_pbds::gp_hash_table <int, int> mp;

struct Node {
	int to, v, c, s;
};

vector <Node> a[N];

struct node {
	int ls, rs;
	ll sum;
} tr[N * 21];

#define ls(p) (tr[p].ls)
#define rs(p) (tr[p].rs)
#define mid (l + r >> 1)

void Push_Date(int p, int las, int l, int r, int k, int val) {
//	cout << "qwq " << p << ' ' << las << ' ' << l << ' ' << r << ' ' << k << ' ' << val << '\n';
	
	tr[p] = tr[las];
	tr[p].sum += val;
	
	if(l == r) {
		return;
	}
	
	if(k > mid) {
		rs(p) = ++ idx;
		Push_Date(rs(p), rs(las), mid + 1, r, k, val);
	}
	else {
		ls(p) = ++ idx;
		Push_Date(ls(p), ls(las), l, mid, k, val);
	}
}

void dfs(int p, int f) {
//	cout << "qwq " << p << ' ' << f << '\n';
	
	for(int i = 1; i < 17; i ++) {
		fa[p][i] = fa[fa[p][i - 1]][i - 1];
		w[p][i] = min(w[p][i - 1], w[fa[p][i - 1]][i - 1]);
	}
	
	for(auto it : a[p]) {
		if(it.to == f) {
			continue;
		}
		
		dep[it.to] = dep[p] + 1;
		fa[it.to][0] = p;
		w[it.to][0] = it.s;
		rot[it.to] = ++ idx;
		Push_Date(rot[it.to], rot[p], 1, V, mp[it.v], it.c);
		dfs(it.to, p);
	}
}

__inline__ int LCA(int x, int y) {
	if(dep[x] > dep[y]) {
		swap(x, y);
	}
	
	for(int i = 16; i >= 0; i --) {
		if(dep[fa[y][i]] >= dep[x]) {
			ans = min(ans, w[y][i]);
			y = fa[y][i];
		}
	}
	
	if(y == x) {
		return x;
	}
	
//	ans = min(ans, w[y][0]);
//	y = fa[y][0];
	
	for(int i = 16; i >= 0; i --) {
		if(fa[x][i] != fa[y][i]) {
			ans = min(ans, min(w[x][i], w[y][i]));
			x = fa[x][i], y = fa[y][i];
		}
	}
	
	ans = min(ans, min(w[x][0], w[y][0]));
	
	return fa[x][0];
}

int Query(int p1, int p2, int las, int l, int r, ll k) {
	if(l == r) {
		return book[l];
	}
	
	if(!p1 && !p2) {
		return book[r];
	}
	
	ll Sum = tr[ls(p1)].sum + tr[ls(p2)].sum - 2 * tr[ls(las)].sum;
	
	if(Sum > k) {
		return Query(ls(p1), ls(p2), ls(las), l, mid, k);
	}
	else {
		return Query(rs(p1), rs(p2), rs(las), mid + 1, r, k - Sum);
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	
	for(int i = 1; i < n; i ++) {
		int x, y, v, c, s;
		cin >> x >> y >> v >> c >> s;
		ss[++ tot] = v;
		a[x].push_back({y, v, c, s});
		a[y].push_back({x, v, c, s});
	}
	
	ss[++ tot] = 1e9;
	
	sort(ss + 1, ss + tot + 1);
	
	for(int i = 1; i <= tot; i ++) {
		if(ss[i] != ss[i - 1]) {
			mp[ss[i]] = ++ V;
			book[V] = ss[i];
		}
	}
	
	dep[1] = 1;
	dfs(1, 0);
	
	cin >> q;
	
	for(int i = 1; i <= q; i ++) {
		int u, v;
		ll e;
		ans = 1e9;
		cin >> u >> v >> e;
		int lca = LCA(u, v);
		cout << min(ans, Query(rot[u], rot[v], rot[lca], 1, V, e)) << '\n';
	}
	
	return 0;
}
```
