听说 CSP 前写题解可以加 rp 呢？

其实是简单题？你会注意到先把最大的位置拿出来，假设这个位置是 $p$，查询区间是 $[l,r]$，那么在 $[l,p)$ 的位置可以存多少水取决于其左侧最大值，在 $(p,r]$ 的位置可以存多少水取决于其右侧最大值。所以对于询问 $4$，我们就是求区间前缀和后缀非严格最大值个数，对于询问 $5$，我们就是求区间前缀和后缀最大值的和。这个东西可以单侧递归线段树做，其他操作都是简单操作，直接打懒标记即可。

似乎这篇题解就写完了？那就讲一下这题单侧递归线段树怎么写吧。

考虑区间覆盖操作和区间加操作，要打懒标记，要注意懒标记的下放。

然后是 `push_up`，去考虑经典的单侧递归合并方法，比如我找前缀最大值，就要记录前面的最大值进行单侧递归，这一部分是要 `push_down` 的。

然后区间询问，类似于 `push_up`，要记录前面的最大值，然后单侧递归合并。

看起来这题很难写，但是实际上并没有什么细节，完全就是单侧递归线段树的进阶练手题。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define il inline
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (; ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (; ch >= '0' && ch <= '9'; ch = getchar()) s = (s << 1) + (s << 3) + ch - 48;
	return s * w;
}
const int N = 200005;
int n, q, a[N];
int asg[N << 2], pls[N << 2];
struct node{ int len, s; };
il node operator +(const node &a, const node &b){ return node{a.len + b.len, a.s + b.s}; }
il node operator -(const node &a, const node &b){ return node{a.len - b.len, a.s - b.s}; }
il node operator +(const node &a, const int &x){ return node{a.len, a.s + x}; }
struct Node{
	int mxp, mx, sum;
	node pre, suf;
}tr[N << 2];
il void assign(int p, int l, int r, int k){ tr[p] = Node{l, k, (r - l + 1) * k, node{r - l + 1, (r - l + 1) * k}, node{r - l + 1, (r - l + 1) * k}}, asg[p] = k, pls[p] = 0; }
il void pluss(int p, int l, int r, int k){ tr[p].mx += k, tr[p].sum += (r - l + 1) * k, tr[p].pre.s += (r - l + 1) * k, tr[p].suf.s += (r - l + 1) * k, pls[p] += k; }
il void pushdown(int p, int l, int r){
	int mid = (l + r) >> 1;
	if (~asg[p]) assign(p << 1, l, mid, asg[p]), assign(p << 1 | 1, mid + 1, r, asg[p]), asg[p] = -1;
	if (pls[p]) pluss(p << 1, l, mid, pls[p]), pluss(p << 1 | 1, mid + 1, r, pls[p]), pls[p] = 0;
}
node pushup_pre(int p, int l, int r, int x){
	if (tr[p].mx < x) return node{0, (r - l + 1) * x};
	if (l == r) return {1, tr[p].mx};
	int mid = (l + r) >> 1; pushdown(p, l, r);
	if (tr[p << 1].mx >= x) return pushup_pre(p << 1, l, mid, x) + (tr[p].pre - tr[p << 1].pre);
	return pushup_pre(p << 1 | 1, mid + 1, r, x) + (mid - l + 1) * x;
}
node pushup_suf(int p, int l, int r, int x){
	if (tr[p].mx < x) return node{0, (r - l + 1) * x};
	if (l == r) return {1, tr[p].mx};
	int mid = (l + r) >> 1; pushdown(p, l, r);
	if (tr[p << 1 | 1].mx >= x) return pushup_suf(p << 1 | 1, mid + 1, r, x) + (tr[p].suf - tr[p << 1 | 1].suf);
	return pushup_suf(p << 1, l, mid, x) + (r - mid) * x;
}
void pushup(int p, int l, int r){
	int mid = (l + r) >> 1;
	tr[p].mx = max(tr[p << 1].mx, tr[p << 1 | 1].mx), tr[p].sum = tr[p << 1].sum + tr[p << 1 | 1].sum;
	if (tr[p << 1].mx == tr[p].mx) tr[p].mxp = tr[p << 1].mxp; else tr[p].mxp = tr[p << 1 | 1].mxp;
	tr[p].pre = tr[p << 1].pre + pushup_pre(p << 1 | 1, mid + 1, r, tr[p << 1].mx);
	tr[p].suf = tr[p << 1 | 1].suf + pushup_suf(p << 1, l, mid, tr[p << 1 | 1].mx);
}
void build(int p, int l, int r){
	asg[p] = -1;
	if (l == r) return tr[p] = Node{l, a[l], a[l], node{1, a[l]}, node{1, a[l]}}, void();
	int mid = (l + r) >> 1;
	build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r), pushup(p, l, r);
}
void assigned(int p, int l, int r, int nl, int nr, int k){
	if (nl <= l && r <= nr) return assign(p, l, r, k);
	int mid = (l + r) >> 1; pushdown(p, l, r);
	if (nl <= mid) assigned(p << 1, l, mid, nl, nr, k);
	if (nr > mid) assigned(p << 1 | 1, mid + 1, r, nl, nr, k);
	pushup(p, l, r);
}
void add(int p, int l, int r, int nl, int nr, int k){
	if (nl <= l && r <= nr) return pluss(p, l, r, k);
	int mid = (l + r) >> 1; pushdown(p, l, r);
	if (nl <= mid) add(p << 1, l, mid, nl, nr, k);
	if (nr > mid) add(p << 1 | 1, mid + 1, r, nl, nr, k);
	pushup(p, l, r);
}
node ask_pre(int p, int l, int r, int nl, int nr, int &mx){
	if (nl <= l && r <= nr){
		node t = pushup_pre(p, l, r, mx);
		return mx = max(mx, tr[p].mx), t;
	}
	int mid = (l + r) >> 1; node ans = {0, 0}; pushdown(p, l, r);
	if (nl <= mid) ans = ans + ask_pre(p << 1, l, mid, nl, nr, mx);
	if (nr > mid) ans = ans + ask_pre(p << 1 | 1, mid + 1, r, nl, nr, mx);
	return ans;
}
node ask_suf(int p, int l, int r, int nl, int nr, int &mx){
	if (nl <= l && r <= nr){
		node t = pushup_suf(p, l, r, mx);
		return mx = max(mx, tr[p].mx), t;
	}
	int mid = (l + r) >> 1; node ans = {0, 0}; pushdown(p, l, r);
	if (nr > mid) ans = ans + ask_suf(p << 1 | 1, mid + 1, r, nl, nr, mx);
	if (nl <= mid) ans = ans + ask_suf(p << 1, l, mid, nl, nr, mx);
	return ans;
}
pair<int, int> ask_mxp(int p, int l, int r, int nl, int nr){
	if (nl <= l && r <= nr) return {tr[p].mx, tr[p].mxp};
	int mid = (l + r) >> 1; pushdown(p, l, r);
	if (nr <= mid) return ask_mxp(p << 1, l, mid, nl, nr);
	if (nl > mid) return ask_mxp(p << 1 | 1, mid + 1, r, nl, nr);
	pair <int, int> A = ask_mxp(p << 1, l, mid, nl, nr), B = ask_mxp(p << 1 | 1, mid + 1, r, nl, nr);
	return (A.first >= B.first) ? A : B;
}
int ask(int p, int l, int r, int nl, int nr){
	if (nl <= l && r <= nr) return tr[p].sum;
	int mid = (l + r) >> 1, ans = 0; pushdown(p, l, r);
	if (nl <= mid) ans += ask(p << 1, l, mid, nl, nr);
	if (nr > mid) ans += ask(p << 1 | 1, mid + 1, r, nl, nr);
	return ans;
}
signed main(){
	n = rd(), q = rd();
	for (int i = 1; i <= n; i++) a[i] = rd();
	build(1, 1, n);
	for (int op, l, r, x, k; q--;){
		op = rd();
		if (op == 1) x = rd(), k = rd(), assigned(1, 1, n, x, x, k);
		if (op == 2) l = rd(), r = rd(), k = rd(), assigned(1, 1, n, l, r, k);
		if (op == 3) l = rd(), r = rd(), k = rd(), add(1, 1, n, l, r, k);
		if (op == 4){
			l = rd(), r = rd();
			int p = ask_mxp(1, 1, n, l, r).second, ans = 1, mx = -1;
			if (l < p) ans += ask_pre(1, 1, n, l, p - 1, mx).len, mx = -1;
			if (p < r) ans += ask_suf(1, 1, n, p + 1, r, mx).len, mx = -1;
			printf ("%lld\n", ans);
		}
		if (op == 5){
			l = rd(), r = rd();
			pair <int, int> now = ask_mxp(1, 1, n, l, r);
			int M = now.first, p = now.second, ans = M - ask(1, 1, n, l, r), mx = -1;
			if (l < p) ans += ask_pre(1, 1, n, l, p - 1, mx).s, mx = -1;
			if (p < r) ans += ask_suf(1, 1, n, p + 1, r, mx).s, mx = -1;
			printf ("%lld\n", ans);
		}
	}
	return 0;
}

```
:::
