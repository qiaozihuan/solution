类似题：[P4121](https://www.luogu.com.cn/problem/P4121)，[CF811E](https://www.luogu.com.cn/problem/CF811E)，[P3300](https://www.luogu.com.cn/problem/P3300)。

注意到 $m\le 10$。考虑按行建线段树，线段树上每个节点维护行 $l,mid,mid+1,r$ 上的点构成的并查集。一个节点上只维护 $\mathcal O(m)$ 个信息，因此不会炸。

对于本题，还需要维护：每个连通块的大小 $cnt$、每个连通块的点权和 $sum$、所有点的点权和 $all$。在 pushup 时，左右儿子的边界恰好就是 $l,mid,mid+1,r$。因此先把左右儿子的并查集放到一起，然后找到所有 $c_{mid,x}=c_{mid+1,x}$ 的位置，将这两个位置合并，顺便维护 $cnt,sum$ 即可。

操作一只需要找到叶子，暴力修改后再 pushup 上来。操作四是线段树基础操作。

操作二三是类似的。我们先找到行 $x$ 对应的叶子节点，然后暴力往祖先跳，跳到第一个**边界上不存在点与 $(x,y)$ 连通**的节点。此时这个点的第 $mid,mid+1$ 行上一定存在一个点与 $(x,y)$ 连通（否则在这个点之前就会停下），因此这个点一定完整存储了 $(x,y)$ 所在连通块的信息，直接调用即可。对于操作三直接输出和，操作二直接打懒标记。

实现上为了方便，每个线段树节点维护一个数组 $up$，表示当前节点中某个连通块的代表元 $x$，在父节点中对应的连通块的代表元为 $up_x$。其它不是代表元的 $x$ 都有 $up_x=0$。这个 $up$ 非常有用，具体可以看代码。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef unsigned int uint;

const int N = 1.5e5 + 10;

int n, m, q, c[N][11], pos[N];
uint a[N][11];

struct Node {
	int l, r;
	int p[41], cnt[41];
	uint sum[41], all, tag[41];
	int up[41];
	bool flg;
	
	void clear() {
		for (int i = 1; i <= 4 * m; ++ i ) {
			p[i] = i, cnt[i] = sum[i] = tag[i] = up[i] = 0;
		}
		flg = all = 0;
	}
}tr[N << 2];

int find(int u, int x) {
	return tr[u].p[x] == x ? x : tr[u].p[x] = find(u, tr[u].p[x]);
}

void merge(int u, int x, int y) {
	x = find(u, x), y = find(u, y);
	if (x == y) return;
	if (tr[u].cnt[x] > tr[u].cnt[y]) swap(x, y);
	tr[u].cnt[y] += tr[u].cnt[x], tr[u].sum[y] += tr[u].sum[x];
	tr[u].cnt[x] = tr[u].sum[x] = 0;
	tr[u].p[x] = y;
}

void pushup(int u) {
	const int ls = u << 1, rs = u << 1 | 1;
	int mid = tr[ls].r;
	
	assert(!tr[u].flg);
	tr[u].clear();
	tr[u].all = tr[ls].all + tr[rs].all;
	for (int i = 1; i <= 4 * m; ++ i ) tr[ls].up[i] = tr[rs].up[i] = 0;
	
	for (int i = 1; i <= 2 * m; ++ i ) {
		int t = i <= m ? i : i + 2 * m;
		int d = tr[ls].p[t];
		if (!tr[ls].up[d]) {
			tr[u].sum[i] = tr[ls].sum[d], tr[u].cnt[i] = tr[ls].cnt[d];
			tr[ls].up[d] = i;
		}
		tr[u].p[i] = tr[ls].up[d];
	}
	for (int i = 1; i <= 2 * m; ++ i ) {
		int t = i <= m ? i : i + 2 * m;
		int d = tr[rs].p[t];
		if (!tr[rs].up[d]) {
			tr[u].sum[i + 2 * m] = tr[rs].sum[d], tr[u].cnt[i + 2 * m] = tr[rs].cnt[d];
			tr[rs].up[d] = i + 2 * m;
		}
		tr[u].p[i + 2 * m] = tr[rs].up[d];
	}
	
	for (int i = 1; i <= m; ++ i )
		if (c[mid][i] == c[mid + 1][i]) {
			merge(u, i + m, i + 2 * m);
		}
	
	for (int i = 1; i <= 4 * m; ++ i ) tr[u].p[i] = find(u, i);
	for (int i = 1; i <= 4 * m; ++ i ) {
		if (tr[ls].up[i]) tr[ls].up[i] = tr[u].p[tr[ls].up[i]];
		if (tr[rs].up[i]) tr[rs].up[i] = tr[u].p[tr[rs].up[i]];
	}
}

void calc(int u, int x, uint y) {
	if (!y) return;
	tr[u].tag[x] += y;
	tr[u].sum[x] += tr[u].cnt[x] * y;
	tr[u].all += tr[u].cnt[x] * y;
	tr[u].flg = 1;
}

void pushdown(int u) {
	if (!tr[u].flg) return;
	
	const int ls = u << 1, rs = u << 1 | 1;
	
	long long state = 0;
	for (int i = 1; i <= 2 * m; ++ i ) {
		int x = tr[ls].p[i <= m ? i : i + 2 * m];
		if (!(state >> x & 1)) {
			state |= 1ll << x;
			calc(ls, x, tr[u].tag[tr[ls].up[x]]);
		}
	}
	state = 0;
	for (int i = 1; i <= 2 * m; ++ i ) {
		int x = tr[rs].p[i <= m ? i : i + 2 * m];
		if (!(state >> x & 1)) {
			state |= 1ll << x;
			calc(rs, x, tr[u].tag[tr[rs].up[x]]);
		}
	}
	
	for (int i = 1; i <= 4 * m; ++ i ) tr[u].tag[i] = 0;
	tr[u].flg = 0;
}

void leaf(int u) {
	int x = tr[u].l;
	
	if (tr[u].flg) {
		for (int i = 1; i <= m; ++ i ) a[x][i] += tr[u].tag[find(u, i)];
		for (int i = 1; i <= 4 * m; ++ i ) tr[u].tag[i] = 0;
		tr[u].flg = 0;
	}
	
	tr[u].clear();
	for (int i = 1; i <= m; ++ i ) {
		tr[u].p[i] = tr[u].p[i + m] = tr[u].p[i + 2 * m] = tr[u].p[i + 3 * m] = i;
		tr[u].cnt[i] = 1, tr[u].sum[i] = a[x][i];
		tr[u].all += a[x][i];
	}
	for (int i = 1; i < m; ++ i )
		if (c[x][i] == c[x][i + 1]) merge(u, i, i + 1);
	for (int i = 1; i <= m * 4; ++ i ) {
		tr[u].p[i] = find(u, i);
	}
}

void build(int u, int l, int r) {
	tr[u].l = l, tr[u].r = r;
	if (l == r) leaf(u), pos[l] = u;
	else {
		int mid = l + r >> 1;
		build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
		pushup(u);
	}
}

void modify(int u, int x) {
	if (tr[u].l == tr[u].r) leaf(u);
	else {
		int mid = tr[u].l + tr[u].r >> 1;
		pushdown(u);
		modify(u << 1 | (x > mid), x);
		pushup(u);
	}
}

uint query(int u, int l, int r) {
	if (tr[u].l >= l && tr[u].r <= r) return tr[u].all;
	int mid = tr[u].l + tr[u].r >> 1;
	uint res = 0;
	pushdown(u);
	if (l <= mid) res = query(u << 1, l, r);
	if (r > mid) res += query(u << 1 | 1, l, r);
	return res;
}

void add(int x, int y, uint z) {
	int u = pos[x];
	int p = tr[u].p[y];
	while (tr[u].up[p]) {
		p = tr[u].up[p], u >>= 1;
	}
	calc(u, p, z);
	z *= tr[u].cnt[p];
	for (u >>= 1; u; u >>= 1) tr[u].all += z;
}

uint query(int x, int y) {
	int u = pos[x];
	int p = tr[u].p[y];
	while (tr[u].up[p]) {
		p = tr[u].up[p], u >>= 1;
	}
	return tr[u].sum[p];
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> q;
	for (int i = 1; i <= n; ++ i )
		for (int j = 1; j <= m; ++ j ) cin >> c[i][j];
	
	build(1, 1, n);
	
	while (q -- ) {
		int op, x, y;
		uint z;
		cin >> op;
		if (op == 1) {
			cin >> x >> y >> z;
			c[x][y] = z;
			modify(1, x);
		} else if (op == 2) {
			cin >> x >> y >> z;
			add(x, y, z);
		} else if (op == 3) {
			cin >> x >> y;
			cout << query(x, y) << '\n';
		} else {
			int l, r;
			cin >> l >> r;
			cout << query(1, l, r) << '\n';
		}
	}
	return 0;
}
```
:::
