## 思路分析

正好把圆方树的整理写了。显然就是一个狭义圆方树求仙人掌上两点之间的距离的板子题。

先说一下什么是仙人掌：仙人掌就是一种特殊的图，满足每一个边最多在一个简单环上。

我们会使用倍增 LCA 和树上前缀和来快速的求解树上的两点之间的距离。那如果我们可以将这个图转变成一棵树的话是不是就做完了？

狭义圆方树就干了这么一点事。

那我们想一想这个圆方树都要处理一些什么呢？显然，成环的地方就是我们要重点考虑的。正是这些环，使得原先的图不是树。

我们考虑如下结构：

![](https://www.helloimg.com/i/2025/05/17/6827f86266d29.png)

肉眼可见的，我们通过添加一个点使得一个环变成了一个菊花一样的东西。

但是这样做有用吗？这样似乎并没有办法处理距离啊！

错了，我们处理完后一定是一棵树。而树上除了根以外别的点都一定是有父节点的。只要我们指定一个圆点为根节点，那每一个这样的环都会有一个最靠上的节点。

我们把这个节点视为这个环的起点，像任意方向绕着环转一圈，并把每个点的“距离”标记为第一次遇到他时走过的路程。

接下来，我们把环的起点到这个环的方点的边权设置为 $0$，把这个环的方点到其他点的权值设为本环的起点到那个点的**最短路的长度**。

这意味着我们还需要处理这个环的长度。因为最短路是这个点的“距离”和环长减去“距离”的最小值。就像这样：

![](https://www.helloimg.com/i/2025/05/17/6827fce24eb9d.png)

看到这里，你可以停下来思考一下怎么去维护此题的答案了。

---

建出来了树了之后，分成两种大的情况：

第一种：两个点的 LCA 是一个圆点。这种情况相当的好，答案就是两个点在树上的距离。

第二种：两个点的 LCA 是一个方点。

这意味着这两个点不停往上跳，最后跳到了一个环的不同的两个点上。这时候我们要处理出二者在环上的最小距离。

于是我们之前记录的信息就发挥作用了。两个点之间有两个不同的种路径，一种是按照“距离”的行走方向的那段弧，长度为二者的“距离”的差，另一种是走另一段弧，长度是环长减第一种的长度。

至此，狭义圆方树求仙人掌上两点之间的距离讲解完毕。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node {
	int p, v, id;
	node(int pi = 0, int vi = 0, int ii = 0) :
		p(pi), v(vi), id(ii) { }
}; vector<node>son[10005], nsn[20005];
int n, m, k, cnt, dfn[20005], low[20005], cln[20005], dp[20005];
int f[20005][16], v[20005], fe[20005], d[20005], vcn, dis[20005], fl, fr;
inline void tmin(int& l, int r) { (l > r) && (l = r); }
inline void mkcir(int ep, int sp, int sv) {
	for (int p = sp; p != ep; p = f[p][0]) d[p] = sv, sv += v[p];
	d[ep] = cln[ep] = sv; nsn[ep].emplace_back(++vcn);
	for (int p = sp; p != ep; p = f[p][0])
		cln[p] = sv, nsn[vcn].emplace_back(p, min(d[p], sv - d[p]));
}
inline void tarjan(int p, int id) {
	dfn[p] = low[p] = ++cnt;
	for (const node& sp : son[p])
		if (!dfn[sp.p]) {
			f[sp.p][0] = p; v[sp.p] = sp.v; fe[sp.p] = sp.id;
			tarjan(sp.p, sp.id), tmin(low[p], low[sp.p]);
			if (dfn[p] < low[sp.p]) nsn[p].emplace_back(sp.p, sp.v);
		}
		else if (id != sp.id) tmin(low[p], dfn[sp.p]);
	for (const node& sp : son[p])
		if (dfn[p] < dfn[sp.p] && fe[sp.p] != sp.id)
			mkcir(p, sp.p, sp.v);
}
inline void dfs(int p, int fa) {
	f[p][0] = fa; dp[p] = dp[fa] + 1;
	for (int i = 1;i <= 15;++i)
		f[p][i] = f[f[p][i - 1]][i - 1];
	for (const node& sp : nsn[p])
		dis[sp.p] = dis[p] + sp.v, dfs(sp.p, p);
}
inline int lca(int l, int r) {
	if (dp[l] < dp[r]) swap(l, r);
	for (int i = 15;i >= 0;i--)
		(dp[f[l][i]] >= dp[r]) && (l = f[l][i]);
	if (l == r) return l;
	for (int i = 15;i >= 0;i--)
		(f[l][i] != f[r][i]) && (l = f[l][i], r = f[r][i]);
	return fl = l, fr = r, f[l][0];
}
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> m >> k; vcn = n;
	for (int i = 1, l, r, v;i <= m;++i)
		cin >> l >> r >> v,
		son[l].emplace_back(r, v, i),
		son[r].emplace_back(l, v, i);
	tarjan(1, 0); dfs(1, 0);
	for (int i = 1, l, r, la;i <= k;++i)
		if (cin >> l >> r, (la = lca(l, r)) > n) {
			int lln = abs(d[fl] - d[fr]), rln = cln[fl] - lln;
			cout << (dis[l] - dis[fl]) + (dis[r] - dis[fr]) + min(lln, rln) << endl;
		}
		else cout << dis[l] + dis[r] - dis[la] * 2 << endl;
}
```

同学提出了一个问题，我觉得有必要讲一下：一个点有可能会在多个环里，为什么我们不需要记录这个点在每一个环中的“距离”和环长？

我们想一下我们询问的过程：首先如果 LCA 就是圆点的话那没什么影响，如果是方点的话那才会用到“距离”和环长。但是很显然，一个环的起点是骑在这个方点的上面的，也就是我们永远也不会用到一个环的起点在这个环上的信息。

而很显然，我们在建树的过程中，一个点永远也不会成为多个环的“终点”，而且最后一次处理这个点就是在他是“终点”的那棵树上。故不需要记录一个点在每个环上的信息。
