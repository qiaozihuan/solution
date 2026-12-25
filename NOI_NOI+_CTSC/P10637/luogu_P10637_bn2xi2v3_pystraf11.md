# Description
设 $n=10^5$，给定 **随机** 数列 $a=(a_1,a_2,\cdots,a_n)$。

设 $f(l,r)=(\max\limits_{i=l}^r a_i)-(\min\limits_{i=l}^r a_i)$，$q$ 次查询 $(l,r,L,R)$，你要求出 $\sum\limits_{l\le i\le r}\sum\limits_{L\le j\le R} f(i,j)$。

# Limitations
$1\le q\le 4\times 10^4$

$1\le l\le r\le n$

$1\le L\le R\le n$

$1\text{s},512\text{MB}$

# Solution
显然 $\max$ 和 $\min$ 可以拆开。

在 $l,r$ 这维做扫描线，在过程中维护 $f_i=\max\limits_{j=i}^r a_j$ （或 $\min$），其中 $r$ 是当前扫到的端点。

那么每次移动端点就是 $f$ 上区间 $\text{chmax}$ 或 $\text{chmin}$，查询就是在扫到 $r$ 时求 $f_L\sim f_R$ 的 **历史和**（所以要将询问的 $l,r$ 维拆成前缀），用 `segbeats` 即可，或用单调栈转为区间加，就只需要普通线段树了，会好写一些。

时间复杂度 $O(n\log n)$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

namespace seg_tree {
	struct Node {
		int l, r, len;
		i64 sum, hissum, tag, histag, upd;
	};
	inline int ls(int u) { return 2 * u + 1; }
	inline int rs(int u) { return 2 * u + 2; }
	
	struct SegTree {
		vector<Node> tr;
		inline SegTree() {}
		inline SegTree(int n) : tr(n << 1) { build(0, 0, n - 1); }
		
		inline void pushup(int u, int mid) {
			tr[u].sum = tr[ls(mid)].sum + tr[rs(mid)].sum;
			tr[u].hissum = tr[ls(mid)].hissum + tr[rs(mid)].hissum;
		}
		
		inline void apply(int u, i64 tag, i64 histag, i64 upd) {
			tr[u].hissum += tr[u].sum * upd + histag * tr[u].len;
		    tr[u].sum += tag * tr[u].len;
		    tr[u].histag += tr[u].tag * upd + histag;
		    tr[u].tag += tag;
		    tr[u].upd += upd;
		}
		
		inline void pushdown(int u, int mid) {
			apply(ls(mid), tr[u].tag, tr[u].histag, tr[u].upd);
			apply(rs(mid), tr[u].tag, tr[u].histag, tr[u].upd);
			tr[u].tag = tr[u].histag = tr[u].upd = 0;
		}
		
		inline void build(int u, int l, int r) {
			tr[u].l = l, tr[u].r = r, tr[u].len = r - l + 1;
			if (l == r) return ;
			const int mid = (l + r) >> 1;
			build(ls(mid), l, mid);
			build(rs(mid), mid + 1, r);
			pushup(u, mid);
		}
		
		inline void add(int u, int l, int r, i64 k) {
			if (l <= tr[u].l && tr[u].r <= r) return apply(u, k, 0, 0);
			const int mid = (tr[u].l + tr[u].r) >> 1;
			pushdown(u, mid);
			if (l <= mid) add(ls(mid), l, r, k);
			if (r > mid) add(rs(mid), l, r, k);
			pushup(u, mid);
		}
		
		inline i64 query(int u, int l, int r) {
			if (l <= tr[u].l && tr[u].r <= r) return tr[u].hissum;
			const int mid = (tr[u].l + tr[u].r) >> 1;
			i64 res = 0;
			pushdown(u, mid);
			if (l <= mid) res += query(ls(mid), l, r);
			if (r > mid) res += query(rs(mid), l, r);
			return res;
		}
		
		inline void range_add(int l, int r, i64 k) { add(0, l, r, k); }
		inline i64 range_hsum(int l, int r) { return query(0, l, r); }
	};
}
using seg_tree::SegTree;
constexpr int mod = 1e9;

struct Query {
	int l, r, t, id;
	inline Query() {}
	inline Query(int _l, int _r, int _t, int _id) : l(_l), r(_r), t(_t), id(_id) {}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	constexpr int n = 1e5;
	vector<i64> a(n);
	i64 fst = 1023, sec = 1025;
	for (int i = 0; i < n; i++) {
		a[i] = fst ^ sec;
		fst = fst * 1023 % mod;
		sec = sec * 1025 % mod;
	}
	
	int q; scanf("%d", &q);
	vector<vector<Query>> qry(n);
	for (int i = 0, l, r, L, R; i < q; i++) {
		scanf("%d %d %d %d", &l, &r, &L, &R);
		l--, r--, L--, R--;
		qry[R].emplace_back(l, r, 1, i);
		if (L > 0) qry[L - 1].emplace_back(l, r, -1, i);
	}
	
	vector<i64> ans(q);
	auto scan = [&](auto cmp, int sgn) {
		stack<int> stk;
		SegTree sgt(n);
		
		for (int i = 0; i < n; i++) {
			while (!stk.empty() && cmp(a[i], a[stk.top()])) {
				const int j = stk.top(); stk.pop();
				if (stk.empty()) sgt.range_add(0, j, a[i] - a[j]);
				else sgt.range_add(stk.top() + 1, j, a[i] - a[j]);
			}
			stk.push(i);
			sgt.apply(0, 0, 0, 1);
			for (auto [l, r, t, id] : qry[i]) {
				ans[id] += sgn * t * sgt.range_hsum(l, r);
			}
		}
	};
	
	scan(greater<i64>(), 1);
	scan(less<i64>(), -1);
	for (int i = 0; i < q; i++) printf("%lld\n", ans[i]);
	
	return 0;
}
```
::::
