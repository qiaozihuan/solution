下面介绍的是吉司机线段树（Segment Tree Beats）。

吉司机线段树是一种支持区间加和区间 chkmax / chkmin 的数据结构，他本质是一棵线段树维护的几个信息，以 chkmax 为例，重要的有 $min,sec,sum$。

我们现在有一个区间 $[l,r]$ 要进行 chkmax $v$ 操作，那么具体流程如下：

- 当 $min\leq v$，那么显然不会产生任何操作，直接返回。
- 当 $min<v\leq sec$，我们把所有的 $min$ 改为 $v$，并打上一个修改的 tag，下次操作到这记得 pushdown。
- 当 $sec>v$，我们递归下去，直到出现上述两种情况之一。

这么做复杂度均摊是 $O(n \log^2 n)$ 的，我们来分析一下。

重点是 $min<v\leq sec$ 的操作，由于数的种类算上操作总数一共只有 $O(n)$ 种，那么我们把 $min$ 改成 $v$ 相当于删掉一种，那么这个操作只会执行 $O(n)$ 次。

但是由于我们有区间加操作，会使得某些被消除掉的数字又变得突出，不过由于线段树上分为 $\log n$ 个线段处理，所以一次只会有 $\log n$ 个节点，故数的总类别数其实是 $O(n \log n)$ 的。结合每次递归下去 $\log n$，总复杂度 $O(n \log ^2 n)$。

```cpp
const int N = 3e5 + 19, inf = 1e18;
int n, q, a[N];
struct SegTree {
	int t[N << 2], mn[N << 2], sec[N << 2], tag[N << 2], lzy[N << 2];
	#define ls (k << 1)
	#define rs (k << 1 | 1)
	#define mid ((l + r) >> 1)
	void pushup(int k) {
		if (mn[ls] == mn[rs]) {
			mn[k] = mn[ls]; sec[k] = min(sec[ls], sec[rs]); t[k] = t[ls] + t[rs];
		} else if (mn[ls] < mn[rs]) {
			mn[k] = mn[ls]; sec[k] = min(sec[ls], mn[rs]); t[k] = t[ls];
		} else {
			mn[k] = mn[rs]; sec[k] = min(sec[rs], mn[ls]); t[k] = t[rs];
		}
	}
	void build(int k, int l, int r) {
		lzy[k] = -1;
		if (l == r) return t[k] = 1, mn[k] = a[l], sec[k] = inf, void();
		build(ls, l, mid); build(rs, mid+1, r);
		pushup(k);
	}
	void mktag(int k, int w) {
		if (mn[k] > -inf) mn[k] += w;
		if (sec[k] < inf && sec[k] > -inf) sec[k] += w;
		if (tag[k] > -inf) tag[k] += w;
		if (lzy[k] > -inf) lzy[k] += w;
	}
	void pushdown(int k) {
		if (tag[k]) {
			mktag(ls, tag[k]); mktag(rs, tag[k]);
			tag[k] = 0;
		}
		if (~lzy[k]) {
			if (mn[ls] < lzy[k]) mn[ls] = lzy[ls] = lzy[k];
			if (mn[rs] < lzy[k]) mn[rs] = lzy[rs] = lzy[k];
			lzy[k] = -1;
		}
	}
	void add(int k, int l, int r, int L, int R, int w) {
		if (L <= l && r <= R) return mktag(k, w), void();
		pushdown(k);
		if (L <= mid) add(ls, l, mid, L, R, w);
		if (R > mid) add(rs, mid+1, r, L, R, w);
		pushup(k); 
	}
	void chkmax(int k, int l, int r, int L, int R, int w) {
		if (mn[k] >= w) return ;
		if (L <= l && r <= R) {
			if (sec[k] > w) {
				if (l < r) pushdown(k);
				mn[k] = lzy[k] = w;
				return ;
			}
		}
		pushdown(k);
		if (L <= mid) chkmax(ls, l, mid, L, R, w);
		if (R > mid) chkmax(rs, mid+1, r, L, R, w);
		pushup(k);
	}
	int query(int k, int l, int r, int L, int R) {
		if (L <= l && r <= R) return mn[k] ? 0 : t[k];
		pushdown(k);
		int ans = 0;
		if (L <= mid) ans += query(ls, l, mid, L, R);
		if (R > mid) ans += query(rs, mid+1, r, L, R);
		return ans;
	}
} seg;
signed main() {
	read(n, q); for (int i=1;i<=n;++i) read(a[i]);
	seg.build(1, 1, n);
	while (q--) {
		int op, x, y, c;
		read(op, x, y);
		if (op == 3) write(seg.query(1, 1, n, x, y));
		else {
			read(c);
			if (op == 1) seg.add(1, 1, n, x, y, -inf), seg.chkmax(1, 1, n, x, y, c);
			else seg.add(1, 1, n, x, y, c), seg.chkmax(1, 1, n, x, y, 0);
		}
	}
	return 0;
}
```
