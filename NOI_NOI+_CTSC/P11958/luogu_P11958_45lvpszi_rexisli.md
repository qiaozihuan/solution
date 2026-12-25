### 题意简述

将序列分段，维护每段最大最小值之积，求全局之和最小值。

### 做法

考虑动态规划，设 $dp_i$ 表示前 $i$ 个数划分后的最小答案，最终结果为 $dp_n$。

注意到子任务给得很慷慨，所以从子任务入手：

- 子任务 $1、2$：显然是 $\mathcal{O}(n^2)$ 做法。从当前点 $i$ 向前枚举截断位置，双栈维护区间最大最小值即可。
- 子任务 $3$：很有启发性。当正负性相同时，区间贡献始终为正，与我们的目的相反，想要尽可能减少贡献，此时整个序列不分段最优。
- 子任务 $4$：这个子任务可以看出 $0$ 不会产生贡献，单独分段；而负数必须与正数处于一段才能产生有效贡献，这部分的分乱搞就可以拿到。
- 子任务 $7$：在这个子任务，可以很显然地想到一个经典 Trick：将连续的正整数合并成一个块，$0$ 单独分块。此时维护一个块内的最大值、最大值个数、左右次大值，然后考虑分配。如果最大值个数大于等于 $2$，那么左右两个负数区间均可取到；否则判断最大值给哪边最优，另一侧给次大值。

做完以上内容，可以拿到 $45pts$。

接下来考虑正解。经过手推数据可以发现，我们可以将最大最小值所在点作为区间的两个端点，于是状态转移应写成：

$$
dp_i=\min\left(dp_{i-1},\ \min_{1\le j<i}\left(dp_{j-1}+a_j\cdot a_i\right)\right)
$$

其中 $dp_{i-1}$ 这一项表示当前元素并入已有段、不作为新的极值端点；后面的项表示以 $a_j$ 和 $a_i$ 作为最后一段的一对极值端点。

把后面的转移整理成：

$$
dp_{j-1}+a_j\cdot x
$$

当查询 $x=a_i$ 时，它就是一条形如 $y=kx+b$ 的直线，其中 $k=a_j,\ b=dp_{j-1}$。因此可以用李超线段树维护这些直线，查询 $x=a_i$ 处的最小值即可。

另外，若整个序列的最大值不大于 $0$，或最小值不小于 $0$，即所有数同号（或含 $0$），由子任务 $3$ 的结论，最优方案就是整个序列不分段，答案为全段最小值乘全段最大值。

至此，本题就是一道李超线段树优化 DP 的板子题。  

