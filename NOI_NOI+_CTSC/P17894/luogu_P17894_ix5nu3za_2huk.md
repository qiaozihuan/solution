把整个区间拿出来，从左往右依次匹配，最后剩下的未匹配的一定是若干 `)` 和若干 `(` 。设这些括号的位置是 $p_1,p_2,\dots,p_m$，再令 $p_0=l-1,p_{m+1}=r+1$，那么答案就是：

$$
\max_{i=0}^m p_{i+1}-p_i-1
$$

考虑线段树维护这个东西。每个节点维护匹配完后剩余的 `)` 和 `(` 数量 $a,b$，以及答案 $ans$。合并时，设 $c = \min(b_{lson},a_{rson})$，那么 $lson$ 的最后 $c$ 个 `(` 和 $rson$ 的前 $c$ 个 `)` 会匹配。$a,b$ 更新是容易的，$ans$ 需要考虑跨中点的情况，需要分别求出匹配后 $lson$ 中最后一个括号的位置和 $rson$ 中第一个括号的位置，设为 $x,y$，那么 $ans$ 要和 $y-x-1$ 取 max。考虑求 $x,y$，分讨一下：

- 如果 $b_{ls}=a_{rs}$：$x$ 为 $lson$ 最后一个 `)` 的位置，$y$ 为 $rson$ 第一个 `(` 的位置。
- 如果 $b_{ls}<a_{rs}$：$x$ 为 $lson$ 最后一个 `)` 的位置，$y$ 为 $rson$ 从左往右数第 $c+1$ 个 `)` 的位置。
- 如果 $b_{ls}>a_{rs}$：$x$ 为 $lson$ 从右往左数第 $c+1$ 个 `(` 的位置，$y$ 为 $rson$ 第一个 `(` 的位置。

因此还要维护区间内最后一个 `)` 和第一个 `(` ，这个也是容易的。现在唯一问题就是，怎么求从左往右数第 $k$ 个 `)` 的位置。从右往左的问题是类似的。

把 `(` 视作 $1$， `)` 视作 $-1$，那么从左往右数第 $k$ 个 `)` 的位置，就是第一个，前缀和 $=-k$ 的位置。因此再维护前缀和的前缀最小值，单侧递归即可。

query 的时候，如果要合并两个不完整的线段树区间，这么做也是对的。因为所求的是，一个线段树节点的**一段前缀**中的第一个前缀和 $=-k$ 的位置。显然我们保证能找到，因此这个**一段前缀**的限制忽略即可。

复杂度 $\mathcal O((n+q)\log^2 n)$。

:::success[Code]
诶？前缀最小值恰好就是 $-a$ 啊，这么神奇吗。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10;

int n, q;
char s[N];

struct Node {
	int l, r;
	int a, b;
	int sum;
	int pre, suf;
	int ans;
	int x, y;
}tr[N << 2];

int ask1(int u, int k) {
	while (tr[u].l < tr[u].r) {
		if (tr[u << 1].pre <= -k) u <<= 1;
		else k += tr[u << 1].sum, u = u << 1 | 1;
	}
	return tr[u].l;
}

int ask2(int u, int k) {
	while (tr[u].l < tr[u].r) {
		if (tr[u << 1 | 1].suf <= -k) u = u << 1 | 1;
		else k -= tr[u << 1 | 1].sum, u <<= 1;
	}
	return tr[u].l;
}

Node merge(Node L, Node R, int u) {
	int c = min(L.b, R.a);
	Node res = {
		L.l, R.r,
		L.a + R.a - c, L.b + R.b - c,
		L.sum + R.sum,
		min(L.pre, R.pre + L.sum),
		min(R.suf, L.suf - R.sum),
		max(L.ans, R.ans),
		0, 0
	};
	
	int x, y;
	if (L.b == R.a) {
		x = res.x = L.x, y = res.y = R.y;
	} else if (L.b < R.a) {
		res.x = R.x, res.y = R.y;
		x = L.x;
		y = ask1(u << 1 | 1, c + 1);
	} else {
		res.x = L.x, res.y = L.y;
		y = R.y;
		x = ask2(u << 1, c + 1);
	}
	res.ans = max(res.ans, y - x - 1);
	return res;
}

void pushup(int u) {
	tr[u] = merge(tr[u << 1], tr[u << 1 | 1], u);
}

void build(int u, int l, int r) {
	tr[u].l = l, tr[u].r = r;
	if (l == r) {
		if (s[l] == '(') {
			tr[u].b = 1, tr[u].a = 0;
			tr[u].sum = tr[u].pre = 1, tr[u].suf = -1;
			tr[u].y = l, tr[u].x = l - 1;
		} else {
			tr[u].a = 1, tr[u].b = 0;
			tr[u].sum = tr[u].pre = -1, tr[u].suf = 1;
			tr[u].x = l, tr[u].y = l + 1;
		}
	} else {
		int mid = l + r >> 1;
		build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
		pushup(u);
	}
}

void modify(int u, int l) {
	if (tr[u].l == tr[u].r) {
		s[l] ^= 1;
		if (s[l] == '(') {
			tr[u].b = 1, tr[u].a = 0;
			tr[u].sum = tr[u].pre = 1, tr[u].suf = -1;
			tr[u].y = l, tr[u].x = l - 1;
		} else {
			tr[u].a = 1, tr[u].b = 0;
			tr[u].sum = tr[u].pre = -1, tr[u].suf = 1;
			tr[u].x = l, tr[u].y = l + 1;
		}
	} else {
		int mid = tr[u].l + tr[u].r >> 1;
		modify(u << 1 | (l > mid), l);
		pushup(u);
	}
}

Node query(int u, int l, int r) {
	if (tr[u].l >= l && tr[u].r <= r) return tr[u];
	int mid = tr[u].l + tr[u].r >> 1;
	if (l <= mid && r > mid) {
		return merge(query(u << 1, l, r), query(u << 1 | 1, l, r), u);
	}
	return query(u << 1 | (r > mid), l, r);
}

signed main() {
	cin >> n >> q;
	for (int i = 1; i <= n; ++ i ) {
		cin >> s[i];
	}
	build(1, 1, n);
	while (q -- ) {
		int op, l, r;
		cin >> op >> l;
		if (op == 1) modify(1, l);
		else {
			cin >> r;
			cout << query(1, l, r).ans << '\n';
		}
	}
	return 0;
}
```
:::
