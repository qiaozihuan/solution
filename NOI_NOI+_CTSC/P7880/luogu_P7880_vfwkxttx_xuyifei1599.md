前言：LCT 牛逼

对于当前扫描到的右端点 $r$，我们需要找出所有能够与其构成 LCA 的左端点所能提供的最优贡献。具体来说，当我们在树上考虑节点 $r$ 到根节点的路径时，路径上的每一个节点 $u$ 都有可能成为 $r$ 与先前扫描过的某个节点 $c$ 且满足 $c \le r$ 的最近公共祖先。为了让这个 LCA 节点 $u$ 在未来的查询中尽可能多地被包含，我们希望在所有以 $u$ 为 LCA 且右节点为 $r$ 的点对 $(c, r)$ 中，左端点 $c$ 的值越大越好。这是因为对于任何包含在区间 $[l, r]$ 内的询问，只要满足 $l \le c$，点对 $(c, r)$ 就会被完整包含在询问内，节点 $u$ 就会被标记为合法的 LCA，进而贡献它的高度。如果同一个高度在多个不同的 LCA 处被标记，我们只需要保留能够使得左端点 $c$ 极大的那个记录即可。

为了高效维护这一过程，我们可以借助 LCT 核心操作 `access` 的优秀性质。在 LCT 的工作机制中，`access(r)` 的本质是将 $r$ 到树根的路径全部变更为实边（实链）。如果在执行 `access(r)` 时，某个节点 $u$ 上的实边发生了切换（即 $u$ 原本连向旧子树的实边被断开，改为了连向包含 $r$ 方向的新子树），这就意味着 $u$ 原本的实子树中包含了更早前被 `access` 过的节点。而且，由于我们是严格按照节点编号 $1$ 到 $n$ 的顺序依次执行 `access` 的，那个旧实子树中最后一次被访问的节点，必然是该分支下编号最大的节点。此时节点 $u$ 恰好就是这个最大节点与当前节点 $r$ 的 LCA。

基于这个原理，我们可以在 LCT 的 Splay 树中额外维护一个信息，即每条实链底端的真实节点编号。在 Splay 树中，由于节点是严格按照树深度作为关键字进行排序的，一条实链最底部的节点，恰好对应其所在 Splay 子树中最靠右的那个节点（也就是中序遍历的最后那个节点）。我们在执行 Splay 的 `pushup` 操作时，始终将当前子树的最右侧节点编号向上传递即可。当 `access(r)` 沿着路径向上经过节点 $u$ 并发生实子树切换时，我们将被断开的原来那棵实子树对应的底部节点编号 $c$ 提取出来，这样我们就得到了一对新的极大 LCA 贡献：某种高度可以通过最新的右端点 $r$ 以及左端点 $c$ 被凑出来。此外不要忘记，由于允许 $x = y$，节点 $r$ 本身也是一对合法的 LCA，对应左端点为 $r$，高度为其自身的高度。

得到这批高度与极大左端点的对应关系后，问题就完全转化为了经典的一维坐标“数颜色”或者“区间种类统计”问题。对于树上出现的每一种不同的高度 $H$ 由于高度数值可能很大或者出现负数，可以提前将其离散化为编号，我们在全局开一个数组记录该高度目前能够匹配的“最大有效左端点”。当通过 LCT 截获到一个高度 $H$ 以及对应的左端点 $c$ 时，如果 $c$ 严格大于目前记录的最大左端点，我们就对该记录进行更新。

为了能够快速统计满足条件的种类数，我们可以利用一个树状数组来维护所有高度最大左端点的分布频率。每当某个高度的记录由旧的左端点更新为新的左端点 $c$ 时，我们在树状数组中将旧位置对应的值减去 $1$，并在新位置 $c$ 处加上 $1$。由于树状数组维护的是“每个下标作为某个高度最优左端点”的出现次数，当我们在处理完右端点为 $r$ 的所有 LCT 结构更新后，就可以立刻回答所有右端点恰好为 $r$ 的询问。对于询问 $[l, r]$，只需要利用树状数组查询区间 $[l, r]$ 的和，即求出前缀和 $query(n) - query(l - 1)$，这就等价于统计了有多少种高度的最优左端点大于等于 $l$，此结果即为该询问的答案。

