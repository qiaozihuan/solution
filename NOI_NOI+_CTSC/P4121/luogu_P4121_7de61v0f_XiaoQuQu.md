给一个比较好懂的线段树套并查集的解法。

考虑让每一个线段树的叶子节点维护一整行，然后其他非叶子节点维护他所在区间的行的连通性，对于每一个线段树节点用两个并查集分别维护最上一行、最下一行的连通情况。

注意，我们这里说“连通情况”，是针对每一个节点所维护的行的区间的内部来说的，如下图的这种情况，虽然块 1 与块 2 在全图是连通的，但是对于我们当前考虑的范围他们却是分属于不同的连通块。

![image.png](https://zshfoj.com/file/2/4KtVRaHGP6DkMZ2.png)

对于一次 `pushup` 操作，整个大的区间连通情况，其实只用考虑上下两个小区间的合并的情况。

![image.png](https://zshfoj.com/file/2/qCwvytUNYPLbhjK.png)

如上图，我们挨个遍历**上区间的最后一行**与**下区间的第一行**，如果发现相邻的两个颜色相同，说明他们俩在最终的图里应该是一个连通块，就将他们两个合并。

对于修改操作，我们从线段树的根节点出发，一直遍历到修改的行的节点，然后暴力地更新路径上的每一个线段树的节点即可，由于我们最多遍历 $\log n$ 层，所以复杂度不会超过 $O(n\log n \alpha(n))$。

最终总时间复杂度 $O(mn\log n\cdot\alpha (n))$，其中 $\alpha (n)$ 是并查集单次修改的复杂度，为了代码简便可换用 $O(\log n)$ 的路径压缩实现。

```cpp
const int MAXN = 205;
struct _node {
	int bl, wh, ls, rs;
	int fu[MAXN], fd[MAXN];
} tr[MAXN << 2];
int a[MAXN][MAXN], n, fa[MAXN * MAXN], m;

int nod(int x, int y) {
	return (x - 1) * n + y;
}

void merge(int x, int y) {
	if (rand() & 1) fa[x] = y;
	else fa[y] = x;
}

int find(int x) {
	if (fa[x] == x) return x;
	else return fa[x] = find(fa[x]);
}

void pushup(int p) {
	int bl = 0, wh = 0, u = tr[lson].rs, d = tr[rson].ls;
	for (int i = 1; i <= n; ++i) tr[p].fu[i] = tr[lson].fu[i], tr[p].fd[i] = tr[rson].fd[i];
	for (int i = 1; i <= n; ++i) fa[tr[lson].fu[i]] = tr[lson].fu[i], fa[tr[lson].fd[i]] = tr[lson].fd[i];
	for (int i = 1; i <= n; ++i) fa[tr[rson].fu[i]] = tr[rson].fu[i], fa[tr[rson].fd[i]] = tr[rson].fd[i];
	for (int i = 1; i <= n; ++i) {
		if (a[u][i] == a[d][i]) {
			int x = find(tr[lson].fd[i]), y = find(tr[rson].fu[i]);
			if (x == y) continue;
			merge(x, y);
			if (a[u][i] == 0) ++wh;
			else ++bl;
		}
	}
	tr[p].bl = tr[lson].bl + tr[rson].bl - bl;
	tr[p].wh = tr[lson].wh + tr[rson].wh - wh;
	for (int i = 1; i <= n; ++i) tr[p].fu[i] = find(tr[p].fu[i]), tr[p].fd[i] = find(tr[p].fd[i]);
}

void build(int p, int l, int r) {
	tr[p].ls = l, tr[p].rs = r;
	if (l == r) {
		a[l][0] = -1;
		for (int i = 1; i <= n; ++i) tr[p].fu[i] = tr[p].fd[i] = fa[nod(l, i)] = nod(l, i);
		for (int i = 1; i <= n; ++i) {
			if (a[l][i] == 0) {
				if (a[l][i] == a[l][i - 1]) tr[p].fu[i] = tr[p].fd[i] = fa[nod(l, i)] = fa[nod(l, i - 1)];
				else ++tr[p].wh;
			}
			else {
				if (a[l][i] == a[l][i - 1]) tr[p].fu[i] = tr[p].fd[i] = fa[nod(l, i)] = fa[nod(l, i - 1)];
				else ++tr[p].bl;
			}
		}
		return;
	}
	build(lson, l, mid); build(rson, mid + 1, r);
	pushup(p);
}

void update(int p, int l, int r, int x) {
	if (l == r) {
		a[l][0] = -1; tr[p].wh = tr[p].bl = 0;
		for (int i = 1; i <= n; ++i) tr[p].fu[i] = tr[p].fd[i] = fa[nod(l, i)] = nod(l, i);
		for (int i = 1; i <= n; ++i) {
			if (a[l][i] == 0) {
				if (a[l][i] == a[l][i - 1]) tr[p].fu[i] = tr[p].fd[i] = fa[nod(l, i)] = fa[nod(l, i - 1)];
				else ++tr[p].wh;
			}
			else {
				if (a[l][i] == a[l][i - 1]) tr[p].fu[i] = tr[p].fd[i] = fa[nod(l, i)] = fa[nod(l, i - 1)];
				else ++tr[p].bl;
			}
		}
		return;
	}
	if (x <= mid) update(lson, l, mid, x);
	else update(rson, mid + 1, r, x);
	pushup(p);
}

void work() {
	cin >> n;
	for (int i = 1; i <= n; ++i) {
		for (int j = 1; j <= n; ++j) cin >> a[i][j];
	}
	build(1, 1, n);
	cin >> m;
	while (m--) {
		int x, y; cin >> x >> y;
		a[x][y] = !a[x][y]; // 暴力修改
		update(1, 1, n, x); // 重新计算路径上的连通性
		cout << tr[1].bl << ' ' << tr[1].wh << endl;
	}
}
```
