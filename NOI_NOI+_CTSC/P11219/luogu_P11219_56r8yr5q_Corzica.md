先考虑对于固定的一个序列的情况。

我们可以观察得到一个结论：yy 只会操作最左侧的符合条件的区间和最右侧的符合条件的区间。这个结论其实不难理解，yy 肯定希望场上尽可能多的存在蓝色，分开来能尽可能减少一次染红带来的损失。

那么，我们就不难想到怎么判定胜负。**yy 能赢当且仅当最左侧的能被操作到的点和最右侧的能被操作到的点所形成的区间不能被一次染成红色或者存在一个数无法被染红**。

有数字无法被染红时的结论显然，下面假定所有数字均能被一次操作染红。

接下来会给出剩余部分的证明。

充分性：因为 yoyo 的一次操作不能覆盖这个最大区间，所以一次操作至多会让两个端点中的一个被覆盖，我们只需要把那个端点染回来即可，这样 yoyo 始终无法染成全红，即 yy 赢。

必要性：如果一次操作能够覆盖这个最大区间，那么 yoyo 可以先将最大区间外的数字全部染完，然后用一次操作把这个最大区间染红。

有了这个结论之后就很好做了，只需要在线段树上维护区间最大值用来判断有没有数字无法被染，维护每一个长度为 $c_2$ 的区间和，询问时二分得到最左侧和最右侧符合条件的点。如果区间长度小于 $c_2$，只需判断能否一次染红和一次染蓝，所以还要维护区间和。

时间复杂度 $O(n\log n)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
long long a[400005], sum[400005];
struct SGT {
	struct node {
		int l, r;
		long long sum, maxn;
	} b[1200005];
	inline void update(int p) {
		b[p].sum = b[2 * p].sum + b[2 * p + 1].sum;
		b[p].maxn = max(b[2 * p].maxn, b[2 * p + 1].maxn);
	}
	inline void build(int p, int l, int r) {
		b[p].l = l, b[p].r = r;
		if (l == r) {
			b[p].maxn = b[p].sum = a[l];
			return;
		}
		build(2 * p, l, (l + r) >> 1);
		build(2 * p + 1, ((l + r) >> 1) + 1, r);
		update(p);
	}
	inline void change(int p, int q, long long w) {
		if (b[p].l == b[p].r) {
			b[p].sum = b[p].maxn = w;
			return;
		}
		if (q <= ((b[p].l + b[p].r) >> 1)) change(2 * p, q, w);
		else change(2 * p + 1, q, w);
		update(p);
	}
	inline long long querysum(int p, int l, int r) {
		if (b[p].l >= l && b[p].r <= r) return b[p].sum;
		int mid = (b[p].l + b[p].r) >> 1;
		long long cnt = 0;
		if (l <= mid) cnt += querysum(2 * p, l, r);
		if (r > mid) cnt += querysum(2 * p + 1, l, r);
		return cnt;
	}
	inline long long querymax(int p, int l, int r) {
		if (b[p].l >= l && b[p].r <= r) return b[p].maxn;
		int mid = (b[p].l + b[p].r) >> 1;
		long long cnt = 0;
		if (l <= mid) cnt = querymax(2 * p, l, r);
		if (r > mid) cnt = max(cnt, querymax(2 * p + 1, l, r));
		return cnt;
	}
} t;
int c, w, cc, ww;
struct SGTS {
	struct node {
		int l, r;
		long long tag, maxn;
	} b[1200005];
	inline void ads(int p, long long q) {
		b[p].tag += q, b[p].maxn += q;
	}
	inline void push_down(int p) {
		if (b[p].tag) {
			ads(2 * p, b[p].tag), ads(2 * p + 1, b[p].tag);
			b[p].tag = 0;
		}
	}
	inline void update(int p) {
		b[p].maxn = max(b[2 * p].maxn, b[2 * p + 1].maxn);
	}
	inline void build(int p, int l, int r) {
		b[p].l = l, b[p].r = r;
		if (l == r) {
			b[p].maxn = sum[l + cc - 1] - sum[l - 1];
			return;
		}
		build(2 * p, l, (l + r) >> 1);
		build(2 * p + 1, ((l + r) >> 1) + 1, r);
		update(p);
	}
	inline void change(int p, int l, int r, long long w) {
		if (b[p].l >= l && b[p].r <= r) {
			ads(p, w);
			return;
		}
		push_down(p);
		int mid = (b[p].l + b[p].r) >> 1;
		if (l <= mid) change(2 * p, l, r, w);
		if (r > mid) change(2 * p + 1, l, r, w);
		update(p);
	}
	inline int queryl(int p, int l, int r) {
		if (b[p].maxn < ww) return b[p].r + 1;
		if (b[p].l == b[p].r) return b[p].r;
		push_down(p);
		if (b[p].l >= l && b[p].r <= r) {
			if (b[2 * p].maxn >= ww) return queryl(2 * p, l, r);
			return queryl(2 * p + 1, l, r);
		}
		int mid = (b[p].l + b[p].r) >> 1;
		if (r <= mid) return queryl(2 * p, l, r);
		if (l > mid) return queryl(2 * p + 1, l, r);
		int op = queryl(2 * p, l, mid);
		if (op == mid + 1) return queryl(2 * p + 1, mid + 1, r);
		return op;
	}
	inline int queryr(int p, int l, int r) {
		if (b[p].maxn < ww) return b[p].l - 1;
		if (b[p].l == b[p].r) return b[p].r;
		push_down(p);
		if (b[p].l >= l && b[p].r <= r) {
			if (b[2 * p + 1].maxn >= ww) return queryr(2 * p + 1, l, r);
			return queryr(2 * p, l, r);
		}
		int mid = (b[p].l + b[p].r) >> 1;
		if (r <= mid) return queryr(2 * p, l, r);
		if (l > mid) return queryr(2 * p + 1, l, r);
		int op = queryr(2 * p + 1, mid + 1, r);
		if (op == mid) return queryr(2 * p, l, mid);
		return op;
	}
} tt;
int n, m;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> c >> cc >> w >> ww;
	c = min(c, n), cc = min(cc, n);
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		sum[i] = sum[i - 1] + a[i];
	}
	int op, p, q;
	t.build(1, 1, n);
	tt.build(1, 1, n - cc + 1);
	for (int i = 1; i <= m; i++) {
		cin >> op;
		if (op == 1) {
			cin >> p >> q;
			a[p] += q;
			t.change(1, p, a[p]);
			tt.change(1, max(p - cc + 1, 1), min(p, n - cc + 1), q);
		} else {
			cin >> p >> q;
			if (t.querymax(1, p, q) > w) {
				cout << "tetris\n";
			} else {
				if (q - p + 1 < cc) {
					if (t.querysum(1, p, q) < ww) {
						cout << "cont\n";
					} else if (q - p + 1 <= c && t.querysum(1, p, q) <= w) {
						cout << "cont\n";
					} else {
						cout << "tetris\n";
					}
				} else {
					int ops = tt.queryl(1, p, q - cc + 1), opp = tt.queryr(1, p, q - cc + 1);
					if (ops > opp) {
						cout << "cont\n";
					} else {
						opp += cc - 1;
						if (opp - ops + 1 <= c && t.querysum(1, ops, opp) <= w) {
							cout << "cont\n";
						} else {
							cout << "tetris\n";
						}
					}
				}
			}
		}
	}
}
```
