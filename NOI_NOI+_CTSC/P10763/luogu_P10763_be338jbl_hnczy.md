这道题也是非常的抽象。

部分分就是一个阶梯状的多边形。每一次判断两个点是否合法即可。

满分整体的思路就是一个对于 $y$ 的扫描线，分别对 $x$ 为奇数和 $x$ 为偶数的线段进行叠加，看是否有奇数的长度的区间。 用两个线段树维护即可。

如何记答案？

第一，可以在每一个竖直的线段都搞完了就可以了。

第二，横坐标为当前的奇偶性的在这个横坐标所有的竖直的线段都做完了之后还是有长度为奇数的线段就可以记答案直接输出。

思路知道了，还需要一些细节：

$y$ 需要离散化。

每次在加入的时候需要判断另一个奇偶性的这一个区间不能有值。

在一条线段的中间的点可以直接删除。

大概就这么多了，但是写的时候还是需要把细节列出才好写。

```c++
#include <bits/stdc++.h>
#define ls p<<1
#define rs p<<1|1
using namespace std;
const int N = 2e5 + 5;
int n, m, x[N], y[N], b[N], cnt, tot;
struct Line {
	int l, r, x, op;
	bool operator<(const Line &a) const {
		return x < a.x;
	}
} li[N];
void init() {
	int now = 1;
	for (int i = 2; i <= n; ++i)
		if (x[i] == x[i - 1])
			li[++cnt] = { y[i - 1], y[i], x[i] };
	if (x[n] == x[1])
		li[++cnt] = { y[n], y[1], x[1] };
	for (int i = 2; i <= cnt; ++i) {
		if (li[now].x == li[i].x)
			li[now].r = li[i].r;
		else li[++now] = li[i];
	}
	while (now && li[now].x == li[1].x) li[1].l = li[now--].l;
	cnt = now;
	for (int i = 1; i <= cnt; ++i) b[++tot] = li[i].l, b[++tot] = li[i].r;
	sort(li + 1, li + cnt + 1);
	sort(b + 1, b + tot + 1);
	tot = unique(b + 1, b + tot + 1) - b - 1;
	bool opt = 0;
	if (li[1].l > li[1].r)opt = 1;
	for (int i = 1; i <= cnt; ++i) {
		if (li[i].l > li[i].r) {
			swap(li[i].l, li[i].r);
			li[i].op = opt;
		} else li[i].op = opt ^ 1;
		li[i].l = lower_bound(b + 1, b + tot + 1, li[i].l) - b;
		li[i].r = lower_bound(b + 1, b + tot + 1, li[i].r) - b - 1;
		//cout<<li[i].r <<endl;
	}
}
struct Node {
	int len, l, r, sum;
	bool flag;
	Node operator+(const Node &a) const {
		Node res;
		res.len = len + a.len;
		res.flag = flag | a.flag;
		res.sum = sum + a.sum;
		if (l == len)
			res.l = l + a.l;
		else {
			res.l = l;
			if (a.l != a.len)
				res.flag |= r + a.l & 1;
		}
		if (a.r == a.len)res.r = r + a.r;
		else res.r = a.r;
		return res;
	}
	Node operator+(const int &a) const {
		Node res;
		res.len = len;
		res.l = res.r = res.sum = a * len;
		res.flag = 0;
		return res;
	}
	bool check() {
		return flag | (l & 1) | (r & 1);
	}
};
struct Seg {
	Node c[N << 2];
	int tag[N << 2];
	void pushup(int p) {
		c[p] = c[ls] + c[rs];
	}
	void pushtag(int p, int v) {
		tag[p] = v;
		c[p] = c[p] + v;
	}
	void pushdown(int p) {
		if (tag[p] != -1) {
			pushtag(ls, tag[p]);
			pushtag(rs, tag[p]);
			tag[p] = -1;
		}
	}
	void build(int p, int l, int r) {
		if (l == r) {
			c[p] = { b[l + 1] - b[l], 0, 0, 0, 0 };
			tag[p] = -1;
			return;
		}
		int mid = l + r >> 1;
		build(ls, l, mid), build(rs, mid + 1, r);
		pushup(p);
	}
	void change(int p, int l, int r, int L, int R, int v) {
		if (l >= L && r <= R)
			return pushtag(p, v);
		pushdown(p);
		int mid = l + r >> 1;
		if (mid >= L)
			change(ls, l, mid, L, R, v);
		if (mid < R)
			change(rs, mid + 1, r, L, R, v);
		pushup(p);
	}
	Node query(int p, int l, int r, int L, int R) {
		if (l >= L && r <= R)
			return c[p];
		pushdown(p);
		int mid = l + r >> 1;
		if (mid >= L && mid < R)
			return query(ls, l, mid, L, R) + query(rs, mid + 1, r, L, R);
		if (mid < R)
			return query(rs, mid + 1, r, L, R);
		return query(ls, l, mid, L, R);
	}
	bool check() {
		return c[1].sum != 0;
	}
} seg[2];
int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; ++i) scanf("%d%d", &x[i], &y[i]);
	init();
	tot--;
	seg[0].build(1,1,tot);
	seg[1].build(1,1,tot);
	int ans = 0;
	for (int i = 1; i <= cnt; ++i) {
		int l = li[i].l, r = li[i].r, f = li[i].x & 1;
		if (seg[f^1].query(1, 1, tot , l, r).sum)
			break;
		seg[f].change(1,1,tot,l,r,li[i].op);
		if(i==cnt){
			ans=m;
			break;
		}
		if (li[i].x != li[i + 1].x) {
			if (seg[0].c[1].check() || seg[1].c[1].check())
				break;
			if (!seg[0].check() && seg[1].check()) {
				ans = li[i + 1].x;
				if (ans%2==0)--ans;
			}
			if (seg[0].check() && !seg[1].check()) {
				ans = li[i + 1].x;
				if (ans&1)--ans;
			}
		}
		//cout<<ans<<endl;
	}//
	printf("%d", ans);
	return 0;
}
```

~~线段树写错了也是服了~~
