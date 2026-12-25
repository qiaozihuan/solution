？，怎么题解区几乎都是 $O(n \log^2 n)$ 的做法，来写一下 $O(n \log n)$ 的/kel

------

考虑题目保证线段不交，因此 Bessie 每次下落到的线段都是唯一的。同时，因为题目保证了线段终点的横坐标 $x_2$ 一定大于起点的横坐标 $x_1$，所以 Bessie 必定是从左向右走的，因此她走的路径的形态也不难刻画。

考虑暴力维护路径：每次 $O(n)$ 地暴力寻找落到的线段，并走到这个线段的终点，复杂度为 $O(n^2)$。显然找落到的线段那一步看着更容易维护，于是考虑优化这一步的复杂度。

因为线段都是一次函数，于是可以考虑使用李超线段树。不过我们每次落到的线段都不能高于之前的线段，而李超线段树只能维护在某个横坐标上全局最高的线段，所以看起来爆了。不过考虑，我们每次只需要将所有覆盖当前线段终点且不高于终点的线段加到树当中，这样所有高于终点的线段都不会出现，于是就对了。

于是考虑直接用动态开点李超线段树暴力维护，时间复杂度 $O(n \log n \log V)$，空间复杂度 $O(n \log V)$，其中 $V$ 为值域。

这个做法的时间和空间都有点不牛，有没有更给力一点的做法？

考虑到线段的端点一共只有 $O(n)$ 种，于是我们可以在将线段插入李超树的时候，插入其离散化的下标而非真实的下标。不过注意李超树内部维护的线段还是原先的线段。这样我们就做到了 $O(n \log^2 n)$ 的时间复杂度与 $O(n)$ 的空间复杂度！！1

不过注意到，任意两个线段都不相交这个限制看着非常的强阿！能不能用它让复杂度再给力一点？

当然是可以的！我们知道，普通的李超树中，完全覆盖一个线段树节点的线段之间是没有偏序关系的，因此我们要继续递归维护，但这道题中的线段不交，因此完全覆盖一个节点的线段中必定只有一条有用啊，于是我们就不用继续递归了，时间复杂度也就变成 $O(n \log n)$ 了。

::::info[code]
```cpp line-numbers
#include <bits/stdc++.h>
#define ll long long
#define mid ((l + r) >> 1)

using namespace std;

constexpr int N = 1e5 + 5;

int n;
vector<int> vec;
struct Seg {
	int xl, yl, xr, yr;
	double k, b;
} seg[N];

struct Segment_Tree {
	#define lson (p << 1)
	#define rson (p << 1 | 1)
	
	int L, R;
	struct Node {
		int id;
	} a[N << 3];
	
	void init() {
		L = 0, R = 2 * n;
	}
	
	bool check(int id1, int id2, int x) {
		if (!id1 || !id2) {
			return id1 < id2;
		} else {
			return seg[id1].k * x + seg[id1].b < seg[id2].k * x + seg[id2].b;
		}
	}
	
	void update(int p, int l, int r, int lc, int rc, int id) {
		if (l > rc || r < lc) return;
		if (l >= lc && r <= rc) {
			if (check(a[p].id, id, vec[l])) {
				a[p].id = id;
			}
			return;
		}
		update(lson, l, mid, lc, rc, id);
		update(rson, mid + 1, r, lc, rc, id);
	}
	
	void insert(int l, int r, int id) {
		l = upper_bound(vec.begin(), vec.end(), l) - vec.begin() - 1;
		r = upper_bound(vec.begin(), vec.end(), r) - vec.begin() - 1;
		update(1, L, R, l, r, id);
	}
	
	int query(int p, int l, int r, int x) {
		int res1 = a[p].id, res2;
		if (l == r) {
			return res1;
		}
		if (x <= mid) {
			res2 = query(lson, l, mid, x);
		} else {
			res2 = query(rson, mid + 1, r, x);
		}
		if (check(res1, res2, vec[x])) {
			res1 = res2;
		}
		return res1;
	}
	
	int query(int x) {
		x = upper_bound(vec.begin(), vec.end(), x) - vec.begin() - 1;
		return query(1, L, R, x);
	}
	
	#undef lson
	#undef rson
} ST;

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	
	cin >> n;
	for (int i = 1; i <= n; ++i) {
		cin >> seg[i].xl >> seg[i].yl >> seg[i].xr >> seg[i].yr;
	}
	
	sort(seg + 1, seg + n + 1, [](Seg i, Seg j) {
		return i.xl < j.xl;
	});
	for (int i = 1; i <= n; ++i) {
		if (seg[i].xl == seg[i].xr - 1) {
			seg[i].k = 0;
			seg[i].b = seg[i].yl;
		} else {
			seg[i].k = 1.0 * (seg[i].yr - seg[i].yl) / (seg[i].xr - seg[i].xl);
			seg[i].b = seg[i].yl - seg[i].k * seg[i].xl;
		}
	}
	
	for (int i = 1; i <= n; ++i) {
		vec.push_back(seg[i].xl);
		vec.push_back(seg[i].xr);
	}
	sort(vec.begin(), vec.end());
	vec.erase(unique(vec.begin(), vec.end()), vec.end());
	ST.init();
	
	int x = 0, ans = 0;
	double y = 0;
	for (int i = 1; ; ) {
		for ( ;i <= n && seg[i].xl <= x; ++i) {
			if (seg[i].xr <= x || seg[i].k * x + seg[i].b > y) {
				continue;
			}
			ST.insert(seg[i].xl, seg[i].xr - 1, i);
		}
		int k = ST.query(x);
		if (k <= 0) {
			break;
		}
		x = seg[k].xr;
		y = seg[k].yr;
		++ans;
	}
	
	cout << ans << '\n';
	
	return 0;
}
```
::::
