:::epigraph[]
我们常常可以用 LCT 维护生成树相关的问题，本题是一个很好的例子。
:::

本题要求我们维护边权，方法如下：

::::info[如何维护边权]

那么首先，我们要学会**拆点**。

我们知道，在 LCT 中没有固定的父子关系，所以无法直接维护边权。

所以把边建立为一个**虚点**，每次连接两个点时，都分别向该**虚点**连边，切断时就分别向该**虚点**断边即可。

我们接着将边权信息维护在表示边的**虚点**点权上。

作为区分，将正常点的点权设为特殊值（该值不可能出现在边权中）。
::::

边权有序会相对好做，所以首先将边权排序。

重边直接判掉，接下来讨论的都是边权升序且无重边的情况。

我们可以按照类似 Kruskal 的方式加边，所以越往后加入的边边权自然越大。

假定我们当前考虑到一条边 $(u,v,w)$，如果其没有构成环则直接加入即可。

那当其构成环了呢？我们就需要将原来的那条链上边权最小的那条边断掉，然后加入新的边。

最后判定原图是否构成生成树，若构成，当前的答案即为 $w-\min_{e \in \text{tree}}w_e$，尝试更新最优解即可。对于当前树上的最小边权，拿一个类似双指针的东西做就行了。

说明一下这样做的正确性。若原图还没有构成树，断掉的边小，总不差，因为还需加入更大的边使其成树；若其构成了树，我们需要加入更大的边，尝试其他方案，对于加入更大的边，断掉小的边，同样总不差。

简明地说明一下复杂度。

首先，对边排序 $O(m\log m)$。

显然的，当前维护的 LCT 上虽然有 $O(n+m)$ 个节点，而被我们做操作的总是一棵树，最多有 $O(n)$ 个节点。

那么，LCT 上操作单次复杂度为 $O(\log n)$，总共 $O(m)$ 次操作，总复杂度为 $O(m\log m+m\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 3e5+5;
int ch[N][2], fa[N], val[N], minn[N], rev[N], stk[N], q[N], vis[N];
inline int get(int x) {
	return ch[fa[x]][1] == x;
}
inline bool is_root(int x) {
	return ch[fa[x]][0] != x && ch[fa[x]][1] != x;
}
inline void pushup(int x) {
	minn[x] = x;
	if (ch[x][0] && val[minn[ch[x][0]]] < val[minn[x]])
		minn[x] = minn[ch[x][0]];
	if (ch[x][1] && val[minn[ch[x][1]]] < val[minn[x]])
		minn[x] = minn[ch[x][1]];
}
inline void pushdown(int x) {
	if (rev[x]) {
		swap(ch[x][0], ch[x][1]);
		if (ch[x][0])
			rev[ch[x][0]] ^= 1;
		if (ch[x][1])
			rev[ch[x][1]] ^= 1;
		rev[x] = 0;
	}
}
inline void rotate(int x) {
	int y = fa[x], z = fa[y];
	int k = get(x);
	if (!is_root(y))
		ch[z][get(y)] = x;
	fa[x] = z;
	ch[y][k] = ch[x][k ^ 1];
	if (ch[x][k ^ 1])
		fa[ch[x][k ^ 1]] = y;
	ch[x][k ^ 1] = y;
	fa[y] = x;
	pushup(y);
	pushup(x);
}
void splay(int x) {
	int top = 0, cur = x;
	while (!is_root(cur))
		stk[++top] = cur, cur = fa[cur];
	stk[++top] = cur;
	while (top)
		pushdown(stk[top--]);
	while (!is_root(x)) {
		int y = fa[x];
		if (!is_root(y)) {
			if (get(x) == get(y))
				rotate(y);
			else
				rotate(x);
		}
		rotate(x);
	}
}
void access(int x) {
	for (int y = 0; x; y = x, x = fa[x]) {
		splay(x);
		ch[x][1] = y;
		pushup(x);
	}
}
void make_root(int x) {
	access(x);
	splay(x);
	rev[x] ^= 1;
}
int find_root(int x) {
	access(x);
	splay(x);
	pushdown(x);
	while (ch[x][0])
		x = ch[x][0], pushdown(x);
	splay(x);
	return x;
}
void split(int x, int y) {
	make_root(x);
	access(y);
	splay(y);
}
void link(int x, int y) {
	make_root(x);
	if (find_root(y) != x)
		fa[x] = y;
}
void cut(int x, int y) {
	make_root(x);
	if (find_root(y) == x && fa[y] == x && !ch[y][0])
		fa[y] = ch[x][1] = 0, pushup(x);
}
struct edge {
	int u, v, w;
};
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	int n, m, cnt = 0, ans = 0x3f3f3f3f, l = 0, r = 0;
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		val[i] = 0x3f3f3f3f;
		pushup(i);
	}
	vector<edge>edges;
	edges.reserve(m + 1);
	edges.push_back({0, 0, 0});
	for (int i = 1; i <= m; i++) {
		int u, v, w;
		cin >> u >> v >> w;
		edges.push_back({u, v, w});
	}
	sort(edges.begin() + 1, edges.end(), [](const edge & a, const edge & b) {
		return a.w < b.w;
	});
	for (int i = 1; i <= m; i++) {
		val[n + i] = edges[i].w;
		pushup(n + i);
	}
	for (int i = 1; i <= m; i++) {
		int x = edges[i].u, y = edges[i].v;
		if (x == y)
			continue;
		if (find_root(x) != find_root(y)) {
			cnt++;
			link(x, n + i);
			link(n + i, y);
			q[r++] = i;
		} else {
			split(x, y);
			int o = minn[y] - n;
			cut(edges[o].u, o + n);
			cut(o + n, edges[o].v);
			vis[o] = 1;
			link(x, n + i);
			link(n + i, y);
			q[r++] = i;
		}
		if (cnt == n - 1) {
			while (vis[q[l]])
				l++;
			ans = min(ans, edges[i].w - edges[q[l]].w);
		}
	}
	cout << ans << '\n';
	return 0;
}
```
