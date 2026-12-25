差一步没想出来也是没想出来，没想出来就是菜。

场上各花了 $40$ 分钟把 ``T1`` ``T2`` 切掉，感觉自己数据结构能力比较强，然后 ``T3`` 看上去就不太好欺负的样子于是直接开这题，然而最后只拿了 $32$ 分/kk。

正难则反，考虑统计每个点作为 ``LCA`` 可以在哪些询问时贡献答案，发现一定是子树中有至少两个连续编号节点，这些节点的 ``LCA`` 是它，然后下标向左向右扩展。

这就启发我们把 $(i,i+1)$ 挂到它们的 ``LCA`` 下面，这个数对也只有可能在这个点被统计，再向上这两个点将来自同一个子树，再向下这两个点就不在子树内。

此外，我们可以考虑线段树合并（不会的去看 [Alex_wei 大神的博客](https://www.cnblogs.com/alex-wei/p/18356369/SegmentTreePart1)），这样方便统计每个子树内某个节点是否存在，以及维护连续存在的节点向左向右扩张最远能到哪里，不会的去看 [P2572](https://www.luogu.com.cn/problem/P2572)。

那么接下来怎么做呢？我们假设扩展出来的最大连续区间为 $[L,R]$，此时在节点 $u$，其中连续点对为 $[x,x+1]$（显然，$x$ 与 $x+1$ 的 ``LCA`` 为 u，注意可能有多个，那就都跑一遍），分为两种情况：

case1：

询问区间 $[l,r] \in [L,R]$ 且 $[x,x+1]\in[l,r]$，此时的答案一定可以为 $dep_u$（全选），当时到这里就不会了。现在一想，显然不必要求 $[x,x+1] \in [l, r]$，这样统计到的区间，它们的 ``LCA`` 可能深度更大，我们却把它当成 $dep_u$ 统计。但是这样的区间又会各自在它们的 ``LCA`` 处被统计一遍，所以我们可以大胆的统计。总结一下，此时的区间 $[l,r,k]$ 满足 $l \geq L$ 并且 $R\geq r$，按照左端点排序消掉一维，右端点加在线段树上即可。

case 2：

$[L,R]$ 与 $[l, r]$ 交集不为空，且交集长度 $\geq k$，此时要求 $l\leq R - k + 1$，此时可以钦定 $r> R$，因为 $r\leq R$ 时已经被统计过了。也可以 $r \geq L + k-1$，此时有 $l< L$。同理这个是必要条件，如果我们每个都统计一遍绝对能找到最小的答案。（这个考场上也想到了）这种情况对于区间长度从大到小排序然后依次加入也可以用 $O(n\log n)$ 复杂度维护。


代码：

```cpp
#include <bits/stdc++.h>
#define For(i, a, b) for (register int i = (a); i <= (b); i ++)
#define foR(i, a, b) for (register int i = (a); i >= (b); i --)
#define getchar() (S==T&&(T=(S=B)+fread(B,1,1<<19,stdin),S==T)?EOF:*S++)
char B[1<<20],*S=B,*T=B;
using namespace std;
int n, q, k, k_, cnt, ccnt;
int faa[500005][19], ans[500005], dep[500005], pre[20], head[500005], Head[500005];
int ls[10000005], rs[10000005], root[500005], lmax[10000005], rmax[10000005];
int mx[2000005], st[19][500005], lg[500005];
struct Edge {int v, nxt;}e[1000005];
struct node {int v, nxt;}nn[500005];
inline void add (int u, int v) {
	e[++ k] = {v, head[u]};
	head[u] = k;
}
inline void Add (int u, int v) {
	nn[++ k_] = {v, Head[u]};
	Head[u] = k_;
}
struct Node {int L, R, len, res;}a[1000005];
inline bool cmp1 (Node n1, Node n2) {return n1.L < n2.L;};
inline bool cmp2 (Node n1, Node n2) {return n1.len > n2.len;}
struct Query {int l, r, k, id;}u[500005];
inline bool cmpq1 (Query q1, Query q2) {return q1.l < q2.l;}
inline bool cmpq2 (Query q1, Query q2) {return q1.k > q2.k;}
inline int read () {
	char ch = getchar ();
	int x = 0;
	while (ch < 48 || ch > 57) ch = getchar ();
	while (ch >= 48 && ch <= 57) {
		x = (x << 3) + (x << 1) + (ch ^ 48);
		ch = getchar ();
	}
	return x;
}
inline void dfs1 (int u) {
	st[0][u] = dep[u];
	For (i, 1, 18) faa[u][i] = faa[faa[u][i - 1] ][i - 1];
	for (int i = head[u]; i; i = e[i].nxt) {
		int v = e[i].v;
		if (v == faa[u][0]) continue;
		faa[v][0] = u;
		dep[v] = dep[u] + 1;
		dfs1 (v);
	}
}
inline int lca (int u, int v) {
	if (dep[u] < dep[v]) swap (u, v);
	foR (i, 18, 0) if (dep[faa[u][i] ] >= dep[v]) u = faa[u][i];
	if (u == v) return u;
	foR (i, 18, 0) if (faa[u][i] != faa[v][i]) {
		u = faa[u][i];
		v = faa[v][i];
	}
	return faa[u][0];
}
inline void pushup (int l, int r, int k) {
	int mid = l + r >> 1;
	if (rmax[rs[k] ] == r - mid) rmax[k] = r - mid + rmax[ls[k] ];
	else rmax[k] = rmax[rs[k] ];
	if (lmax[ls[k] ] == mid - l + 1) lmax[k] = lmax[ls[k] ] + lmax[rs[k] ];
	else lmax[k] = lmax[ls[k] ];
}
inline int merge (int l, int r, int k1, int k2) {
	if (!k1 || !k2) return k1 | k2;
	if (l == r) {
		lmax[k2] = max (lmax[k1], lmax[k2]);
		rmax[k2] = max (rmax[k1], rmax[k2]);
		return k2;
	}
	int mid = l + r >> 1;
	ls[k2] = merge (l, mid, ls[k1], ls[k2]);
	rs[k2] = merge (mid + 1, r, rs[k1], rs[k2]);
	pushup (l, r, k2);
	return k2;
}
inline int query (int l, int r, int k, int x, int y, int type) {
	if (!k) return 0;
	if (x <= l && y >= r) return (type == 1 ? lmax[k] : rmax[k]);
	int mid = l + r >> 1;
	if (y <= mid) return query (l, mid, ls[k], x, y, type);
	if (x > mid) return query (mid + 1, r, rs[k], x, y, type);
	if (type == 1) {
		int xx = query (l, mid, ls[k], x, y, type);
		if (xx == mid - x + 1) return xx + query (mid + 1, r, rs[k], x, y, type);
		return xx;
	}
	int xx = query (mid + 1, r, rs[k], x, y, type);
	if (xx == y - mid) return xx + query (l, mid, ls[k], x, y, type);
	return xx;
}
inline void update (int l, int r, int k, int x) {
	if (l == r) return void (lmax[k] = rmax[k] = 1);
	int mid = l + r >> 1;
	if (x <= mid) {
	    if (!ls[k]) ls[k] = ++ cnt;
	    update (l, mid, ls[k], x);
	}
	else {
	    if (!rs[k]) rs[k] = ++ cnt;
	    update (mid + 1, r, rs[k], x);
	}
	pushup (l, r, k);
}
inline void dfs2 (int u) {
	update (1, n, root[u], u);
	for (int i = head[u]; i; i = e[i].nxt) {
		int v = e[i].v;
		if (v == faa[u][0]) continue;
		dfs2 (v);
		root[u] = merge (1, n, root[v], root[u]);
	}
	for (int j = Head[u]; j; j = nn[j].nxt) {
		int i = nn[j].v;
		a[++ ccnt] = {i - query (1, n, root[u], 1, i, 2) + 1, i + query (1, n, root[u], i + 1, n, 1), 0, dep[u]};
		a[ccnt].len = a[ccnt].R - a[ccnt].L + 1;
	}
}
inline void modify (int l, int r, int k, int x, int y) {
	if (l == r) return void (mx[k] = max (mx[k], y) );
	int mid = l + r >> 1;
	if (x <= mid) modify (l, mid, k << 1, x, y);
	else modify (mid + 1, r, k << 1 | 1, x, y);
	mx[k] = max (mx[k << 1], mx[k << 1 | 1]);
}
inline int qmax (int l, int r, int k, int x, int y) {
	if (x > y) return 0;
	if (x <= l && y >= r) return mx[k];
	int mid = l + r >> 1, res = 0;
	if (x <= mid) res = qmax (l, mid, k << 1, x, y);
	if (y > mid) res = max (res, qmax (mid + 1, r, k << 1 | 1, x, y) );
	return res;
}
inline void func1 () {
	sort (a + 1, a + ccnt + 1, cmp1);
	sort (u + 1, u + q + 1, cmpq1);
	int tail = 0;
	For (i, 1, q) {
		if (u[i].k == 1) continue;
		while (tail != ccnt && a[tail + 1].L <= u[i].l) modify (1, n, 1, a[tail + 1].R, a[tail + 1].res), ++ tail;
		ans[u[i].id] = max (ans[u[i].id], qmax (1, n, 1, u[i].r, n) );
	}
}
inline void func2 () {
	sort (a + 1, a + ccnt + 1, cmp2);
	sort (u + 1, u + q + 1, cmpq2);
	For (i, 1, 2000000) mx[i] = 0;
	int tail = 0;
	For (i, 1, q) {
		if (u[i].k == 1) continue;
		while (tail != ccnt && a[tail + 1].R - a[tail + 1].L + 1 >= u[i].k) modify (1, n, 1, a[tail + 1].R, a[tail + 1].res), ++ tail;
		ans[u[i].id] = max (ans[u[i].id], qmax (1, n, 1, u[i].l + u[i].k - 1, u[i].r - 1) );
	}
	For (i, 1, 2000000) mx[i] = 0;
	tail = 0;
	For (i, 1, q) {
		if (u[i].k == 1) continue;
		while (tail != ccnt && a[tail + 1].R - a[tail + 1].L + 1 >= u[i].k) modify (1, n, 1, a[tail + 1].L, a[tail + 1].res), ++ tail;
		ans[u[i].id] = max (ans[u[i].id], qmax (1, n, 1, u[i].l + 1, u[i].r - u[i].k + 1) );
	}
}
inline void write (int x) {
	if (x < 10) {
		putchar (x + 48);
		return;
	}
	write (x / 10);
	putchar (x % 10 + 48);
}
signed main () {
	lg[1] = 0;
	For (i, 2, 500000) lg[i] = lg[i / 2] + 1;
	For (i, 0, 20) pre[i] = 1 << i;
	n = read ();
	For (i, 1, n) root[i] = i;
	cnt = n;
	For (i, 2, n) {
		int u = read (), v = read ();
		add (u, v);
		add (v, u);
	}
	dep[1] = 1;
	dfs1 (1);
	For (i, 1, n - 1) Add (lca (i, i + 1), i);
	dfs2 (1);
	q = read ();
	For (j, 1, 18) For (i, 1, n - pre[j] + 1) st[j][i] = max (st[j - 1][i], st[j - 1][i + pre[j - 1] ]);
	For (i, 1, q) {
		u[i] = {read (), read (), read (), i};
		if (u[i].k == 1) {
			int l = lg[u[i].r - u[i].l + 1];
			ans[u[i].id] = max (st[l][u[i].l], st[l][u[i].r - pre[l] + 1]);
		}
	}
	func1 ();
	func2 ();
	For (i, 1, q) {
	    write (ans[i]);
	    printf ("\n");
	}
	return 0;
}
```

后话：常数巨大，交了 $200$ 发才过。。。
