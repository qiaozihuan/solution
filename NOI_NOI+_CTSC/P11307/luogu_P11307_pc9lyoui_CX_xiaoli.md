这是我学习 Boruvka 算法的第一道例题（虽然有亿点难），所以写一篇题解总结一下，就当成学习笔记吧。本题解为 **Boruvka 算法零基础入门**，请放心食用。

[题](https://www.luogu.com.cn/problem/P11307)意十分清晰，此处不再赘述。

前置知识：[最小生成树](https://www.luogu.com.cn/problem/P3366)、[并查集](https://www.luogu.com.cn/problem/P3367)、[线段树](https://www.luogu.com.cn/problem/P3372)，难度分别为普及、普及、普及+/提高-。

# 从 Prim 和 Kruskal 到 Boruvka

相信大家都学过最小生成树的两个基础算法。

- Prim 算法：类似 Dijkstra 算法，每次选择离已选出的节点最短的节点加入到生成树中，时间复杂度为 $O(n^2)$；
- Kruskal 算法：基于贪心算法和并查集，每次选择加入后不会形成环的边权最小的边加入到生成树中，时间复杂度为 $O(m\log m)$。

而 Boruvka 算法就是两者的结合体，**基本思路**如下：

- 初始状态下，生成树内没有边，每个点都是一个连通块（用并查集维护）。
- 接下来每一次操作，对于每一个连通块，选择一条从此连通块连接到其他连通块的最短边，加入边数组。
- 然后依次加入边数组里的边（若加入后会形成环则跳过，类似 Kruskal），记录成功加入多少条边。
- 如果加入的边数为 $0$ 则退出程序，否则执行下一轮操作。

这就是 Boruvka 算法的流程。之所以说是基本思路，是因为第二步找最短边的过程并没有一个固定的方案，需要看题目来想**怎么高效找连通块之间的最短边**，这也是 Boruvka 的难点。

这个算法的时间复杂度是多少呢？我们发现每个连通块都要往外连出一条边，最坏情况下 $n$ 个连通块中有 $n/2$ 对连通块，每个连通块的最短边都是它所在的点对中的另一个点，这样一次操作可以把 $n$ 个连通块减少为 $n/2$ 个，总共就要操作 $\log n$ 次。所以 Boruvka 的时间复杂度是：

$$O(\log n\times f(n,m))$$

其中 $f(n,m)$ 是为每个连通块选择最短边的算法的时间复杂度。

# 对于本题

本题没有给出具体的边，而是给定一个点 $x$ 与一个区间 $[l,r]$ 的点相连。那么我们就可以自然地想到，对于 $x$ 所在的连通块，它的连接到其他连通块的最短边就可以在 $x$ 到 $l$、$x$ 到 $l+1$、……、$x$ 到 $r$ 这些边中找，同样，$[l,r]$ 内的点 $y$ 所在连通块的最短边就可以用 $y$ 到 $x$ 的边更新。注意，如果**边所连接的两个点处于同一个连通块内**，那就不能选择它了，不然就会形成环。

本题中 $u$ 到 $v$ 的边权为 $p_u+p_v$，也就是说我们想要找到 $p_x+p_l,p_x+p_{l+1},\cdots,p_x+p_r$ 的最小值来更新 $x$ 所在的连通块的最短边，可以直接用**线段树**维护 $p$ 数组的区间最值。但是这里就有一个问题了：

> 如果**边所连接的两个点处于同一个连通块内**，那就不能选择它了，不然就会形成环。

怎么处理“边的两点不在同一个连通块内”这个要求呢？我们不妨思考，把线段树的 $x$ 节点对应的内容改成**与 $x$ 不在一个连通块里的点权最小值**。那么这样就会有一个问题：当我们进行 pushup 操作时，父节点并不单独对应某一个节点，而是记录一个区间内的数据。我们要使数据结构一定能查询到与 $x$ 不在一个连通块内的最小点权，最简单的办法就是**存储两个最小值**，分别是**一整段的点权最小值（最小值 $1$），和与刚才的最小值点不在一个连通块内的最小值（最小值 $2$）**。这样的话，我们如果发现 $[l,r]$ 区间的最小值 $1$ 与 $x$ 在同一个连通块内，就使用最小值 $2$，一定不与 $x$ 在同一连通块内，问题迎刃而解。对于数据的 pushup 合并操作，我们可以把左右儿子的 $4$ 个最小值放入一个数组，按值排序，这样最小的值肯定是父节点的最小值 $1$，剩余 $3$ 个最小值中与最小值 $1$ 不在一个连通块内且最小的值就是父节点的最小值 $2$。

现在，用从 $x$ 连出去的边更新 $x$ 的最短边已经可行，我们来考虑用这些边反向更新 $[l,r]$ 这些节点。对此我们可以这么考虑：对于节点 $u$，统计满足 $u\in[l_i,r_i]$ 的所有 $x_i$ 的 $p_{x_i}$ 的最小值 $1$ 和最小值 $2$，这样就可以像上一段那样找出 $u$ 的连到其他连通块的最短边。同样我们可以使用**线段树**，但是这里的主要操作不是 pushup，而是 pushdown，因为最终的数据总和在叶子节点上（即记录这个叶子节点对应的**单个**节点的两个最小值）。这里，对于每个 $x_i,l_i,r_i$，我们在线段树上的 $[l_i,r_i]$ 一段**涂抹**上 $x_i$ 的点权数据（写成伪代码就是 `insert(l[i], r[i], x[i])`，把这一段的数据用 $x_i$ 和它的点权更新）；接下来再从线段树的根进行一次总的 pushdown（把数据**涂抹均匀**），使得每个叶子节点都存储了符合要求且用所有有效数据更新过的两个最小值。接下来使用叶子节点的数据即可找到反向更新出的最短边。上一段操作完的线段树清空后可以继续使用，因为每次操作都要重新建树，不会影响时间复杂度。

事已至此，最难的思考部分都已经完成，接下来就是实现啦！

# 代码实现与细节

如果你还没理解上面的过程，下面是清晰明了的 AC 代码。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 1e5+5, inf = 0x3f3f3f3f3f3f3f3f;
int n, m, a[N];
struct Edge {
	int x, l, r;
} e[N];
int fa[N], siz[N], id[N], mnv[N], mnw[N], sum;	// id[i]，i在线段树上的叶子下标
struct Node {
	int w1, v1, p1, w2, v2, p2;	// 最小值和不在同一个连通块里的最小值
	Node(int _w1 = inf, int _v1 = -1, int _p1 = -1, int _w2 = inf, int _v2 = -1, int _p2 = -1) : w1(_w1), v1(_v1), p1(_p1), w2(_w2), v2(_v2), p2(_p2) {}
} tr[4 * N];
struct Nod {
	int w, v, p;
};
struct Edg {
	int u, v, w;
} mne[N];

int find(int x)
{
	return fa[x] == x ? x : fa[x] = find(fa[x]);
}

void clear(int u, int l, int r)	// 清空线段树
{
	tr[u] = Node(inf, -1, -1, inf, -1, -1);
	if (l == r) {
		return;
	}
	int mid = l + r >> 1;
	clear(2 * u, l, mid);
	clear(2 * u + 1, mid + 1, r);
}

Node pushup(Node u, Node v)	// 用v的最小值信息更新u
{
	Nod tmp[4] = {{u.w1, u.v1, u.p1}, {u.w2, u.v2, u.p2}, {v.w1, v.v1, v.p1}, {v.w2, v.v2, v.p2}};
	sort(tmp, tmp + 4, [](Nod x, Nod y) {
		return x.w < y.w;
	});
	Node ans(tmp[0].w, tmp[0].v, find(tmp[0].p), inf, -1, -1);
	if (tmp[1].v != -1 && find(tmp[1].p) != ans.p1) {
		ans.w2 = tmp[1].w;
		ans.v2 = tmp[1].v;
		ans.p2 = find(tmp[1].p);
	} else if (tmp[2].v != -1 && find(tmp[2].p) != ans.p1) {
		ans.w2 = tmp[2].w;
		ans.v2 = tmp[2].v;
		ans.p2 = find(tmp[2].p);
	} else if (tmp[3].v != -1 && find(tmp[3].p) != ans.p1) {
		ans.w2 = tmp[3].w;
		ans.v2 = tmp[3].v;
		ans.p2 = find(tmp[3].p);
	}
	return ans;
}

void build(int u, int l, int r)
{
	if (l == r) {
		id[l] = u;
		tr[u] = Node(a[l], l, find(l), inf, -1, -1);
		return;
	}
	int mid = l + r >> 1;
	build(2 * u, l, mid);
	build(2 * u + 1, mid + 1, r);
	tr[u] = pushup(tr[2 * u], tr[2 * u + 1]);
}

Nod query(int u, int l, int r, int v, int x, int y)	// 找 [x,y] 内与 v 不同连通块的最小 w
{
	if (x <= l && r <= y) {
		if (find(tr[u].p1) != find(v)) {
			return {tr[u].w1, tr[u].v1, tr[u].p1};
		}
		if (tr[u].v2 != -1 && find(tr[u].p2) != find(v)) {
			return {tr[u].w2, tr[u].v2, tr[u].p2};
		}
		return {inf, -1, -1};
	}
	int mid = l + r >> 1;
	Nod ans = {inf, -1, -1};
	if (x <= mid) {
		Nod ll = query(2 * u, l, mid, v, x, y);
		if (ll.w < ans.w) {
			ans = ll;
		}
	}
	if (y > mid) {
		Nod rr = query(2 * u + 1, mid + 1, r, v, x, y);
		if (rr.w < ans.w) {
			ans = rr;
		}
	}
	return ans;
}

void insert(int u, int l, int r, Node v, int x, int y)	// 给 [x,y] 覆盖 v
{
	if (x <= l && r <= y) {
		tr[u] = pushup(tr[u], v);
		return;
	}
	int mid = l + r >> 1;
	if (x <= mid) {
		insert(2 * u, l, mid, v, x, y);
	}
	if (y > mid) {
		insert(2 * u + 1, mid + 1, r, v, x, y);
	}
}

void pushdown(int u, int l, int r)	// 一次性从所有父节点下传信息
{
	if (l == r) {
		return;
	}
	tr[2 * u] = pushup(tr[2 * u], tr[u]);
	tr[2 * u + 1] = pushup(tr[2 * u + 1], tr[u]);
	int mid = l + r >> 1;
	pushdown(2 * u, l, mid);
	pushdown(2 * u + 1, mid + 1, r);
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);

	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	for (int i = 1; i <= m; i++) {
		cin >> e[i].x >> e[i].l >> e[i].r;
	}

	for (int i = 1; i <= n; i++) {
		fa[i] = i;
		siz[i] = 1;
	}

	while (true) {
		for (int i = 1; i <= n; i++) {
			mnv[i] = -1;
			mnw[i] = inf;
		}
		build(1, 1, n);	// 从 x 到 [l,r] 找最短边
		for (int i = 1; i <= m; i++) {
			Nod ans = query(1, 1, n, e[i].x, e[i].l, e[i].r);
			if (ans.v != -1) {
				int xx = find(e[i].x), yy = find(ans.v), w = a[e[i].x] + a[ans.v];
				if (mnw[xx] > w) {
					mnw[xx] = w;
					mnv[xx] = yy;
				}
			}
		}
		clear(1, 1, n);	// 从 [l,r] 到 x 找最短边
		for (int i = 1; i <= m; i++) {	// 涂抹
			insert(1, 1, n, {a[e[i].x], e[i].x, find(e[i].x), inf, -1, -1}, e[i].l, e[i].r);
		}
		pushdown(1, 1, n);	// 涂抹均匀
		for (int i = 1; i <= n; i++) {
			int u = id[i];	// i 在线段树上对应的节点
			Nod ans = {inf, -1, -1};
			if (tr[u].v1 != -1 && find(tr[u].p1) != find(i)) {
				ans = {tr[u].w1, tr[u].v1, tr[u].p1};
			} else if (tr[u].v2 != -1 && find(tr[u].p2) != find(i)) {
				ans = {tr[u].w2, tr[u].v2, tr[u].p2};
			}
			if (ans.v != -1) {
				int xx = find(i), yy = find(ans.v), w = a[i] + a[ans.v];
				if (mnw[xx] > w) {
					mnw[xx] = w;
					mnv[xx] = yy;
				}
			}
		}
		int idd = 0, cnt = 0;
		for (int i = 1; i <= n; i++) {	// 收集所有最短边
			if (mnv[i] != -1) {
				mne[++idd] = {i, mnv[i], mnw[i]};
			}
		}
		for (int i = 1; i <= idd; i++) {
			int xx = find(mne[i].u), yy = find(mne[i].v);
			if (xx != yy) {
				if (xx != yy) {
					if (siz[xx] > siz[yy]) {
						swap(xx, yy);
					}
					fa[xx] = yy;
					siz[yy] += siz[xx];
				}
				cnt++;	// 记录成功加入生成树的边
				sum += mne[i].w;
			}
		}
		if (cnt == 0) {
			break;
		}
	}
	
	cout << sum;

	return 0;
}
```

- 使用数组记录每个点对应的线段树叶子节点下标，这样就不用 $O(\log n)$ 来找到叶子了，方便用反方向边更新最短边。
- 记得开 long long。
- 线段树空间要开 $n\times4$。
- 如果一轮操作没有边更新，记得 break，不然死循环。

# 时间复杂度

这样的做法为什么能过？我们来分析一下。`build`、`clear`、`pushdown` 函数都是遍历整棵线段树，$O(n)$；对于每个 $x_i$ 执行 `insert`，$O(m\log n)$；用反向边更新最短边和加入边都是 $O(n)$，所以每轮操作的时间复杂度 $f(n,m)=n+m\log n$。总共要进行 $n\log n$ 轮操作，所以总的时间复杂度为 $O((n+m\log n)\times\log n)=O((n+m)\log^2n)$，可以通过 $n,m\le10^5$ 的数据。由于并查集使用了路径压缩和启发式合并，单次时间复杂度为 $O(α(n))$，几乎为常数，忽略不计。

[AC 记录](https://www.luogu.com.cn/record/296568503)，完结撒花！若本题解有助于君，恳留一赞！
