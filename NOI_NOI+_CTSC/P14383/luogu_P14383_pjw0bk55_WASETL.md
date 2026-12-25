首先可以想到 $O(n^2)$ 的算法。当两个区间相交时不能放到一个栈中。设其中一个区间为 $x$，另一个区间为 $y$，则区间相交满足以下两个条件之一

- $A_x < A_y < B_x < B_y$
- $A_y < A_x < B_y < B_x$

连完边后，判定图是不是二分图。如果是，则给但个连通块内的点的分配方案为 $2$ 种。如果有 $c$ 个连通块，由于不同了连通块内的区间互不干涉，所以可以把单个的方案全部乘起来得到答案为 $2^c$。

但这边数过多，考虑优化。扫描线钦定 $B_x < B_y$，则只需要满足 $A_x < A_y < B_x$ 区间就相交。扫描 $y$ 时，我们可以将 $y$ 连向满足条件的 $x$。可以使用线段树维护右端点在某一个区间内的区间的左端点的最小值和这个最小值的区间的编号。不断找到这样的区间，连边，然后从线段树中删除，直到没有满足条件的区间为止。

在连边的过程中删除的区间只需要保留右端点最大的区间。设 $x$ 和 $z$ 都与 $y$ 相交，且 $B_x < B_z < B_y$。如果 $x$ 和 $z$ 相交，拥有 $x$ 和 $z$ 已经连边，则存在三元环，无解。否则 $x$ 包含在 $z$ 中。后面再来个 $k$ 与 $x$ 相交，则 $k$ 必与 $z$ 相交。由此可知删掉了 $x$ 不会影响连通性。

最后染色并判断方案是否合法。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod = 1e9 + 7;
const int N = 2e6 + 7;
pair<int, int> node[N << 2];
int head[N], ver[N << 1], nxt[N << 1], tot = 1, cnt, n;
ll ans = 1;
bool vis[N];
vector<int> c[2];
void addedge(int u, int v) {
	ver[++ tot] = v, nxt[tot] = head[u], head[u] = tot;
	ver[++ tot] = u, nxt[tot] = head[v], head[v] = tot;
}
void add(int p, int l, int r, int pos, pair<int, int> nd) {
	if(l == r) { node[p] = nd; return; }
	int mid = l + r >> 1;
	if(pos <= mid) add(p << 1, l, mid, pos, nd);
	else add(p << 1 | 1, mid + 1, r, pos, nd);
	node[p] = min(node[p << 1], node[p << 1 | 1]);
}
void del(int p, int l, int r, int pos) {
	if(l == r) { node[p] = {1e9, 0}; return ;}
	int mid = l + r >> 1;
	if(pos <= mid) del(p << 1, l, mid, pos);
	else del(p << 1 | 1, mid + 1, r, pos);
	node[p] = min(node[p << 1], node[p << 1 | 1]);
}
pair<int, int> ask(int p, int l, int r, int lq, int rq) {
	if(lq > rq) return {1e9, 0};
	if(lq <= l && rq >= r) return node[p];
	int mid = l + r >> 1;
	if(rq <= mid) return ask(p << 1, l, mid, lq, rq);
	if(lq > mid) return ask(p << 1 | 1, mid + 1, r, lq, rq);
	return min(ask(p << 1, l, mid, lq, rq), ask(p << 1 | 1, mid + 1, r, lq, rq));
}
pair<int, int> p[N];
void dfs(int u, int col) {
    c[col].push_back(u);
    vis[u] = 1;
    for(int i = head[u]; i; i = nxt[i])
        if(!vis[ver[i]]) dfs(ver[i], col ^ 1);
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	for(int i = 1; i < N * 4; i ++) node[i] = {1e9, 0};
	cin >> n;
	for(int i = 1; i <= n; i ++)
		cin >> p[i].first >> p[i].second;
	sort(p + 1, p + 1 + n, [](pair<int, int> pa, pair<int, int> pb) {
		return pa.second < pb.second;
	});
	for(int i = 1; i <= n; i ++) {
		pair<int, int> tmp;
		int pos = 0;
		while(1) {
			tmp = ask(1, 1, n * 2, p[i].first + 1, p[i].second - 1);
			if(tmp.first >= p[i].first) break; 
			if(!pos || p[pos].second < p[tmp.second].second) pos = tmp.second;
			addedge(tmp.second, i);
			del(1, 1, n * 2, p[tmp.second].second);
		}
		if(pos) add(1, 1, n * 2, p[pos].second, {p[pos].first, pos});
		add(1, 1, n * 2, p[i].second, {p[i].first, i});
	}
	for(int i = 1; i <= n; i ++) if(!vis[i]) dfs(i, 0), cnt ++;
	for(int k = 0; k < 2; k ++) {
	    for(int i = 1; i < N * 4; i ++) node[i] = {1e9, 0};
	    sort(c[k].begin(), c[k].end());
	    for(auto x : c[k]) {
	        if(ask(1, 1, n * 2, p[x].first + 1, p[x].second - 1).first < p[x].first) {
	            cout << 0;
	            return 0;
            }
            add(1, 1, n * 2, p[x].second, {p[x].first, x});
        }
    }
    while(cnt --) ans = ans * 2ll % mod;
    cout << ans;
	return 0;
} 
```
::::
