### 思路

靠敏锐的观察力，我们想到将每个人的礼物价值和期望价值视为一段区间 $[B_i,A_i]$。

先考虑若干个区间连在一起的情况。不难发现，如果这些区间之间存在相交关系，那我们就可以像田忌赛马一样，按照端点大小重新分配礼物：把第二大的 $A_i$ 分配给最大的 $B_i$，把第三大的 $A_i$ 分配给第二大的 $B_i$，以此类推，最后再把最大的 $A_i$ 分配给最小的 $B_i$。

这样一来，送礼物的关系就会首尾相接，形成一个环。每个人拿到的都不是自己的礼物，并且礼物价值也不会低于自己的期望价值。

如果区间的相交关系形成了多个连通块，那么每个连通块内部都可以分别这样构造。因此，真正会导致无解的情况，就是某个区间在当前询问中没有任何其他区间与它相交。此时对应的学生无法被放进任何一个交换环中，询问自然无解。

于是考虑对每个位置 $i$ 维护：

- $l_i$：编号小于 $i$ 的区间中，最靠右的一个与区间 $i$ 相交的位置；
- $r_i$：编号大于 $i$ 的区间中，最靠左的一个与区间 $i$ 相交的位置。

如果某一侧不存在这样的区间，就分别记到询问范围之外。

那么在一次询问 $[L,R]$ 中，区间 $i$ 没有任何其他区间与它相交，当且仅当：

$$
l_i<L\quad\text{且}\quad R<r_i
$$

因此，这次询问无解的判定就是：

$$
\exists i\in[L,R],\ l_i<L\land R<r_i
$$

也就是说，我们需要判断是否存在一个位置 $i$，使得询问的左端点落在 $l_i$ 与 $i$ 之间，同时右端点落在 $i$ 与 $r_i$ 之间。

把每个 $i$ 看成平面上的一个矩形：

$$[l_i,i]\times[i,r_i]$$

那么一次询问 $[L,R]$ 就可以看成平面上的点 $(L,R)$。只要这个点被某个矩形覆盖，就说明询问中存在一个孤立区间。当然，边界上严格来说对应的是 $l_i<L$ 和 $R<r_i$，实现时把矩形的整数范围相应缩一格即可。接下来用一个扫描线就能解决了。

至于怎么求 $l_i$ 和 $r_i$，分别从左往右和从右往左扫描。两个区间 $[B_i,A_i]$ 与 $[B_j,A_j]$ 相交，当且仅当：

$$
B_i\le A_j\quad\land \quad B_j\le A_i
$$

利用所有 $A_i,B_i$ 互不相同这一性质，可以将端点作为下标，用区修区查的线段树求出最近的相交区间，左右各扫描一次即可。

最后再用一次扫描线处理全部询问，总的时间复杂度为 $O((N+Q)\log N)$，空间复杂度为 $O(N+Q)$。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ll (k<<1)
#define rr (k<<1|1)
int T, n, m, a[600005], b[600005], ld[600005], rd[600005], ans[600005];
struct tree {
	int l, r, maxx, lazy;
} t[4000005];
inline void pushup(int k) {
	t[k].maxx = max(t[ll].maxx, t[rr].maxx);
	return ;
}
void build(int k, int l, int r) {
	t[k] = {l, r, 0, 0};
	if (l == r) return ;
	int mid = (l + r) >> 1;
	build(ll, l, mid);
	build(rr, mid + 1, r);
	pushup(k);
	return ;
}
inline void pushdown(int k) {
	if (t[k].lazy) {
		t[ll].maxx = max(t[ll].maxx, t[k].lazy);
		t[rr].maxx = max(t[rr].maxx, t[k].lazy);
		t[ll].lazy = max(t[ll].lazy, t[k].lazy);
		t[rr].lazy = max(t[rr].lazy, t[k].lazy);
		t[k].lazy = 0;
	}
	return ;
}
inline void pushdown2(int k) {
	if (t[k].lazy) {
		t[ll].maxx += t[k].lazy;
		t[rr].maxx += t[k].lazy;
		t[ll].lazy += t[k].lazy;
		t[rr].lazy += t[k].lazy;
		t[k].lazy = 0;
	}
}
void update(int k, int l, int r, int p) {
	if (t[k].l > r || t[k].r < l) return ;
	if (t[k].l >= l && t[k].r <= r) {
		t[k].maxx = t[k].lazy = p;
		return ;
	}
	pushdown(k);
	update(ll, l, r, p);
	update(rr, l, r, p);
	pushup(k);
	return ;
}
void append(int k, int l, int r, int p) {
	if (t[k].l > r || t[k].r < l) return ;
	if (t[k].l >= l && t[k].r <= r) {
		t[k].maxx += p, t[k].lazy += p;
		return ;
	}
	pushdown2(k);
	append(ll, l, r, p);
	append(rr, l, r, p);
	pushup(k);
	return ;
}
int query1(int k, int l, int r) {
	if (t[k].l > r || t[k].r < l) return 0;
	if (t[k].l >= l && t[k].r <= r) return t[k].maxx;
	pushdown(k);
	return max(query1(ll, l, r), query1(rr, l, r));
}
int query2(int k, int l, int r) {
	if (t[k].l > r || t[k].r < l) return 0;
	if (t[k].l >= l && t[k].r <= r) return t[k].maxx;
	pushdown2(k);
	return max(query2(ll, l, r), query2(rr, l, r));
}
struct node {
	int op, l, p;
};
vector<node> v[600005];
void solve() {
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n; i++) cin >> b[i];
	build(1, 1, 2 * n);
	for (int i = 1; i <= n; i++) {
		ld[i] = query1(1, b[i], a[i]);
		update(1, b[i], a[i], i);
	}
	build(1, 1, 2 * n);
	for (int i = n; i >= 1; i--) {
		rd[i] = n - query1(1, b[i], a[i]) + 1;
		update(1, b[i], a[i], n - i + 1);
	}
	for (int i = 1; i <= n; i++) {
		v[ld[i] + 1].emplace_back(1, i, rd[i] - 1);
		v[i + 1].emplace_back(-1, i, rd[i] - 1);
	}
	build(1, 1, n);
	cin >> m;
	for (int i = 1, x, y; i <= m; i++) {
		cin >> x >> y;
		v[x].emplace_back(0, y, i);
	}
	for (int i = 1; i <= n; i++) {
		for (auto [op, l, p] : v[i]) {
			if (op == 0) {
				ans[p] = query2(1, l, l);
			} else {
				append(1, l, p, op);
			}
		}
	}
	for (int i = 1; i <= m; i++) cout << (ans[i] ? "No\n" : "Yes\n");
	return ;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	T = 1;
	while (T--) solve();
	return 0;
}
/*
*/
```