总结整套算法的流程，首先通过一遍广度优先搜索求出各点到根节点的路径高度并记录父子关系，并将高度去重离散化。之后将询问离线并按右端点挂载。接着从 $1$ 到 $n$ 扫描每个节点，依次单独贡献自己、执行 `access` 并收集虚实边切换时的最大左端点以更新树状数组，最后回答挂在该节点上的所有询问。借助 LCT `access` 操作的均摊复杂度和树状数组单次操作的对数级别复杂度，处理所有边的切换与统计总共只需 $O(n \log n)$ 的时间，查询处理的时间为 $O(q \log n)$，因此总时间复杂度为 $O((n + q) \log n)$，空间复杂度为 $O(n + q)$，可以极其优秀且没有递归爆栈风险地解决此题。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct Node {
	int x, id;
};
int n, q, tree[100005], ans[500005], h[100005], que[100005], head, tail;
bool mark[100005];
vector<Node> query[100005];
vector<pair<int, int>> v[100005];
int lowbit(int x) {
	return x & (-x);
}
void change(int x, int y) {
	for (; x <= n; x += lowbit(x)) {
		tree[x] += y;
	}
}
int get(int x) {
	int res = 1;
	for (; x; x -= lowbit(x)) {
		res += tree[x];
	}
	return res;
}
int f[100005], ch[100005][2], rt[100005], id[100005], num[100005];
bool is_root(int x) {
	return ch[f[x]][0] != x && ch[f[x]][1] != x;
}
void pushup(int x) {
	if (ch[x][1]) {
		rt[x] = rt[ch[x][1]];
	} else {
		rt[x] = x;
	}
}
void rotate(int x) {
	int y = f[x], z = f[y], k = (ch[y][1] == x);
	if (!is_root(y)) {
		ch[z][ch[z][1] == y] = x;
	}
	f[x] = z;
	ch[y][k] = ch[x][k ^ 1];
	if (ch[x][k ^ 1]) {
		f[ch[x][k ^ 1]] = y;
	}
	ch[x][k ^ 1] = y;
	f[y] = x;
	pushup(y);
	pushup(x);
}
void splay(int x) {
	while (!is_root(x)) {
		int y = f[x], z = f[y];
		if (!is_root(y)) {
			if ((ch[y][1] == x) ^ (ch[z][1] == y)) {
				rotate(x);
			} else {
				rotate(y);
			}
		}
		rotate(x);
	}
}
void updata(int x, int y) {
	if (y > num[x]) {
		if (num[x] > 0) {
			change(num[x], -1);
		}
		num[x] = y;
		change(num[x], 1);
	}
}
void access(int x) {
	for (int y = 0; x; y = x, x = f[x]) {
		splay(x);
		if (ch[x][1]) {
			updata(id[x], rt[ch[x][1]]);
		}
		ch[x][1] = y;
		pushup(x);
	}
}
signed main() {
	freopen("alley.in", "r", stdin);
	freopen("alley.out", "w", stdout);
	ios_base::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i < n; i ++) {
		int x, y, z;
		cin >> x >> y >> z;
		v[x].push_back({y, z});
		v[y].push_back({x, z});
	}
	head = 1;
	que[++tail] = 1;
	mark[1] = true;
	while (head <= tail) {
		int u = que[head];
		head ++;
		for (auto i : v[u]) {
			if (!mark[i.first]) {
				mark[i.first] = true;
				f[i.first] = u;
				h[i.first] = h[u] + i.second;
				que[++tail] = i.first;
			}
		}
	}
	vector<int> lsh;
	for (int i = 1; i <= n; i ++) {
		lsh.push_back(h[i]);
	}
	sort(lsh.begin(), lsh.end());
	lsh.erase(unique(lsh.begin(), lsh.end()), lsh.end());
	for (int i = 1; i <= n; i ++) {
		id[i] = lower_bound(lsh.begin(), lsh.end(), h[i]) - lsh.begin() + 1;
		rt[i] = i;
		// cerr << rt[i] << " ";
	}
	for (int i = 1; i <= q; i ++) {
		int x, y;
		cin >> x >> y;
		query[y].push_back({x, i});
	}
	for (int i = 1; i <= n; i ++) {
		updata(id[i], i);
		access(i);
		for (auto j : query[i]) {
			ans[j.id] = get(i) - get(j.x - 1);
		}
		// for (int j = 1; j <= n; j ++) {
		// 	cerr << f[i] << " " << ch[j][0] << " " << ch[j][1] << "\n";
		// }
		// cerr << "-------------------------------\n";
	}
	for (int i = 1; i <= q; i ++) {
		cout << ans[i] << "\n";
	}
	cerr << "Time elapsed: " << 1.0 * clock() / CLOCKS_PER_SEC << " s.\n";
	return 0;
}
```
