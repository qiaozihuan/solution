跟着三倍经验黑来的，半天没过，最后发现是没判相同。

真不知道这个 NB 的 ds 做法是谁发明的，不过没找到讲清楚的人。。。

先将询问按照右端点排序，然后对于每个右端点，最朴素的做法是枚举所有它左边的点，将它们绝对值的差算出来，将包含它们的区间与这个值取个最小值即可。

但是是 $O(n^4)$ 的，所以就炸了。

对每个点前面的数，考虑分大小两类考虑，第一类是 $>a_i$ 的，第二类是 $<a_i$ 的。（由于要求不相等，所以 $=a_i$ 就没了）

来看 $>a_i$，首先找到在 $i$ 前面第一个大于 $i$ 的，设为 $a_j$，此时更新最值如果一个个暴力更新发现还是会超时，但是有个性质没用到：后面询问的右端点都是 $\geq i$ 的，所以右端点一定包含，就是左端点包不包含的问题了，这里可以把值与 $n$ 做差后放到树状数组上，查询查前缀最值就行了。

接着找下一个 $k$，使得 $a_k>a_i$，但是如果这样找还是会超时的，可以来推一下式子：

如果 $a_k-a_i \geq a_j-a_i$，那么 $k$ 是没有任何意义的，因为 $i$ $j$ 比 $i$ $k$ 优且所有包含 $i$ $k$ 的都包含 $i$ $j$。

推下上面式子就能够得到 $a_k < a_j$

以此类推，那么 $a_k-a_i<a_j-a_k$，为什么是 $a_j - a_k$ 因为 $a_j>a_k$。

如果 $a_k-a_i\geq a_j-a_k$，那么包含 $i$ $k$ 的一定包含 $j$ $k$，而 $j$ $k$ 比 $i$ $k$ 劣，所以显然了。

总和上述式子，得到：$a_i<a_k<\frac{a_i+a_j}{2}$，这个式子 $\log n$ 次就没了，然后这是基于值域的所以可以用一个动态开点值域线段树搞。

$>a_i$ 的同理，就不再展开了。

然后就这么简单就能过这道黑题了，代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define For(i, a, b) for (int i = (a); i <= (b); i ++)
#define foR(i, a, b) for (int i = (a); i >= (b); i --)
using namespace std;
int n, m, cnt;
int x, y, root;
int c[100005], ar[100005], ans[100005];
int a[30000000], ls[30000000], rs[30000000];
inline int read () {
	char ch = getchar ();
	int x = 0;
	while (ch < '0' || ch > '9') ch = getchar ();
	while (ch >= '0' && ch <= '9') {
		x = x * 10 + ch - '0';
		ch = getchar ();
	}
	return x;
}
void upd (int x, int y) {for (; x <= n; x += x & -x) c[x] = min (c[x], y);}
int qry (int x) {return (x == 0 ? 1000000000 : min (c[x], qry (x - (x & -x) ) ) );}
struct Query {int l, r, id;}q[100005];
bool cmp (Query q1, Query q2) {return q1.r < q2.r || q1.r == q2.r && q1.l < q2.l;}
void update (int l, int r, int &k) {
	if (!k) k = ++ cnt;
	if (l == r) {
		a[k] = y;
		return;
	}
	int mid = l + r >> 1;
	if (x <= mid) update (l, mid, ls[k]);
	if (x > mid) update (mid + 1, r, rs[k]);
	a[k] = max (a[ls[k] ], a[rs[k] ]);
}
int query (int l, int r, int k) {
	if (x <= l && y >= r) return a[k];
	int mid = l + r >> 1, res = 0;
	if (x <= mid) res = query (l, mid, ls[k]);
	if (y > mid) res = max (res, query (mid + 1, r, rs[k]) );
	return res;
}
signed main () {
	For (i, 1, 100000) c[i] = 1000000000;
	n = read ();
	m = read ();
	For (i, 1, n) ar[i] = read ();
	For (i, 1, m) {
		q[i].l = read ();
		q[i].r = read ();
		q[i].id = i;
	}
	sort (q + 1, q + m + 1, cmp);
	int r = 0;
	For (i, 1, m) {
		while (r < q[i].r) {
			++ r;
			x = ar[r] + 1;
			y = 1000000000;
			int cur = query (0, 1000000000, 1);
			while (cur && y != ar[r]) {
				upd (n - cur + 1, ar[cur] - ar[r]);
				y = (ar[r] + ar[cur]) / 2;
				cur = query (0, 1000000000, 1);
			}
			if (cur) upd (n - cur + 1, ar[cur] - ar[r]);
			x = 0;
			y = ar[r] - 1;
			cur = query (0, 1000000000, 1);
			while (cur && x != ar[r]) {
				upd (n - cur + 1, ar[r] - ar[cur]);
				x = ceil ( (ar[r] + ar[cur]) / 2.0);
				cur = query (0, 1000000000, 1);
			}
			if (cur) upd (n - cur + 1, ar[r] - ar[cur]);
			x = ar[r];
			y = r;
			update (0, 1000000000, root);
		}
		ans[q[i].id] = qry (n - q[i].l + 1);
	}
	For (i, 1, m) cout << ans[i] << '\n';
	return 0;
}
```
