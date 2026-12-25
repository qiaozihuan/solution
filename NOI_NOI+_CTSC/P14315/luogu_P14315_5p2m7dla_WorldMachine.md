结论：记竞赛图 $G$ 的入度序列为 $d$，将 $d$ 从小到大排序得到 $d'$，则 $G$ 中强连通分量的个数即为：
$$
\sum_{i=1}^n\left[\sum_{j=1}^id'_j=\binom i2\right]
$$
理解一下，首先，将竞赛图 $G$ 缩点后会得到一个链状 DAG，每个分量向它后面的所有分量连边。证明考虑逐个加入分量，出边一定在入边的后面，否则成环，因此找到分界点插入即可。

然后需要说明，若 $u$ 所在分量排在 $v$ 所在分量之前，则 $d_u<d_v$。考虑 $v$ 所在分量前的所有分量，设其大小和为 $s$。由于是竞赛图，对于其中的每个点 $x$，其到 $v$ 均有连边，故 $d_v\ge s$；由于 $u$ 所在分量在 $v$ 之前，且 $v$ 之后的点不会向 $u$ 连边（否则产生环），故 $d_u<s$，则 $d_u<d_v$。

现按拓扑序遍历每个分量，设遍历到的分量中的点集为 $S$，那么有 $\sum\limits_{v\in S}d_v=\dbinom{|S|}2$。将 $d$ 从小到大排序后，可等价于按照拓扑序遍历，当 $\sum\limits_{i=1}^md'_i=\dbinom m2$ 时，设上一个符合条件的是 $m'$，则编号在 $(m',m]$ 内的点就构成了一个强连通分量。

---

考虑如何动态地维护该结论。翻转一条边，就相当于将该边的其中一个顶点的入度 $-1$，另一个顶点的入度 $+1$。由于 $d_u$ 的变化量至多为 $1$，可以发现排序后的 $d$ 序列中元素的相对位置不会发生改变，直接找到对应的值域段中第一个/最后一个元素，对其单点修改即可。

对于排序后的 $d$ 序列的前缀和数组，翻转一条边相当于对一个区间 $\pm 1$，先通过上面的方式将每次操作对应的修改区间搞出来，然后为了方便查询，将前缀和数组下标为 $i$ 的位置的值减去 $\dbinom i2$，其实也就是将每个位置的初始值设成 $0$。

于是现在要支持区间 $\pm 1$，同时维护全局 $0$ 的个数。如果你很魔怔的话可以使用分块，整块在打 tag 的同时更新答案，散块直接暴力扫一遍重构。注意到前缀和的值域只会在 $-n\sim n$ 之间，直接开数组就能存下，不需要离散化或者哈希表之类的东西，可以省下很多常数，使用逐块处理可以比较容易地做到 $\mathcal O(m\sqrt n)$ 时间和 $\mathcal O(n)$ 空间。

分块的代码：

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
const int N = 2e5 + 5, B = 447;
int n, m, d[N], D[N], l[N], r[N], w[N], a[N], b[N << 1], ans[N];
gp_hash_table<ll, bool> mp;
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) d[i] = D[i] = i - 1;
	for (int i = 1, u, v; i <= m; i++) {
		cin >> u >> v;
		if (u > v) swap(u, v);
		bool &fl = mp[(ll)u * n + v];
		if (!fl) {
			int x = upper_bound(D + 1, D + 1 + n, d[u]) - D - 1; d[u]++, D[x]++;
			int y = lower_bound(D + 1, D + 1 + n, d[v]) - D; d[v]--, D[y]--;
			if (x < y) l[i] = x, r[i] = y - 1, w[i] = 1;
			else l[i] = y, r[i] = x - 1, w[i] = -1;
		} else {
			int x = lower_bound(D + 1, D + 1 + n, d[u]) - D; d[u]--, D[x]--;
			int y = upper_bound(D + 1, D + 1 + n, d[v]) - D - 1; d[v]++, D[y]++;
			if (x < y) l[i] = x, r[i] = y - 1, w[i] = -1;
			else l[i] = y, r[i] = x - 1, w[i] = 1;
		}
		fl ^= 1;
	}
	ans[0] = n;
	for (int L = 1, R = min(B, n); L <= n; L = R + 1, R = min(R + B, n)) {
		int tg = 0; b[n] = R - L + 1;
		for (int i = 1; i <= m; i++) {
			if (l[i] > r[i] || r[i] < L || l[i] > R) continue;
			ans[i] -= b[n - tg];
			if (l[i] <= L && R <= r[i]) tg += w[i];
			else for (int j = max(L, l[i]), _r = min(R, r[i]); j <= _r; j++) b[n + a[j]]--, b[n + (a[j] += w[i])]++;
			ans[i] += b[n - tg];
		}
		for (int i = L; i <= R; i++) b[n + a[i]] = 0;
	}
	for (int i = 1; i <= m; i++) cout << (ans[i] += ans[i - 1]) << '\n';
}
```

---

但是注意到一个事实：$\sum\limits_{i=1}^md_i'\ge\dbinom m2$，这意味着我们维护的数组中始终没有负数，因此只需要线段树维护区间加减以及全局最小值个数就做完了，这样复杂度就是 $\mathcal O(n\log n)$ 的，彻底绷不住了。

代码如下：

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
const int N = 2e5 + 5;
int n, m, d[N], D[N], mn[N << 2], cn[N << 2], tg[N << 2];
gp_hash_table<ll, bool> mp;
#define lc p << 1
#define rc lc | 1
void build(int p, int l, int r) {
	cn[p] = r - l + 1;
	if (l == r) return;
	int mid = l + r >> 1;
	build(lc, l, mid), build(rc, mid + 1, r);
}
void psd(int p) { if (tg[p]) mn[lc] += tg[p], tg[lc] += tg[p], mn[rc] += tg[p], tg[rc] += tg[p], tg[p] = 0; }
void upd(int p, int l, int r, int L, int R, int v) {
	if (L > R) return;
	if (L <= l && r <= R) return mn[p] += v, tg[p] += v, void();
	int mid = l + r >> 1; psd(p);
	if (L <= mid) upd(lc, l, mid, L, R, v);
	if (R > mid) upd(rc, mid + 1, r, L, R, v);
	mn[p] = min(mn[lc], mn[rc]), cn[p] = 0;
	if (mn[lc] == mn[p]) cn[p] += cn[lc];
	if (mn[rc] == mn[p]) cn[p] += cn[rc];
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) d[i] = D[i] = i - 1;
	build(1, 1, n);
	for (int i = 1, u, v; i <= m; i++) {
		cin >> u >> v;
		if (u > v) swap(u, v);
		bool &fl = mp[(ll)u * n + v];
		if (!fl) {
			int x = upper_bound(D + 1, D + 1 + n, d[u]) - D - 1; d[u]++, D[x]++;
			int y = lower_bound(D + 1, D + 1 + n, d[v]) - D; d[v]--, D[y]--;
			if (x < y) upd(1, 1, n, x, y - 1, 1);
			else upd(1, 1, n, y, x - 1, -1);
		} else {
			int x = lower_bound(D + 1, D + 1 + n, d[u]) - D; d[u]--, D[x]--;
			int y = upper_bound(D + 1, D + 1 + n, d[v]) - D - 1; d[v]++, D[y]++;
			if (x < y) upd(1, 1, n, x, y - 1, -1);
			else upd(1, 1, n, y, x - 1, 1);
		}
		fl ^= 1, cout << cn[1] << '\n';
	}
}
```
