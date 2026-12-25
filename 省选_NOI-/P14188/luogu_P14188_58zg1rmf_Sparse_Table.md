场切了，代码太屎了，必须来写个题解。

题感觉还是很好的。

首先一眼可以看出来线段树。

操作 $1$ 只需要在线段树里维护 $v_1$ 和 $v_2$，$v_1$ 记录一下区间内所有数这一位都为 $1$ 的贡献之和，$v_2$ 则记录区间内有恰有 $1$ 个数没有这一位的贡献之和。

于是操作 $1$ 和操作 $2$ 已经解决了。

考虑操作 $3$。

小贪一波，我们会发现，最大值一定得拿到 $v_2$ 最高位的值，我们只需要找到哪一位对这个最高位贡献为 $0$，设这一位位置为 $x$，答案就是 $[l, x - 1]$ 的 $v_1$ 按位与上 $[x + 1, r]$ 的 $v_1$ 就是答案。

细节很多，写加调 $100$ 分钟，不想说了……

代码 $178$ 行，加上赛时记录 $197$ 行，我很佩服自己的码力。

```cpp
#include <bits/stdc++.h>
#define int long long
 
using namespace std;

struct Tree {
	int l, r;
	long long v1, v2, tag;
} tr[4000005];

int n, q, a[1000005];

void pushup(int u) {
	tr[u].v1 = tr[u << 1].v1 & tr[u << 1 | 1].v1;
	tr[u].v2 = ((tr[u << 1].v1 & tr[u << 1 | 1].v2) | (tr[u << 1].v2 & tr[u << 1 | 1].v1));
	tr[u].v2 = (tr[u].v2 & (~tr[u].v1));
}

void pushdown(int u) {
	if (tr[u].tag != -1) {
//		cout << "trthtrthfghfgh\n";
		if (tr[u << 1].tag == -1)
			tr[u << 1].tag = tr[u].tag;
		else
			tr[u << 1].tag &= tr[u].tag;
		if (tr[u << 1 | 1].tag == -1)
			tr[u << 1 | 1].tag = tr[u].tag;
		else
			tr[u << 1 | 1].tag &= tr[u].tag;
		tr[u << 1].v1 &= tr[u].tag;
		tr[u << 1 | 1].v1 &= tr[u].tag;
		if (tr[u << 1].l == tr[u << 1].r)
			tr[u << 1].v2 = LLONG_MAX - tr[u << 1].v1;
		else
			tr[u << 1].v2 &= tr[u].tag;
		if (tr[u << 1 | 1].l == tr[u << 1 | 1].r)	
			tr[u << 1 | 1].v2 = LLONG_MAX - tr[u << 1 | 1].v1;
		else
			tr[u << 1 | 1].v2 &= tr[u].tag;
		tr[u].tag = -1;
	}
}

void build(int u, int l, int r) {
	tr[u] = { l, r, 0, 0, -1 };
	if (l == r) {
		tr[u] = { l, l, a[l], LLONG_MAX - a[l], -1 };
		return;
	}
	int mid = l + r >> 1;
	build(u << 1, l, mid);
	build(u << 1 | 1, mid + 1, r);
	pushup(u);
} 

void modify(int u, int l, int r, long long x) {
	if (l <= tr[u].l && tr[u].r <= r) {
		tr[u].v1 &= x;
		if (tr[u].l == tr[u].r)
			tr[u].v2 = LLONG_MAX - tr[u].v1;
		else 
			tr[u].v2 &= x;
		if (tr[u].tag == -1)
			tr[u].tag = x;
		else
			tr[u].tag &= x;
		return;
	}
	pushdown(u);
	int mid = tr[u].l + tr[u].r >> 1;
	if (l <= mid)
		modify(u << 1, l, r, x);
	if (r > mid)
		modify(u << 1 | 1, l, r, x);
	pushup(u); 
}

void update(int u, int x, long long v) {
	if (tr[u].l == tr[u].r) {
		tr[u].v1 = v;
		tr[u].v2 = LLONG_MAX - v;
		return;
	}
	pushdown(u);
	int mid = tr[u].l + tr[u].r >> 1;
	if (x <= mid)
		update(u << 1, x, v);
	else
		update(u << 1 | 1, x, v);
	pushup(u);
}

Tree query(int u, int l, int r) {
	if (l > r)
		return { 0, 0, LLONG_MAX, LLONG_MAX, -1 };
	if (l <= tr[u].l && tr[u].r <= r) 
		return tr[u];
	int mid = tr[u].l + tr[u].r >> 1;
	pushdown(u); 
	Tree ans = { 0, 0, 0, 0, -1 }, ls, rs;
	if (r <= mid)
		return query(u << 1, l, r);
	if (l > mid)
		return query(u << 1 | 1, l, r);
	ls = query(u << 1, l, r);
	rs = query(u << 1 | 1, l, r);
	ans.v1 = ls.v1 & rs.v1;
	ans.v2 = ((ls.v2 & rs.v1) | (ls.v1 & rs.v2));
	ans.v2 = (ans.v2 & (~ans.v1));
	return ans;
}

int querypos(int u, int l, int r, int p) {
//	cout << u << " " << l << " " << r << " " << p << "\n";
	if (tr[u].l == tr[u].r)
		return tr[u].l;
	int mid = tr[u].l + tr[u].r >> 1;
	pushdown(u);
	if (r <= mid) {
		if (((tr[u << 1].v1 >> p) & 1) == 0) 
			return querypos(u << 1, l, r, p);
		return -1;
	}
	if (l > mid) {
		if (((tr[u << 1 | 1].v1 >> p) & 1) == 0)
			return querypos(u << 1 | 1, l, r, p);
		return -1;	
	}
	int lans = -1, rans = -1;
//	if (u == 1)
//		cout << "####### " << tr[u << 1].v1 << " " << tr[u << 1 | 1].v1 << "\n";
	if (((tr[u << 1].v1 >> p) & 1) == 0)
		lans = querypos(u << 1, l, r, p);
	if (((tr[u << 1 | 1].v1 >> p) & 1) == 0)
		rans = querypos(u << 1 | 1, l, r, p);
//	cout << lans << " " << rans << "\n"; 
	return max(lans, rans);
}

signed main() {
	freopen("energy.in", "r", stdin);
	freopen("energy.out", "w", stdout);
	scanf("%lld%lld", &n, &q);
	for (int i = 1; i <= n; i++)
		scanf("%lld", a + i);
	build(1, 1, n);
//	for (int u = 1; u <= 9; u++)
//		cout << u << " " << tr[u].l << " " << tr[u].r << " " << tr[u].v1 << " " << tr[u].v2 << "\n";
	while (q--) {
		int op, l, r, x;
		scanf("%lld%lld%lld", &op, &l, &r);
		if (op == 1) {
			scanf("%lld", &x);
			modify(1, l, r, x);
		} else if (op == 2)
			update(1, l, r);
		else {
			Tree p = query(1, l, r);
//			for (int u = 1; u <= 9; u++)
//				cout << u << " " << tr[u].l << " " << tr[u].r << " " << tr[u].v1 << " " << tr[u].v2 << "\n";
//			cout << p.v1 << " " << p.v2 << "\n"; 
			int pos = -1;
			for (int i = 62; i >= 0; i--)
				if ((p.v2 >> i) & 1) {
					pos = i;
					break;
				}
//			cout << p.v1 << " " << p.v2 << "\n";
			if (pos == -1) {
				printf("%lld\n", p.v1);
				continue; 
			}
			x = querypos(1, l, r, pos);
			printf("%lld\n", (query(1, l, x - 1).v1 & query(1, x + 1, r).v1));
		}
	}
	return 0;
}
// 2s 
// T3 一眼线段树
// 存一下每个区间每一位为 1 的数量
// 感觉过不去啊 O(q log n log a) 
// 感觉得去掉 log a？ 
// 40 pts
// 认为不用严格去掉？ 
// 考虑记两个数
// v1 表示区间内所有数都为 1，v2 表示只有 1 个数不为 1 的？
// 感觉 v2 不是很好转移，于是我们把它改成在有一个不选的情况下 v2 最大值
// 这个能转移吗
// 不行，会出错
// 还是考虑 v2 表示原状态
// 那答案你再找一下 v2 的最高位
// log 查询到是哪一个位置
// 最后答案就是 [l, x).v1 & (x, r].v1 
// 100 pts?
// 我试试 
// 好像过了！！！ 
```
