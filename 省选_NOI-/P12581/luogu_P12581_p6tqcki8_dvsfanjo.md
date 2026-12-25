## solution

将敌人 $(a_i,b_i)$ 和军刀 $(c_i,d_i)$ 映射为二维平面上的点，每一个军刀可以得到所有在其左下角的敌人的贡献。容易观察到，选择的军刀呈单调下降的趋势，因为假设选择的军刀不单调下降，而在中间有一个凸起，此时保留这个凸起，然后把其包含的军刀删去，可以杀死的敌人不会减少。

如何维护一个单调下降的军刀序列，先按照军刀的纵坐标排序，从上向下做动态规划，设 $f_{i,j}$ 表示第 $j$ 行第 $i$ 列有一个军刀，选择它，得到的最大分数，转移显然可以钦定一个列数更小、行数更大的军刀作为前驱，然后加上前驱无法杀死、但是当前军刀可杀死的敌人的贡献，具体有转移式：

$$
f_{i,j}=\max(0,f_{k,w}+sum(k+1,i))-cost
$$

其中 $k<i$ 且 $w>j$ ，而 $sum(l,r)$ 表示行数不超过 $j$ 且列数在 $[l,r]$ 之间的敌人的总贡献，而 $cost$ 则是当前军刀的花费。

考虑优化转移，首先第二维可以删掉，转移式变为：

$$
f_i=\max(f_k-sum(1,k))+sum(1,i)-cost
$$

只需要在行数减少时动态维护前缀和以及 $f_k-sum_k$ 即可，维护前缀和用树状数组随便搞搞就可以，维护 $f_k-sum_k$ 要同时单点取最大、区间加减、区间求最大，用线段树维护即可。

## code

```cpp
#include <bits/stdc++.h>
#define int long long
#define fi first
#define se second
using namespace std;
const int maxn = 1e6 + 5, inf = 1e18;
int n, m, lsh[maxn << 1], tot[2], f[maxn], ans;
struct node { signed x, y, w; } a[maxn], b[maxn]; 
struct Vector {
	signed idx, data[maxn << 1], head[maxn << 1], nxt[maxn << 1];
	inline void Push_back(int row, int val) {
		data[++idx] = val, nxt[idx] = head[row], head[row] = idx;
	}
} upd, qry;
#define ls (i << 1)
#define rs (ls | 1)
#define mid (l + r >> 1)
namespace seg1 {
	int t[maxn << 1];
	inline void update(int x, int y) { for (; x <= tot[0]; x += x & -x) t[x] += y; }
	inline void sum_update(int l, int r, int x) { update(l, x), update(r + 1, -x); }
	inline int sum_query(int x, int y = 0) { for (; x; x -= x & -x) y += t[x]; return y; }
};
namespace seg2 {
	int t[maxn << 3], tag[maxn << 3];
	inline void apply(int i, int x) { tag[i] += x, t[i] += x; }
	inline void pushdown(int i) { apply(ls, tag[i]), apply(rs, tag[i]), tag[i] = 0; }
	void build(int l, int r, int i) {
		t[i] = -inf; if (l == r) return;
		build(l, mid, ls), build(mid + 1, r, rs);
	} 
	void max_update(int a, int b, int x, int l = 1, int r = tot[0], int i = 1) {
		if (a <= l && r <= b) return apply(i, x); pushdown(i);
		if (a <= mid) max_update(a, b, x, l, mid, ls);
		if (mid < b) max_update(a, b, x, mid + 1, r, rs);
		return t[i] = max(t[ls], t[rs]), void();
	}
	void pos_update(int pos, int x, int l = 1, int r = tot[0], int i = 1) {
		if (l == r) return t[i] = max(t[i], x), void();
		pushdown(i), pos <= mid ? pos_update(pos, x, l, mid, ls) : pos_update(pos, x, mid + 1, r, rs);
		return t[i] = max(t[ls], t[rs]), void();
	}
	int max_query(int a, int b, int l = 1, int r = tot[0], int i = 1) {
		if (a > b) return 0; 
		if (a <= l && r <= b) return t[i]; pushdown(i);
		if (b <= mid) return max_query(a, b, l, mid, ls);
		if (mid < a) return max_query(a, b, mid + 1, r, rs);
		return max(max_query(a, b, l, mid, ls), max_query(a, b, mid + 1, r, rs)); 
	}
};
void solve(bool op) {
	#define A (op ? a[i].y : a[i].x)
	#define B (op ? b[i].y : b[i].x)
	for (int i = 1; i <= n; i++) lsh[++tot[op]] = A;
	for (int i = 1; i <= m; i++) lsh[++tot[op]] = B;
	sort(lsh + 1, lsh + tot[op] + 1), 
	tot[op] = unique(lsh + 1, lsh + tot[op] + 1) - lsh - 1;
	for (int i = 1; i <= n; i++) A = lower_bound(lsh + 1, lsh + tot[op] + 1, A) - lsh;
	for (int i = 1; i <= m; i++) B = lower_bound(lsh + 1, lsh + tot[op] + 1, B) - lsh;
	#undef A
	#undef B
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i].x >> a[i].y >> a[i].w;
	for (int i = 1; i <= m; i++) cin >> b[i].x >> b[i].y >> b[i].w;
	solve(0), solve(1);
	for (int i = 1; i <= n; i++) qry.Push_back(a[i].y, i);
	for (int i = 1; i <= m; i++) upd.Push_back(b[i].y, i);
	for (int i = 1; i <= m; i++) seg1::sum_update(b[i].x, tot[0], b[i].w);
	/*
	seg1 (sum_update 区间加 sum_query 单点查) 维护前缀和数组 
	seg2 (max_update 区间加  pos_update 单点取最大  max_query 区间最大) 维护 f[i] - sum[i] 
	*/
	seg2::build(1, tot[0], 1);
	for (int i = tot[1]; i >= 1; i--) {
		for (int now = qry.head[i], id = qry.data[now]; now; now = qry.nxt[now], id = qry.data[now]) 
			ans = max(ans, f[id] = max(0ll, max(0ll, seg2::max_query(1, a[id].x - 1)) + seg1::sum_query(a[id].x) - a[id].w));
		for (int now = qry.head[i], id = qry.data[now]; now; now = qry.nxt[now], id = qry.data[now]) 
			seg2::pos_update(a[id].x, f[id] - seg1::sum_query(a[id].x));
		for (int now = upd.head[i], id = upd.data[now]; now; now = upd.nxt[now], id = upd.data[now]) 
			seg1::sum_update(b[id].x, tot[0], -b[id].w), seg2::max_update(b[id].x, tot[0], b[id].w);
	}
	cout << ans << '\n';
	return 0;
}
```
