先将题目中的曼哈顿距离转化成切比雪夫距离。

进行二分，找到最大的一个数满足合法点对数量小于等于 $m$，考虑怎么进行 $check$。

对于切比雪夫距离而言，我们一定有两个点的纵坐标和横坐标差均小于等于 $mid$。

考虑可持久化线段树。将所有点按照 $x$ 坐标大小排序，在线段树上对自己的 $y$ 坐标加 $1$，符合条件的点对可以表示为两个线段树上的区间相减。

输出的时候暴力找到所有点对即可。

时间复杂度 $n\log^2n$。

但是万恶的卡常邪神直接让我们的程序得到了高达 38pts 的分数，可以使用一些方法进行优化：

- 若当前的点对数量大于 $m$，直接返回。
- 查询两个线段树相减时，同时在两颗线段树上查询。

然后就能通过这题啦。

代码：

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
struct node {
	int l, r, ls, rs, sum;
} b[40000007];
int n, m;
struct dot {
	ll x, y;
	int name;
} a[250005];
ll x[250005], y[250005];
int cx, cy, ccnt, rt[250005];
inline int gdx(ll p) {
	if (x[1] > p) return 0;
	return upper_bound(x + 1, x + cx + 2, p) - x - 1;
}
inline int gux(ll p) {
	return upper_bound(x + 1, x + cx + 2, p - 1) - x;
}
inline int gdy(ll p) {
	return upper_bound(y + 1, y + cy + 2, p) - y - 1;
}
inline int guy(ll p) {
	return upper_bound(y + 1, y + cy + 2, p - 1) - y;
}
inline int gx(ll p) {
	return lower_bound(x + 1, x + cx + 1, p) - x;
}
inline int gy(ll p) {
	return lower_bound(y + 1, y + cy + 1, p) - y;
}
inline bool cmpx(dot p, dot q) {
	return p.x < q.x;
}
inline bool cmpy(dot p, dot q) {
	return p.y < q.y;
}
inline int change(int p, int q, int w, int flg) {
	if (flg) {
		b[++ccnt] = b[p];
		p = ccnt;
	}
	if (b[p].l == b[p].r) {
		b[p].sum += w;
		return p;
	}
	b[p].sum += w;
	int mid = (b[p].l + b[p].r) >> 1;
	if (q <= mid) {
		if (!b[p].ls) {
			b[p].ls = ++ccnt;
			b[ccnt] = node{b[p].l, mid, 0, 0, 0};
			flg = 0;
		}
		b[p].ls = change(b[p].ls, q, w, flg);
	} else {
		if (!b[p].rs) {
			b[p].rs = ++ccnt;
			b[ccnt] = node{mid + 1, b[p].r, 0, 0, 0};
			flg = 0;
		}
		b[p].rs = change(b[p].rs, q, w, flg);
	}
	return p;
}
inline int query(int p, int q, int l, int r) {
	if (p == q) return 0;
	if (b[p].l >= l && b[p].r <= r) return b[p].sum - b[q].sum;
	int mid = (b[p].l + b[p].r) >> 1;
	if (r <= mid) return query(b[p].ls, b[q].ls, l, r);
	else if (l > mid) return query(b[p].rs, b[q].rs, l, r);
	return query(b[p].ls, b[q].ls, l, mid) + query(b[p].rs, b[q].rs, mid + 1, r);
}
inline ll solve(ll mid) {
	ll cnt = 0	;
	ccnt = rt[0] = 1;
	b[1] = node{1, cy, 0, 0, 0};
	sort(a + 1, a + n + 1, cmpx);
	a[0].x = a[1].x - 1;
	int op;
	op = 0;
	for (int i = 1; i <= n; i++) {
		if (a[i].x != a[i - 1].x) {
			rt[op + 1] = rt[op];
			op++;
		}
		cnt += query(rt[op], rt[gdx(a[i].x - mid - 1)], guy(a[i].y - mid), gdy(a[i].y + mid)) ;
		if (cnt > m) return m + 1;
		rt[op] = change(rt[op], gy(a[i].y), 1, 1);
	}
	return cnt;
}
vector<ll> ans;
set<int> son[250005];
inline void print(ll p) {
	sort(a + 1, a + n + 1, cmpx);
	int r = 1;
	for (int i = 1; i <= n; i++) {
		while (r < i && a[i].x - a[r].x > p) {
			son[gy(a[r].y)].erase(r);
			r++;
		}
		for (int j = guy(a[i].y - p); j <= gdy(a[i].y + p); j++) {
			for (int k : son[j]) {
				ans.push_back(max(a[i].x - a[k].x, abs(a[i].y - a[k].y)));
			}
		}
		son[gy(a[i].y)].insert(i);
	}
	sort(ans.begin(), ans.end());
	m -= ans.size();
	for (ll i : ans) cout << i << "\n";
	while ((m--) >= 1) cout << p + 1 << "\n";
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> a[i].x >> a[i].y;
		a[i] = dot{a[i].x - a[i].y, a[i].x + a[i].y};
		x[i] = a[i].x, y[i] = a[i].y;
		a[i].name = i;
	}
	sort(x + 1, x + n + 1), sort(y + 1, y + n + 1);
	cx = unique(x + 1, x + n + 1) - x - 1, cy = unique(y + 1, y + n + 1) - y - 1;
	x[cx + 1] = y[cy + 1] = 4000000000;
	ll l = 0, r = 4000000000, mid;
	while (l < r) {
		mid = (l + r + 1) >> 1;
		if (solve(mid) <= m) {
			l = mid;
		} else {
			r = mid - 1;
		}
	}
	print(l);
}
```
