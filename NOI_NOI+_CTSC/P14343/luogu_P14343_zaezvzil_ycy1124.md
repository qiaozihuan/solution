### 思路
区间询问，感觉不是很好直接维护。那首先肯定要考虑扫描线。从小到大扫描右端点 $r$，此时我们对于每一个 $r$ 左边的位置 $l$ 维护一个 $f_l$ 表示区间 $[l,k](k\in[l+1,r])$ 的答案。

经典的，我们考虑每次加如一个 $r$ 的时候就维护其带来的对答案造成影响的贡献。考虑如果一个位置 $l$ 的天线能和位置为 $r$ 的天线产生贡献需要满足什么条件。它们需要满足 $l\in[r-b_r,r-a_r],r\in[l+a_l,l+b_l]$。此时对于第一个条件，我们是很好用区间修改来满足这个限制的。考虑第二个条件，他等价于这个 $l$ 只有当我们扫描线扫到 $[l+a_l,l+a_r]$ 这个区间时有效。因此我们考虑一种方式是在 $l+a_l$ 时刻将 $l$ 的状态设置为可以被贡献，在 $l+a_r+1$ 时刻将其设为不可被贡献。

此时考虑我们需要维护些什么，对于贡献 $|h_r-h_l|$，我们进行区间修改的时候需要用到区间 $h_l$ 和 $h_r$ 的 max 值，同时还要维护一个作为答案的历史最大值。这个绝对值怎么做，只需要考虑分别维护 $h_l-h_r,h_r-h_l$ 的最大值即可。复杂度 $O(n\log n)$。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5, inf = 2e9;
int n, q, h[N], a[N], b[N], ans[N];
struct qr {
	int l, id;
};
vector <qr> qwq[N];
vector <int> ins[N], del[N];
struct Node {
	int l, r, mxa, mxb, mx;
} tr[2][N << 2];
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define mid (tr[0][p].l + tr[0][p].r >> 1)
void build(int p, int l, int r) {
	tr[0][p] = tr[1][p] = {l, r, - inf, - inf, - inf};
	if(l == r) {
		return;
	}
	build(ls(p), l, mid);
	build(rs(p), mid + 1, r);
}
void pushdown(int p) {
	for(int k = 0; k < 2; k ++) {
		if(tr[k][p].mxa != - inf) {
			int t = tr[k][p].mxa;
			tr[k][ls(p)].mxa = max(tr[k][ls(p)].mxa, t);
			if(tr[k][ls(p)].mxb != - inf)
				tr[k][ls(p)].mx = max(tr[k][ls(p)].mx, tr[k][ls(p)].mxb + t);
			tr[k][rs(p)].mxa = max(tr[k][rs(p)].mxa, t);
			if(tr[k][rs(p)].mxb != - inf)
				tr[k][rs(p)].mx = max(tr[k][rs(p)].mx, tr[k][rs(p)].mxb + t);
			tr[k][p].mxa = - inf;
		}
	}
}
void Ins(int p, int x) {
	if(tr[0][p].l == tr[0][p].r) {
		tr[0][p].mxa = tr[1][p].mxa = - inf;
		tr[0][p].mxb = h[x];
		tr[1][p].mxb = -h[x];
		tr[0][p].mx = - inf;
		tr[1][p].mx = - inf;
		return;
	}
	pushdown(p);
	if(x > mid) {
		Ins(rs(p), x);
	}
	else {
		Ins(ls(p), x);
	}
	tr[0][p].mxb = max(tr[0][ls(p)].mxb, tr[0][rs(p)].mxb);
	tr[1][p].mxb = max(tr[1][ls(p)].mxb, tr[1][rs(p)].mxb);
	tr[0][p].mx = max(tr[0][ls(p)].mx, tr[0][rs(p)].mx);
	tr[1][p].mx = max(tr[1][ls(p)].mx, tr[1][rs(p)].mx);
}
void Del(int p, int x) {
	if(tr[0][p].l == tr[0][p].r) {
		tr[0][p].mxa = tr[1][p].mxa = - inf;
		tr[0][p].mxb = - inf;
		tr[1][p].mxb = - inf;
		return;
	}
	pushdown(p);
	if(x > mid) {
		Del(rs(p), x);
	}
	else {
		Del(ls(p), x);
	}
	tr[0][p].mxb = max(tr[0][ls(p)].mxb, tr[0][rs(p)].mxb);
	tr[1][p].mxb = max(tr[1][ls(p)].mxb, tr[1][rs(p)].mxb);
	tr[0][p].mx = max(tr[0][ls(p)].mx, tr[0][rs(p)].mx);
	tr[1][p].mx = max(tr[1][ls(p)].mx, tr[1][rs(p)].mx);
}
void push_date(int p, int l, int r, int v) {
	if(tr[0][p].l >= l && tr[0][p].r <= r) {
		tr[0][p].mxa = max(tr[0][p].mxa, -v);
		if(tr[0][p].mxb != - inf)
			tr[0][p].mx = max(tr[0][p].mx, tr[0][p].mxb - v);
		tr[1][p].mxa = max(tr[1][p].mxa, v);
		if(tr[1][p].mxb != - inf)
			tr[1][p].mx = max(tr[1][p].mx, tr[1][p].mxb + v);
		return;
	}
	pushdown(p);
	if(l <= mid) {
		push_date(ls(p), l, r, v);
	}
	if(r > mid) {
		push_date(rs(p), l, r, v);
	}
	tr[0][p].mx = max(tr[0][ls(p)].mx, tr[0][rs(p)].mx);
	tr[1][p].mx = max(tr[1][ls(p)].mx, tr[1][rs(p)].mx);
}
int query(int p, int l, int r) {
	if(tr[0][p].l >= l && tr[0][p].r <= r) {
		return max(tr[0][p].mx, tr[1][p].mx);
	}
	pushdown(p);
	int res = - inf;
	if(l <= mid) {
		res = max(res, query(ls(p), l, r));
	}
	if(r > mid) {
		res = max(res, query(rs(p), l, r));
	}
	return res;
}
int main() {
	// freopen("_.in", "r", stdin);
	// freopen("_.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	build(1, 1, n);
	for(int i = 1; i <= n; i ++) {
		cin >> h[i] >> a[i] >> b[i];
		if(i + a[i] <= n) {
			ins[i + a[i]].push_back(i);
		}
		del[min(n + 1, i + b[i] + 1)].push_back(i);
	}
	cin >> q;
	for(int i = 1; i <= q; i ++) {
		int l, r;
		cin >> l >> r;
		qwq[r].push_back({l, i});
	}
	for(int i = 1; i <= n; i ++) {
		for(auto it : ins[i]) {
			Ins(1, it);
		}
		for(auto it : del[i]) {
			Del(1, it);
		}
		if(i - a[i] >= 1) {
			push_date(1, max(i - b[i], 1), i - a[i], h[i]);
		}
		for(auto it : qwq[i]) {
			ans[it.id] = query(1, it.l, i);
			if(ans[it.id] < 0) {
				ans[it.id] = -1;
			}
		}
	}
	for(int i = 1; i <= q; i ++) {
		cout << ans[i] << '\n';
	}
	return 0;
}
```
