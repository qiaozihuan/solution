## 题解

给定数轴上的 $n$ 条线段 $[l_i,r_i]$，第 $i$ 条线段的颜色为 $c_i(c_i\in\{0,1\})$。求选择线段的方案数，使得异色线段两两不相交（端点重合也算相交），可以不选。答案对 $998244353$ 取模。多测，$1\leq n\leq 10^5$，$1\leq\sum{n}\leq 5\times 10^5$，$1\leq l_i\leq r_i\leq 10^9$。

## 题解

挺简单的题，但代码写起来烦了点。

把所有线段按右端点排序，然后考虑 DP。令 $f_i$ 表示考虑前 $i$ 条线段，且钦定选择第 $i$ 条线段的方案数。思考一下就会发现，合法的选择方案必然是由若干聚集在一起的同色块组成的。于是从同色块的划分点入手去转移，考虑枚举第 $i$ 条线段前面第一个异色线段 $j$，那么 $\leq r_j$ 的部分方案数为 $f_j$，$>r_j$ 的部分必然都是与线段 $i$ 同色的线段，没有不交的限制，于是设

$$
cnt(i,L)=\sum_{j=1}^{i-1}[c_j=c_i\land l_j>L]
$$

那么 $>r_j$ 的部分方案数就是 $2^{cnt(i,r_j)}$。因此我们得到了转移方程：

$$
f_i=\sum_{j=1}^{i-1}[c_j\neq c_i]f_j2^{cnt(i,r_j)}
$$

考虑优化。我们先把 $cnt$ 改写成跟 $j$ 相关的形式：

$$
cnt(j,i)=\sum_{k=1}^{i-1}[c_k\neq c_j\land l_k>r_j]\\
f_i=\sum_{j=1}^{i-1}[c_j\neq c_i]f_j2^{cnt(j,i)}
$$

不难想到用数据结构优化。对于每种颜色 $c$，我们维护 $f_j2^{cnt(j,i)}(c_j=c)$。考虑 $i\leftarrow i'$ 带来的影响，相当于插入一个新线段 $[l_{i'},r_{i'}]$，发现此时所有 $c_j\neq c_{i'}$ 且 $r_j<l_{i'}$ 的 $j$ 对应的 $cnt(j,i)$ 会加 $1$。

需要支持区间乘、查询区间和，开两颗线段树维护即可。时间复杂度 $\mathcal{O}(n\log{n})$。

## 代码
```cpp
#include <iostream>
#include <algorithm>

using namespace std;

#define lowbit(x) ((x) & -(x))
#define chk_min(x, v) (x) = min((x), (v))
#define chk_max(x, v) (x) = max((x), (v))
typedef long long ll;
typedef pair<int, int> pii;
const int N = 1e5 + 5, MOD = 998244353;

inline int add(int x, int y) { return x += y, x >= MOD ? x - MOD : x; }
inline int sub(int x, int y) { return x -= y, x < 0 ? x + MOD : x; }
inline void cadd(int &x, int y) { x += y, x < MOD || (x -= MOD); }
inline void csub(int &x, int y) { x -= y, x < 0 && (x += MOD); }

int t, n, sz0, sz1, ans, f[N];
struct Seg {
	int id, l, r, c;
	bool operator<(const Seg &x) const { return r < x.r; }
} seg[N], seg0[N], seg1[N];

struct SegTree {
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
	int sum[N << 2], tg[N << 2];
	inline void push_up(int p) { sum[p] = add(sum[ls(p)], sum[rs(p)]); }
	inline void make_mul(int p, int v) {
		tg[p] = (ll)tg[p] * v % MOD;
		sum[p] = (ll)sum[p] * v % MOD;
	}
	inline void push_down(int p) {
		if (tg[p] == 1) return;
		make_mul(ls(p), tg[p]), make_mul(rs(p), tg[p]);
		tg[p] = 1;
	}
	inline void build(int p, int l, int r) {
		tg[p] = 1;
		if (l == r) { sum[p] = 1; return; }
		int mid = (l + r) >> 1;
		build(ls(p), l, mid), build(rs(p), mid + 1, r);
		push_up(p);
	}
	inline int query(int p, int l, int r, int x, int y) {
		if (x <= l && y >= r) return sum[p];
		push_down(p);
		int mid = (l + r) >> 1, res = 0;
		if (x <= mid) res = query(ls(p), l, mid, x, y);
		if (y > mid) cadd(res, query(rs(p), mid + 1, r, x, y));
		return res;
	}
	inline void mul(int p, int l, int r, int x, int y, int v) {
		if (x > y) return;
		if (x <= l && y >= r) { make_mul(p, v); return; }
		push_down(p);
		int mid = (l + r) >> 1;
		if (x <= mid) mul(ls(p), l, mid, x, y, v);
		if (y > mid) mul(rs(p), mid + 1, r, x, y, v);
		push_up(p);
	}
#undef ls
#undef rs
} sgt0, sgt1;

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> t;
    while (t--) {
    	cin >> n; sz0 = sz1 = 0, ans = 1;
    	for (int i = 1, l, r, c; i <= n; ++i) {
    		cin >> l >> r >> c, seg[i] = {i, l, r, c};
    		if (!c) seg0[++sz0] = seg[i];
    		else seg1[++sz1] = seg[i];
    	}
    	sgt0.build(1, 0, sz0), sgt1.build(1, 0, sz1);
    	sort(seg0 + 1, seg0 + sz0 + 1), sort(seg1 + 1, seg1 + sz1 + 1);
    	for (int i = 1; i <= sz0; ++i) seg[seg0[i].id].id = i;
    	for (int i = 1; i <= sz1; ++i) seg[seg1[i].id].id = i;
    	sort(seg + 1, seg + n + 1);
    	for (int i = 1; i <= n; ++i) {
    		Seg s = {0, 0, seg[i].l, 0};
    		if (!seg[i].c) {
    			int p = lower_bound(seg1 + 1, seg1 + sz1 + 1, s) - seg1 - 1;
    			f[i] = sgt1.query(1, 0, sz1, 0, p);
    			sgt1.mul(1, 0, sz1, 0, p, 2);
    			sgt0.mul(1, 0, sz0, seg[i].id, seg[i].id, f[i]);
    		} else {
    			int p = lower_bound(seg0 + 1, seg0 + sz0 + 1, s) - seg0 - 1;
    			f[i] = sgt0.query(1, 0, sz0, 0, p);
    			sgt0.mul(1, 0, sz0, 0, p, 2);
    			sgt1.mul(1, 0, sz1, seg[i].id, seg[i].id, f[i]);
    		}
    		cadd(ans, f[i]);
    	}
    	cout << ans << '\n';
    }
    return 0;
}
```
