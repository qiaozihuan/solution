### 思路

首先我们要考虑询问操作如何查询一个所有等级都小于 $L_q$ 的块，考虑使用 kruskal 重构树，把所有点按照 $L$ 升序排序后遍历所有点，如果其邻居所在的根的 $L_{i,j}$ 小于等于自身就用并查集合并，我们要查询的区域就变成了一块子树。随后子树显然可以用 dfs 序转化为区间。

问题变成单点修改和查询一个区间的颜色种类。查询区间颜色种类是一个经典的静态二维数点问题，加入单点修改后变为动态二维数点问题，考虑使用 cdq 分治解决。时间复杂度 $O(n\log n\log k)$，其中 $n=R\times C$，$k$ 为最大颜色。

具体细节看代码。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lowbit(x) (x&-x)
int n, m, k, rt, mxp, cnt, ans[500005], ld[500005], rd[500005], t[1000005], tot, fa[500005], L[500005], P[500005], a[500005], f[55][500005];
int dx[] = {0, 1, -1, 0, 0};
int dy[] = {0, 0, 0, 1, -1};
int lst[500005];
set<int> pos[500005];
vector<int> e[500005];
struct ops {
	int op, l, r, id, val;
} q[500005], eq[1000005], ls[1000005];
inline int arr(int x, int y) {
	return m * (x - 1) + y;
}
inline bool cmp(int x, int y) {
	return L[x] < L[y];
}
int getfa(int x) {
	if (fa[x] == x) return x;
	return fa[x] = getfa(fa[x]);
}
void dfs(int u) {
	ld[u] = ++tot;
	q[tot].op = 1;
	q[tot].r = tot;
	q[tot].l = P[u];
	for (int i = 1; i <= 22; i++) f[i][u] = f[i - 1][f[i - 1][u]];
	for (auto v : e[u]) {
		f[0][v] = u;
		dfs(v);
	}
	rd[u] = tot;
}
inline void add(int x, int c) {
	for (; x <= n * m + 2; x += lowbit(x)) {
		t[x] += c;
	}
	return ;
}
inline int ask(int x) {
	int res = 0;
	for (; x; x -= lowbit(x)) {
		res += t[x];
	}
	return res;
}
inline bool cmp1(ops x, ops y) {
	if (x.r == y.r) return abs(x.op) < abs(y.op);
	return x.r < y.r;
}
int jump(int u, int x) {
	if (L[u] > x) return 0;
	for (int i = 22; i >= 0; i--) {
		if (L[f[i][u]] <= x) u = f[i][u];
	}
	return u;
}
int num;
void update(int x, int val) {
	auto it = pos[P[x]].find(ld[x]);
	if (it == pos[P[x]].end()) return;
	int pre = 0, nxt = 0;
	if (it != pos[P[x]].begin()) {
		pre = *prev(it);
	}
	auto nit = next(it);
	if (nit != pos[P[x]].end()) {
		nxt = *nit;
	}
	if (pre) {
		eq[++num] = {1, ld[x], pre, 0, -val};
	}
	eq[++num] = {1, ld[x], ld[x], 0, val};
	if (nxt) {
		eq[++num] = {1, nxt, ld[x], 0, -val};
		if (pre) {
			eq[++num] = {1, nxt, pre, 0, val};
		}
	}
}
void cdq(int l, int r) {
	if (l == r) return;
	int mid = (l + r) >> 1;
	cdq(l, mid);
	cdq(mid + 1, r);
	int i = l, j = mid + 1, k = l;
	while (i <= mid && j <= r) {
		if (eq[i].l <= eq[j].l) {
			if (eq[i].op == 1) add(eq[i].r, eq[i].val);
			ls[k++] = eq[i++];
		} else {
			if (eq[j].op == 2) ans[eq[j].id] += ask(n * m) - ask(eq[j].r - 1);
			ls[k++] = eq[j++];
		}
	}
	while (j <= r) {
		if (eq[j].op == 2) ans[eq[j].id] += ask(n * m) - ask(eq[j].r - 1);
		ls[k++] = eq[j++];
	}
	for (int p = l; p < i; p++) if (eq[p].op == 1) add(eq[p].r, -eq[p].val);
	while (i <= mid) ls[k++] = eq[i++];
	for (int p = l; p <= r; p++) eq[p] = ls[p];
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m >> k;
	for (int i = 1; i <= n * m; i++) cin >> L[i];
	for (int i = 1; i <= n * m; i++) {
		cin >> P[i];
		mxp = max(mxp, P[i]);
	}
	for (int i = 1; i <= n * m; i++) fa[i] = i, a[i] = i;
	sort(a + 1, a + n * m + 1, cmp);
	for (int i = 1; i <= n * m; i++) {
		int x = (a[i] - 1) / m + 1, y = (a[i] - 1) % m + 1;
		for (int j = 1; j <= 4; j++) {
			int xx = x + dx[j], yy = y + dy[j];
			if (xx <= 0 || yy <= 0 || xx > n || yy > m) continue;
			int gx = getfa(arr(x, y)), gy = getfa(arr(xx, yy));
			if (gx == gy) continue;
			if (L[gx] < L[gy]) continue;
			fa[gy] = gx;
			e[gx].push_back(gy);
		}
	}
	for (int i = 1; i <= n * m; i++) if (fa[i] == i) rt = i;
	dfs(rt);
	L[0] = 0x3f3f3f3f3f3f;
	for (int i = 1; i <= n * m; i++) {
		pos[P[i]].insert(ld[i]);
		update(i, 1);
	}
	for (int i = 1, op; i <= k; i++) {
		cin >> op;
		if (op == 1) {
			int x, y, c;
			cin >> y >> x >> c;
			int p = arr(x, y);
			update(p, -1);
			pos[P[p]].erase(ld[p]);
			P[p] = c;
			pos[P[p]].insert(ld[p]);
			update(p, 1);
		} else {
			int x, y, w;
			cin >> y >> x >> w;
			int p = arr(x, y);
			int now = jump(p, w);
			if (!now) {
				cnt++;
				ans[cnt] = 0;
			} else {
				eq[++num] = {2, rd[now], ld[now], ++cnt, 0};
			}
		}
	}
	cdq(1, num);
	for (int i = 1; i <= cnt; i++) cout << ans[i] << "\n";
	return 0;
}
/*
*/


```