时间复杂度为 $\mathcal{O}(n\log V)$，其中 $V$ 为李超线段树值域大小；空间复杂度为 $\mathcal{O}(n\log V)$。  
::::info[Code]
```cpp
#include <bits/stdc++.h>
#define ONLINE(x) freopen(#x".in", "r", stdin), freopen(#x".out", "w", stdout)
using namespace std;

using ll = long long;

class LCST {
	using ll = long long;
	using ld = long double;
	
	const ld dir = +1;
	
public:
	struct Line {
		int A = 0, B = 1;
		ll C = 0;
		int idx = -1;
		
		Line() = default;
		Line(ll a, ll b, ll c, int idx = -1) : A(a), B(b), C(c), idx(idx) {}
		
		Line from_points(ld x, ld y, ld xx, ld yy, int idx = -1) {
			ll A = y - yy, B = xx - x;
			if (B == 0) return Line(0, 1, -max(y, yy), idx);
			if (B < 0) A = -A, B = -B;
			ll C = -(A * x + B * y);
			return Line(A, B, C, idx);
		}
		Line from_slope(ld k, ld b, int idx = -1) { return Line(-k, 1, -b, idx); }
		
		bool is_vertical() const { return B == 0; }
		
		ld eval(ld x) const { return -(A * x + C) / B; }
		ld get_k() const { return -(ld)A / B; }
		ld get_b() const { return -(ld)C / B; }
	};
	
private:
	struct Node {
		int lc = -1, rc = -1;
		int idx = -1;
	};
	
	vector<Node> tr;
	vector<Line> line;
	int root = 0, rangeL, rangeR;
	
	int create_node() {
		tr.emplace_back();
		return tr.size() - 1;
	}
	
	bool better(int i1, int i2, ld x) const {
		if (i2 == -1) return i1 != -1;
		if (i1 == -1) return false;
		const Line &l1 = line[i1], &l2 = line[i2];
		ld v1 = (l1.A * x + l1.C) * l2.B;
		ld v2 = (l2.A * x + l2.C) * l1.B;
		if (v1 != v2) return dir == 1 ? (v1 > v2) : (v1 < v2);
		return i1 < i2;
	}
	
	int insert(int rt, int l, int r, int lb, int ub, int idx) {
		if (r < lb || ub < l) return rt;
		if (rt == -1) rt = create_node();
		if (lb <= l && r <= ub) {
			if (l == r) {
				if (better(idx, tr[rt].idx, l)) swap(idx, tr[rt].idx);
				return rt;
			}
			int mid = l + (r - l) / 2, lc = tr[rt].lc, rc = tr[rt].rc;
			if (better(idx, tr[rt].idx, mid)) swap(idx, tr[rt].idx);
			if (idx == -1) return rt;
			if (better(idx, tr[rt].idx, l)) lc = insert(lc, l, mid, l, mid, idx);
			else if (better(idx, tr[rt].idx, r)) rc = insert(rc, mid + 1, r, mid + 1, r, idx);
			tr[rt].lc = lc, tr[rt].rc = rc;
			return rt;
		}
		int mid = l + (r - l) / 2, lc = tr[rt].lc, rc = tr[rt].rc;
		lc = insert(lc, l, mid, lb, ub, idx);
		rc = insert(rc, mid + 1, r, lb, ub, idx);
		tr[rt].lc = lc, tr[rt].rc = rc;
		return rt;
	}
	
	int query(int rt, int l, int r, ld x) const {
		int best = -1;
		while (rt != -1) {
			if (tr[rt].idx != -1 && (best == -1 || better(tr[rt].idx, best, x))) best = tr[rt].idx;
			if (l == r) break;
			int mid = l + (r - l) / 2;
			if (x <= mid) rt = tr[rt].lc, r = mid;
			else rt = tr[rt].rc, l = mid + 1;
		}
		return best;
	}
	
public:
	LCST(ld l, ld r) : rangeL(l), rangeR(r) { tr.emplace_back(); line.emplace_back(); }
	
	void insert(Line ln, int l, int r) {
		if (ln.idx == -1 || ln.is_vertical()) return;
		line.push_back(Line(ln.A, ln.B, ln.C));
		insert(root, rangeL, rangeR, l, r, line.size() - 1);
	}
	void insert(Line ln) { insert(ln, rangeL, rangeR); }
	
	int query_idx(ld x, int l, int r) { return query(root, l, r, x); }
	int query_idx(ld x) { return query_idx(x, rangeL, rangeR); }
	
	Line query_line(ld x, int l, int r) {
		int p = query(root, l, r, x);
		if (p == -1) return Line();
		return Line(line[p].A, line[p].B, line[p].C, p);
	}
	Line query_line(ld x) { return query_line(x, rangeL, rangeR); }
	
	ld query_value(ld x, int l, int r) {
		int p = query(root, l, r, x);
		if (p == -1) return dir * INFINITY;
		return -((ld)line[p].A * x + line[p].C) / line[p].B;
	}
	ld query_value(ld x) { return query_value(x, rangeL, rangeR); }
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int n;
	cin >> n;
	vector<ll> a(n + 1);
	for (int i = 1; i <= n; i++) cin >> a[i];
	ll mx = -1e18, mn = 1e18;
	for (int i = 1; i <= n; i++) mx = max(mx, a[i]), mn = min(mn, a[i]);
	if (mx <= 0 || mn >= 0) cout << mx * mn << "\n";
	else {
		LCST lcst(-1000005, 1000005);
		vector<long double> dp(n + 1, 1e18);
		dp[0] = 0;
		for (int i = 1; i <= n; i++) {
			dp[i] = min(dp[i - 1], lcst.query_value(a[i]));
			lcst.insert(LCST::Line().from_slope(a[i], dp[i - 1], i));
		}
		cout << (ll) dp[n] << "\n";
	}
	return 0;
}
```
::::
