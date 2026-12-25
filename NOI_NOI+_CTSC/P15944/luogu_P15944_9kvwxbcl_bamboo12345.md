题意：给出若干个区间 $[l,r)$ 和每个区间的代价 $c$ 还有一个参数 $K$。你可以用 $c_i$ 的代价干掉区间 $i$，最后你要使得，假设我有一个这样的图：

- $i\to i+1$，边权为 $0$。

- $l_i\to r_i$，边权为 $1$。

这个图的最长路 $\le k$。求最小代价。

做法：

首先看得出来这是一个最长链的形式，我们可以把最长链用 dilworth 定理变成最小反链覆盖。

最小反链覆盖看起来很神人，但是其实画到图上，你会发现其实一条就是要求若干个区间他们的交不为空即可。我们要求这个东西至少能选 $k$ 条出来。

那么我们考虑枚举哪些点作为我的交集中的一个点，考虑 dp，$dp_{i}$ 代表最后选择的一个点为 $i$，最小代价是多少。转移就是枚举一个 $j$，然后把 $(j,i)$ 这内部的区间全部删掉即可，这个东西代价 $w$ 显然是满足四边形不等式的，所以答案是凸的，我们可以直接 wqs 把选 $k$ 个的限制扔掉，然后优化这个 dp 即可。

直接决策单调性因为要求 $w$ 会变成 $\log ^3n$，但是没必要这么傻，直接线段树上维护一下上一个转移点是 $j$ 的答案即可，复杂度 $O(n\log ^2 n)$。

代码：

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 1e5 + 5;
struct node {
	int val, cnt;
	friend node operator+(node x, node y) {
		return node{x.val + y.val, x.cnt + y.cnt};
	}
	friend bool operator<(node x, node y) {
		return (x.val != y.val ? x.val < y.val : x.cnt > y.cnt);
	}
	node() {
		val = 9e18, cnt = 0;
	}
	node(int X, int Y) {
		val = X, cnt = Y;
	}
} ;
struct Segtree {
	node tr[maxn << 2];
	int tag[maxn << 2];
	void pushup(int t) {
		tr[t] = min(tr[t << 1], tr[t << 1 | 1]);
	}
	void build(int l, int r, int t) {
		tr[t] = node(), tag[t] = 0;
		if(l == r)
			return ;
		int mid = l + r >> 1;
		build(l, mid, t << 1), build(mid + 1, r, t << 1 | 1);
	}
	void addtag(int t, int val) {
		tr[t].val += val; tag[t] += val;
	}
	void pushdown(int t) {
		addtag(t << 1, tag[t]);
		addtag(t << 1 | 1, tag[t]);
		tag[t] = 0;
	}
	void update(int l, int r, int x, int y, int t, int val) {
		if(x <= l && r <= y) {
			addtag(t, val);
			return ;
		}
		int mid = l + r >> 1;
		pushdown(t);
		if(x <= mid)
			update(l, mid, x, y, t << 1, val);
		if(mid < y)
			update(mid + 1, r, x, y, t << 1 | 1, val);
		pushup(t);
	//	cout << l << " " << r << " " << tr[t].val << " " << tr[t << 1 | 1].val << endl;
	}
	void modify(int l, int r, int pos, int t, node v) {
		if(l == r) {
			tr[t] = v;
			return ;
		}
		int mid = l + r >> 1;
		pushdown(t);
		if(pos <= mid)
			modify(l, mid, pos, t << 1, v);
		else
			modify(mid + 1, r, pos, t << 1 | 1, v);
		pushup(t);
	}
} tree;
node dp[maxn];
vector<pair<int, int> > vec[maxn];
int n, m, k;
bool chk(int x) {
	tree.build(0, n + 1, 1);
	dp[0] = node(0, 0);
	tree.modify(0, n + 1, 0, 1, dp[0]);
	for (int i = 1; i <= n + 1; i++) {
		for (int j = 0; j < vec[i].size(); j++)
			tree.update(0, n + 1, 0, vec[i][j].first - 1, 1, vec[i][j].second);
		dp[i] = tree.tr[1] + node(x, 1);
	//	cout << x << " " << dp[i].val << " " << dp[i].cnt << endl;
		tree.modify(0, n + 1, i, 1, dp[i]);
	}
	//cout << endl;
	return dp[n + 1].cnt >= k;
}
signed main() {
	cin >> n >> m >> k; k++;
	for (int i = 1; i <= m; i++) {
		int s, t, c; cin >> s >> t >> c;
		vec[t].push_back(make_pair(s, c));
	}
	int l = 0, r = 1e14;
	chk(0);
	while(l + 1 < r) {
		int mid = l + r >> 1;
		if(chk(mid))
			l = mid;
		else
			r = mid;
	}
	chk(l);
	cout << dp[n + 1].val - k * l << endl;
	return 0;
}
```
