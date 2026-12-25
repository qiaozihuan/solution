写了一个小时，一遍过，爽！

首先区间神秘操作，结果是单点查询，一看就能换维。考虑维护时间维，扫描序列维。这部分太经典了就不详细讲了。

因为是队尾入队，队头出队。对于询问 $i$，如果此时已经删除了 $d$ 个人，只需要单独维护一个无删除的队列，然后查询里面第 $d+k$ 个人即可。

维护后者是简单的，直接线段树二分可以 1log。对于前者，可以抽象成这个问题：

> 维护一个序列 $a$。支持两种操作
>
> 1. 给定 $p,v$，$a_p\gets v$。
>
> 2. 给定 $x$，对于 $i\in [1,q]$，初始 $s_0=0$，依次执行 $s_i\gets \max(a_i+s_{i-1},0)$，最后查询 $s_x$ 的值。

相当于有每个位置放了一些插入队尾的操作和弹出队头的操作，最后问你经过一个前缀的操作后，队列大小是多少。

将插入操作记为正，弹出操作记为负。在每个区间上记录做了区间里面所有的操作后，队列的大小，以及把操作视为数值的和。

合并两个区间。只需要考虑右区间被浪费的弹出操作对左区间剩余队列的影响，后者直接记录了出来，前者可以通过区间上维护的两个信息作差得到。

时间复杂度为 $O(n + q\log q)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define ls (p << 1)
#define rs (p << 1 | 1)
using namespace std;
const int N = 3e5 + 10;
int n, m, q, now[N], ans[N];
bool is[N];
struct node1 { int p, x, y; };
struct node2 { int p, x; };
vector<node1> A[N];
vector<node2> B[N], C[N]; 
struct dat { int now, sum; };
dat operator + (const dat &u, const dat &v) {
	return dat {max(u.now - (v.now - v.sum), 0ll) + v.now, u.sum + v.sum};
}
struct SGT1 {
	dat val[N << 2];
	void upd(int p, int l, int r, int x, int v) {
		if (l == r) {
			val[p].now = max(0ll, v);
			val[p].sum = v;
		} else {
			int mid = (l + r) >> 1;
			if (x <= mid) upd(ls, l, mid, x, v);
			if (x > mid) upd(rs, mid + 1, r, x, v);
			val[p] = val[ls] + val[rs];
		}
	}
	dat ask(int p, int l, int r, int L, int R) {
		if (L <= l && r <= R) return val[p];
		int mid = (l + r) >> 1; dat cnt = dat{0, 0};
		if (L <= mid) cnt = cnt + ask(ls, l, mid, L, R);
		if (R > mid) cnt = cnt + ask(rs, mid + 1, r, L, R);
		return cnt;
	}
} T;
struct SGT2 {
	int sum[N << 2];
	void upd(int p, int l, int r, int x, int v) {
		if (l == r) {
			sum[p] = v;
		} else {
			int mid = (l + r) >> 1;
			if (x <= mid) upd(ls, l, mid, x, v);
			if (x > mid) upd(rs, mid + 1, r, x, v);
			sum[p] = sum[ls] + sum[rs];
		}
	}
	int ask(int p, int l, int r, int k) {
		if (l == r) return now[l]; int mid = (l + r) >> 1;
		if (sum[ls] >= k) return ask(ls, l, mid, k);
		else return ask(rs, mid + 1, r, k - sum[ls]);
	}
	int qry(int p, int l, int r, int L, int R) {
		if (L <= l && r <= R) return sum[p];
		int mid = (l + r) >> 1; int cnt = 0;
		if (L <= mid) cnt += qry(ls, l, mid, L, R);
		if (R > mid) cnt += qry(rs, mid + 1, r, L, R);
		return cnt;
	}
} tr;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> q;
	int o, l, r, x, y;
	for (int i = 1; i <= q; i++) {
		cin >> o;
		if (o == 1) {
			cin >> l >> r >> x >> y;
			A[l].push_back({i, x, y});
			A[r + 1].push_back({i, -x, y});
		} else if (o == 2) {
			cin >> l >> r >> x;
			B[l].push_back({i, x});
			B[r + 1].push_back({i, -x});
		} else if (o == 3) {
			cin >> l >> r;
			C[l].push_back({i, r});
			is[i] = 1;
		}
	}
	for (int i = 1; i <= n; i++) {
		for (auto t : A[i]) {
			if (t.x > 0) {
				now[t.p] = t.x;
				T.upd(1, 1, q, t.p, t.y);
				tr.upd(1, 1, q, t.p, t.y);
			} else {
				now[t.p] = 0;
				T.upd(1, 1, q, t.p, 0);
				tr.upd(1, 1, q, t.p, 0);
			}
		}
		for (auto t : B[i]) {
			if (t.x > 0) T.upd(1, 1, q, t.p, -t.x);
			else T.upd(1, 1, q, t.p, 0);
		}
		for (auto t : C[i]) {
			dat tmp = T.ask(1, 1, q, 1, t.p);
			int rk = tr.qry(1, 1, q, 1, t.p) - tmp.now + t.x;
			if (tr.qry(1, 1, q, 1, t.p) < rk) ans[t.p] = 0;
			else ans[t.p] = tr.ask(1, 1, q, rk);
		}
	}
	for (int i = 1; i <= q; i++) {
		if (is[i]) cout << ans[i] << '\n';
	}
	return 0;
}
```

如有错误，请指出。
