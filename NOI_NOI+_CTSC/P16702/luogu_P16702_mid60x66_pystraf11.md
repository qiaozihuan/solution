# Description
给定序列 $h_0\sim h_{n-1}$ 表示一列柱子的高度，$q$ 次操作分两种：

- $0\;l\;r\;x$：将柱子 $[l,r]$ 的高度都加上 $x$。
- $1\;l\;r$：问柱子 $[l,r]$ 上方最大的积水面积，**不能溢出** $[l,r]$。

# Limitations
$1\le n\le 5\times 10^6,1\le q\le 5\times 10^4$

$0\le l\le r\le n-1,|h_i|,|x|\le 10^7$

$5\text{s},1024\text{MB}$

# Solution
对于查询，设 $p_i=\max a[l,i],s_i=\max a[i,r]$，则答案为 $\sum_{i\in [l,r]}\min(p_i,s_i)-a_i$

显然 $\min(p_i,s_i)=p_i+s_i-\max a[l,r]$，于是需要查询 $[l,r]$ 的 $\sum p_i,\sum s_i$。

建线段树维护 $\sum p_i,\sum s_i,\max a_i$，但 `pushup` 时右边的 $p_i$ 会受左边 $\max$ 的影响。

考虑单侧递归，那么要求子树内 $\sum max(x,p_i)$：

- 如果左边的 $\max \le x$，会直接被覆盖，递归右子树。
- 否则右边不受 $x$ 影响，只用递归左子树。

对于 $\sum s_i$ 类似，复杂度 $O(n\log n+q\log^2 n)$。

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

constexpr i64 inf = 1e18;
using pll = pair<i64, i64>;
#define ls (u << 1)
#define rs (u << 1 | 1)

struct Rabbit {
	struct node { i64 mx, sum, pre, suf, tag; };
	int n; vector<node> tr;
	void apply(int u, i64 x, int len) {
		tr[u].tag += x, tr[u].mx += x;
		tr[u].sum += x * len;
		tr[u].pre += x * len;
		tr[u].suf += x * len;
	}
	
	void pushdown(int u, int l, int r) {
		const int mid = (l + r) >> 1;
		apply(ls, tr[u].tag, mid - l + 1);
		apply(rs, tr[u].tag, r - mid);
		tr[u].tag = 0;
	}
	
	i64 presum(int u, int l, int r, i64 x) {
		if (x >= tr[u].mx) return x * (r - l + 1);
		if (l == r) return tr[u].mx;
		const int mid = (l + r) >> 1;
		pushdown(u, l, r);
		if (x <= tr[ls].mx)
			return presum(ls, l, mid, x) + tr[u].pre - tr[ls].pre;
		else
			return presum(rs, mid + 1, r, x) + x * (mid - l + 1);
	}
	
	i64 sufsum(int u, int l, int r, i64 x) {
		if (x >= tr[u].mx) return x * (r - l + 1);
		if (l == r) return tr[u].mx;
		const int mid = (l + r) >> 1;
		pushdown(u, l, r);
		if (x <= tr[rs].mx)
			return sufsum(rs, mid + 1, r, x) + tr[u].suf - tr[rs].suf;
		else
			return sufsum(ls, l, mid, x) + x * (r - mid);
	}
	
	void pushup(int u, int l, int r) {
		const int mid = (l + r) >> 1;
		tr[u].sum = tr[ls].sum + tr[rs].sum;
		tr[u].mx = max(tr[ls].mx, tr[rs].mx);
		tr[u].pre = presum(rs, mid + 1, r, tr[ls].mx) + tr[ls].pre;
		tr[u].suf = sufsum(ls, l, mid, tr[rs].mx) + tr[rs].suf;
	}
	
	void build(int u, int l, int r, const vector<int>& a) {
		if (l == r) {
			tr[u].mx = tr[u].sum = tr[u].pre = tr[u].suf = a[l];
			return;
		}
		const int mid = (l + r) >> 1;
		build(ls, l, mid, a);
		build(rs, mid + 1, r, a);
		pushup(u, l, r);
	}
	
	void update(int u, int l, int r, int L, int R, i64 x) {
		if (L <= l && r <= R) return apply(u, x, r - l + 1);
		const int mid = (l + r) >> 1;
		pushdown(u, l, r);
		if (L <= mid) update(ls, l, mid, L, R, x);
		if (R > mid) update(rs, mid + 1, r, L, R, x);
		pushup(u, l, r);
	}
	
	pll query(int u, int l, int r, int L, int R) {
		if (L <= l && r <= R) return {tr[u].mx, tr[u].sum};
		const int mid = (l + r) >> 1;
		pushdown(u, l, r); pll res{-inf, 0};
		if (L <= mid) {
			auto tmp = query(ls, l, mid, L, R);
			chmax(res.first, tmp.first);
			res.second += tmp.second;
		}
		if (R > mid) {
			auto tmp = query(rs, mid + 1, r, L, R);
			chmax(res.first, tmp.first);
			res.second += tmp.second;
		}
		return res;
	}
	
	i64 presum(int u, int l, int r, int L, int R, i64 &now) {
		if (L <= l && r <= R) {
			i64 res = presum(u, l, r, now);
			chmax(now, tr[u].mx); return res;
		}
		const int mid = (l + r) >> 1;
		pushdown(u, l, r); i64 res = 0;
		if (L <= mid) res += presum(ls, l, mid, L, R, now);
		if (R > mid) res += presum(rs, mid + 1, r, L, R, now);
		return res;
	}
	
	i64 sufsum(int u, int l, int r, int L, int R, i64 &now) {
		if (L <= l && r <= R) {
			i64 res = sufsum(u, l, r, now);
			chmax(now, tr[u].mx); return res;
		}
		const int mid = (l + r) >> 1;
		pushdown(u, l, r); i64 res = 0;
		if (R > mid) res += sufsum(rs, mid + 1, r, L, R, now);
		if (L <= mid) res += sufsum(ls, l, mid, L, R, now);
		return res;
	}
	
	Rabbit(const vector<int>& a) {
		n = a.size(), tr.resize(n << 2);
		build(1, 0, n - 1, a);
	}
	
	void update(int l, int r, int x) { update(1, 0, n - 1, l, r, x); }
	pll query(int l, int r) { return query(1, 0, n - 1, l, r); }
	i64 presum(int l, int r) { i64 now = -inf; return presum(1, 0, n - 1, l, r, now); }
	i64 sufsum(int l, int r) { i64 now = -inf; return sufsum(1, 0, n - 1, l, r, now); }
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q; cin >> n >> q; vector<int> h(n);
	for (int i = 0; i < n; i++) cin >> h[i];
	
	Rabbit rb(h);
	for (int i = 0, op, l, r, x; i < q; i++) {
		cin >> op >> l >> r;
		if (op == 0) {
			cin >> x, rb.update(l, r, x);
		}
		else {
			auto [mx, sum] = rb.query(l, r);
			i64 pre = rb.presum(l, r);
			i64 suf = rb.sufsum(l, r);
			cout << pre + suf - (r - l + 1) * mx - sum << '\n';
		}
	}
	return 0;
}
```
::::
