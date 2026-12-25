比较好的题。

首先，我们需要找到一些性质，我们不妨设我们这个子序列**保证前缀和非负地从前往后**选了 $cnt_1$ 个 $1$，选了 $cnt_{-1}$ 个 $-1$。共选 $cnt_1+cnt_{-1}$ 个数。当然，总和就为 $cnt_1-cnt_{-1}$。

现在要求我们的后缀和也非负，意味着总和减去任意前缀和都非负。

记前缀和为 $sum_i$。

写成数学式子长这样：
$$
\begin{aligned}
  & (cnt_1-cnt_{-1})-sum_i \ge 0 \\
  & \Rightarrow cnt_1-cnt_{-1}\ge sum_i\\
  & \Rightarrow cnt_1-cnt_{-1} \ge sum_{mx}
\end{aligned}
$$
其中 $sum_{mx}$ 是 $sum_i$ 的最大值。

然后我们要保证这个，也就意味着前缀最大只在最后取到。

我们发现去掉 $-1$ 一定比去掉 $1$ 要更优。

因为保证后缀和非负，所以我们从后面去掉 $-1$ 一定更优。

那么就有一个贪心策略：**从后往前删 $-1$**。

当然我们也可以数形结合画折线图去发现。

然后我们就选了 $cnt_1+cnt_{-1}-(sum_{mx}-(cnt_1-cnt_{-1})))$ 这个式子整理后得 $2cnt_1-sum_{mx}$。

我们发现这是在维护区间前缀和最大值和 $1$ 的个数。

线段树维护矩阵乘法秒了。

::::success[AC code:]
```cpp
#include<bits/stdc++.h>
#define mid ((l+r)>>1)
#define ls ((fa<<1))
#define rs ((fa<<1)|1)
using namespace std;
const int N = 5e5+5;
const int inf = -1e9;
int n, q;
int a[N];
struct ju {
	int A[4][4];
	void init() {
		for (int i = 1; i <= 3; i++) {
			for (int j = 1; j <= 3; j++) {
				A[i][j] = inf;
			}
		}
	}
};
ju operator*(const ju &x, const ju &y) {
	ju z;
	z.init();
	for (int i = 1; i <= 3; i++) {
		for (int j = 1; j <= 3; j++) {
			for (int k = 1; k <= 3; k++) {
				z.A[i][j] = max(z.A[i][j], x.A[i][k] + y.A[k][j]);
			}
		}
	}
	return z;
}
struct node {
	int c1;
	ju x;
} t[N << 2];
void push_up(int fa) {
	t[fa].x = t[ls].x*t[rs].x;
	t[fa].c1 = t[ls].c1 + t[rs].c1;
}
void build(int fa, int l, int r) {
	if (l == r) {
		t[fa].x.init();
		t[fa].x.A[3][3] = t[fa].x.A[1][1] = t[fa].x.A[1][2] = t[fa].x.A[1][3] = 0;
		t[fa].x.A[2][2] = t[fa].x.A[2][3] = a[l];
		t[fa].c1 = (a[l] == 1);
		return ;
	}
	build(ls, l, mid);
	build(rs, mid + 1, r);
	push_up(fa);
}
void change(int fa, int l, int r, int p) {
	if (l == r) {
		t[fa].x.A[2][2] *= -1;
		t[fa].x.A[2][3] *= -1;
		t[fa].c1 = (t[fa].x.A[2][3] == 1);
		return ;
	}
	if (p <= mid)change(ls, l, mid, p);
	else change(rs, mid + 1, r, p);
	push_up(fa);
}
void query(int fa, int l, int r, int ql, int qr, ju &x) {
	if (ql <= l && r <= qr) {
		x = x * t[fa].x;
		return ;
	}
	if (ql <= mid)query(ls, l, mid, ql, qr, x);
	if (mid < qr)query(rs, mid + 1, r, ql, qr, x);
}
int query2(int fa, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) {
		return t[fa].c1;
	}
	int res = 0;
	if (ql <= mid)res += query2(ls, l, mid, ql, qr);
	if (mid < qr)res += query2(rs, mid + 1, r, ql, qr);
	return res;
}
int get_ans(int ql, int qr) {
	int C1 = query2(1, 1, n, ql, qr);
	ju res;
	res.init();
	res.A[1][1] = res.A[1][2] = res.A[1][3] = 0;
	query(1, 1, n, ql, qr, res);
//	cout << res.A[1][3] << "\n";
	return 2 * C1 - res.A[1][3];
}
int op;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	build(1, 1, n);
	while (q--) {
		cin >> op;
		if (op == 1) {
			int p;
			cin >> p;
			change(1, 1, n, p);
		} else {
			int l, r;
			cin >> l >> r;
			cout << get_ans(l, r) << "\n";
		}
	}
	return 0;
}
```
::::
