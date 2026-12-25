### [P17814 [ICPC 2019 Nanchang R] Tree ](https://www.luogu.com.cn/problem/P17814)题解。
### 前言：
起因是补完题回来发现同机房的巨佬在[[ICPC2019 Nanchang R] ICPC 2019 区域赛南昌站重现赛](https://www.luogu.com.cn/contest/366008)中未组队打了 rk43，~~我作为蒟蒻自然也想打~~，结果发现时间不够了，于是今天来补这道题，结果一眼看出解法：pbds + 启发式合并。
### 题目大意：
给出一棵 $n$ 个节点的树，要你求出满足下面条件的**有序点对**的个数：
- $x\neq y$；
- 第 $x$ 个顶点不是第 $y$ 个顶点的祖先；
- 第 $y$ 个顶点不是第 $x$ 个顶点的祖先；
- 连接这两个顶点的最短路径长度不超过 $k$；
- 取这两个顶点的最近公共祖先的权值，记作 $v_z$，$v_x+v_y=2v_z$。
### 做法：
我们注意到与答案有关的点 $x,y,z$ 只和子树有关，为什么呢？
1. $x,y$ 不能有父子关系，由此得出他们不能在同一条链上，则它们必然可以在子树之间统计出。
2. $z$ 为 $x,y$ 的最近公共祖先，因此 $x,y$ 两棵子树合并时的当前节点必然是他们的最近公共祖先。

由此可以得出我们可以启发式合并，每次从下向上合并即可求出所有答案。

### 实现细节：
题目中有两个限制：
1. $v_x+v_y=2v_z$；
2. $dep_x+dep_y-2dep_z \le k$。

两个限制看起来不可做但我们可以仔细思考一下。

考虑以 $v$ 为第一关键字，$dep$ 为第二关键字进行排序，我们发现事实上是可以一起求的，于是直接上 pb_ds 进行合并即可。

::::success[AC Code]
```
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define mp(a, b) make_pair(a, b)
#define pr pair<int, int>
#define fir first
#define sec second
#define pb push_back
#define iosfst ios::sync_with_stdio(false);cin.tie(0), cout.tie(0)
using namespace std;
using namespace __gnu_pbds;
const int N = 1e5 + 10, inf = 1e9;
int n, k, a[N], dep[N];
long long ans;
struct node{
	int first, second, id;
};
bool operator < (node a, node b) {
	if (a.fir != b.fir) return a.fir < b.fir;
	if (a.sec != b.sec) return a.sec < b.sec;
	return a.id < b.id;
}
vector<int> G[N];
tree<node, null_type, less<node>, rb_tree_tag, tree_order_statistics_node_update> tr[N], h;
void dfs(int p, int fa) {
	dep[p] = dep[fa] + 1;
	lop (i, 0, G[p].size()) {
		int to = G[p][i];
		if (to == fa) continue;
		dfs(to, p);
	}
	return;
}
void merge(int x, int y) {
	if (tr[x].size() == 0) {
		tr[x].join(tr[y]);
		return;
	}
	if (tr[y].size() > tr[x].size()) {
		h.join(tr[x]);
		tr[x].join(tr[y]);
		tr[y].join(h);
	}
	//tr[y] -> tr[x]
	//v[x] * 2 = v[y] + v[t]
	for (auto t : tr[y]) {
		int val = t.fir, dp = t.sec, id = t.id;
		//dp + dep[?] - 2 * dep[x] <= k
		//dep[?] <= k + 2 * dep[x] - dp
		int md = 2 * a[x] - val;
		if (md < 0) break;
//		if (k + 2 * dep[x] - dp <= 0) continue;
		node L = {md, 0, 0};
		node R = {md, k + 2 * dep[x] - dp, inf};
		int cnt = tr[x].order_of_key(R) - tr[x].order_of_key(L);
		if (cnt < 0) cnt = 0;
//		cout << cnt;
//		cout << tr[x].order_of_key(L) << ' ' << tr[x].order_of_key(R) << '\n';
		ans += cnt;
	}
	for (auto t : tr[y]) tr[x].insert(t);
	tr[y].clear(); 
	return;
}
void dfs2(int p, int fa) {
	lop (i, 0, G[p].size()) {
		int to = G[p][i];
		if (to == fa) continue;
		dfs2(to, p);
		merge(p, to);
	}
	tr[p].insert({a[p], dep[p], p});
	return;
}
signed main() {
	iosfst;
    cin >> n >> k;
    rep (i, 1, n) cin >> a[i];
    rep (u, 2, n) {
    	int v; cin >> v;
    	G[u].pb(v), G[v].pb(u);
	}
	dfs(1, 0);
	dfs2(1, 0);
	cout << ans * 2 << '\n';
	return 0;
}

```
::::
