### 思路

实际上只需要一个代码。

首先我们注意力惊人然后可以发现这个题数据非常阴，$Y_i \neq Y_j$ 和 $E_i=E_j$ 这两个特殊性质**至少满足一个**。接下来分别讨论。

**对于满足 $Y_i \neq Y_j$ 的数据点**，我们相当于要求：

$$ans_i= S_i + \max_{Y_i-E_i\le Y_j < Y_i \wedge \lvert X_i-X_j\rvert\le E_i} ans_j$$

这就是一个 DAG DP，因为显然 $Y_j < Y_i$ 限制了此处使得**不可能有环**。

然后对于前一个条件 $Y_i-E_i\le Y_j < Y_i$，考虑根据 $Y_i$ 从小到大枚举 $i$，相当于把 $Y_i$ 当作**时间戳**，这样 $Y_i$ 是单调的，我们就可以把 $\{Y_i,ans_i\}$ 都存成一个**单调栈**，让 $Y_i-E_i$ 在单调栈里二分，来求出 $ans_i$ 的最大值。而对于后一个条件 $\vert X_i-X_j\rvert\le E_i$，可以发现我们能够转化为 $X_i-E_i \le X_j \le X_i+E_i$，这是一个对于**访问区间的限制**。随后不难想到把前文的单调栈放到线段树上，那就变为了**单点修改区间查询**的标准模板，就可以简单解决了。

（笔者这里采用了单调栈做法，刚需 $Y_i$ 从小到大，但是 $Y_i$ 从大到小应该也可以使用线段树套 set 存储所有值的方式暴力维护区间修改单点查询，有兴趣的读者可以自行尝试。）

请读者先理解以上部分。

**接着对于满足 $E_i=E_j$ 的数据点**，令 $E=E_i$。现在我们会出现环了，怎么办？我们先抛弃 $Y_i\neq Y_j$ 的情况，专注于这个环。

我们可以想到，在 $Y_i = Y_j$ 的两个点中，所有$\lvert X_i-X_{j}\rvert \le E$ 的点之间 都是一条双向边，也就是说在 $Y_i = Y_j$ 这个约束之下的所有点形成的连通块**必然是强连通**的。那此时我们的最优策略一定是把连通块内的所有点的 $S_i$ 全部拿上，并且这里面的每个点也都可以互相跳跃。我们尝试**把这样的一个连通块缩为一个点**。

可以考虑在以 $Y_i$ 和 $Y_j$ 为第一维升序排序的基础上以 $X_i$ 和 $X_j$ 的大小关系作为第二维升序排序，这样我们就可以用双指针的方式快速获得每一个连通块且**每一个连通块都会是一段连续的区间**。假设某一个连通块是区间 $[l,r]$，那也就表示 $\forall i \in [l,r), \lvert X_i-X_{i+1}\rvert \le E$。我们知道对于一个答案 $ans_i$ 都以两部分组成，$S_i$ 和过去序列的贡献。现在我们可以把 $[l,r]$ 中的所有 $S_i$ 合成为 $\sum _{x=l}^r S_x$，并将在线段树上查询的区间从 $[X_i-E,X_i+E]$ 改为 $[X_l-E,X_r+E]$。（不难发现我们可以做到覆盖这个区间内的所有点。）而最后，对于单点修改操作，我们可以暴力地进行 $r-l+1$ 次修改。这样，我们就把一个区间连通块的点**视为了一个点**，而时间复杂度则仍然是 $O(n)$。

不难发现对于满足 $Y_i \neq Y_j$ 的数据，我们把每一个点看作一个区间连通块也是对的，因此可以用同一个代码实现。时间复杂度 $O(n\log^2n)$。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ll (k<<1)
#define rr (k<<1|1)
#define eps 60000
int n, h, ans;
struct tree {
	int l, r;
	vector<pair<int, int>> d;
} t[1500005];
struct node {
	int x, y, s, e;
} a[300005];
inline bool cmp(node x, node y) {
	if (x.y == y.y) return x.x < y.x;
	return x.y < y.y;
}
void build(int k, int l, int r) {
	t[k].l = l, t[k].r = r;
	if (l == r) {
		return ;
	}
	int mid = (l + r) >> 1;
	build(ll, l, mid);
	build(rr, mid + 1, r);
	return ;
}
void update(int k, int p, int c, int g) {
	if (t[k].l > p || t[k].r < p) return ;
	while (!t[k].d.empty() && t[k].d.back().second < g) t[k].d.pop_back();
	t[k].d.emplace_back(c, g);
	if (t[k].l == t[k].r) return ;
	update(ll, p, c, g);
	update(rr, p, c, g);
}
int query(int k, int l, int r, int c) {
	if (l <= 0) l = 1;
	if (r >= 200000) r = 200000;
	if (t[k].l > r || t[k].r < l) return 0;
	if (t[k].l >= l && t[k].r <= r) {
		auto it = lower_bound(t[k].d.begin(), t[k].d.end(), make_pair(c, 0ll));
		if (it == t[k].d.end()) return 0;
		return it->second;
	}
	return max(query(ll, l, r, c), query(rr, l, r, c));
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> h;
	for (int i = 1; i <= n; i++) {
		cin >> a[i].x >> a[i].y >> a[i].s >> a[i].e;
		a[i].x += eps;
	}
	sort(a + 1, a + n + 1, cmp);
	build(1, 1, 200000);
	for (int i = 1; i <= n; i++) {
		if (a[i].y != a[i - 1].y) {
			int now = i;
			while (a[now + 1].y == a[now].y) now++;
			int sum = a[i].s, lst = i, maxa = 0;
			for (int j = i + 1; j <= now; j++) {
				if (a[j].x - a[j - 1].x <= a[i].e) {
					sum += a[j].s;
				} else {
					maxa = query(1, a[lst].x - a[i].e, a[j - 1].x + a[i].e, a[i].y - a[i].e);
					ans = max(ans, maxa + sum);
					for (int o = lst; o <= j - 1; o++) update(1, a[o].x, a[o].y, sum + maxa);
					sum = a[j].s, lst = j;
				}
			}
			maxa = query(1, a[lst].x - a[i].e, a[now].x + a[i].e, a[i].y - a[i].e);
			ans = max(ans, maxa + sum);
			for (int o = lst; o <= now; o++) update(1, a[o].x, a[o].y, sum + maxa);
		} else continue;
	}
	cout << ans;
	return 0;
}
```
