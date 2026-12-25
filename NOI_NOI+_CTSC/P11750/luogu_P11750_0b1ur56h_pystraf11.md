# Description
给定序列 $a_1\sim a_n$ 和 $m$ 个区间 $[s_1,e_1],\cdots,[s_m,e_m]$，设 $\text{occ}(l,r,x)$ 为 $x$ 在 $a[l,r]$ 的出现次数，回答 $q$ 次查询 $(l_j,r_j,x_j)$，求：

$$\max_{i\in [l_j,r_j]} \text{occ}(s_i,e_i,x_j)$$

# Limitations
$1\le n,m,q\le 2\times 10^5$

$1\le a_i,x_j\le n$

$1\le s_i\le e_i\le n$

$1\le l_j\le r_j\le m$

$1\text{s},64\text{MB}$

# Solution
视 $n,m,q$ 同阶，设 $p_x$ 表示 $x$ 出现位置的集合，设阈值为 $B$。

根号分治，对于 $|p_x|>B$ 的 $x$，这样的 $x$ 只有 $O(\frac{n}{B})$ 个。对每个 $x$，前缀和求出每个 $[s_i,e_i]$ 的答案，建线段树做 RMQ 回答询问即可，这部分 $O(n\log n+\frac{n^2}{B})$。

然后是 $|p_x|\le B$ 的 $x$，考虑所有 $L\in p_x$，设 $R=\max\limits_{i\in [l_j,r_j]} [s_i\le L]e_i$，那么询问可以对应到 $O(B)$ 个 $\text{occ}(L,R,x)$ 上。

现在求出这些 $[L,R]$，对 $a_i$ 扫描线，维护 $h_k=[s_k\le i]e_k$。每次移动时，枚举所有 $s_k=i$ 的 $k$ 并令 $h_k\gets e_k$。然后对 $x_j=a_i$ 的询问，其对应到的一个 $[L,R]$ 就是 $[i,\max h[l_j,r_j]]$。

对于 $h_k$，有 $O(n)$ 次修改，$O(nB)$ 次询问。类似 P7811，分块套 `ST` 表维护 $h_j$，做到 $O(\sqrt n)-O(1)$ 来平衡，复杂度是 $O(n\sqrt n+nB)$ 的。

最后要求答案，注意到对于一个询问，其对应到的 $L,R$ 分别递增，可以在 $p_x$ 上移动指针求答案，这部分也是 $O(nB)$ 的。

空间是 $O(nB)$ 的。我们不存储 $[L,R]$，而是存储询问的指针 $\text{pt}_j$，每求出一个区间就移动指针，这样空间是 $O(n)$ 的。

然而维护 $h_k$ 时对每块单独开 ST 表会增大常数。于是对每个小 $x$ 维护 $c_k=[a_k=x]$。对于 $[l_j,r_j]$ 同块的询问，暴力枚举每个 $[s_i,e_i]$ 求答案，这样维护 $h$ 的分块就只用开整块间的 ST 了。同样用 $O(\sqrt n)-O(1)$ 分块维护 $c_k$。

复杂度 $O(n\sqrt n+n\log n+nB+\frac{n^2}{B})$，取 $B=O(\sqrt n)$ 得最优复杂度 $O(n\sqrt n)$，注意常数。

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

namespace Fastio {}
using Fastio::qin;
using Fastio::qout;

struct RMQ {
	int n, B, blocks;
	vector<int> pre, suf;
	vector<vector<int>> st;
	
	inline RMQ() {}
	inline RMQ(int n) : n(n), B(sqrt(n)) {
		blocks = (n + B - 1) / B;
	}
	
	inline int lft(int i) { return i * B; }
	inline int rgt(int i) { return min((i + 1) * B, n) - 1; }
	
	inline void I() {
		pre.assign(n, -1);
		suf.assign(n, -1);
		st.assign(__lg(blocks) + 1, vector<int>(blocks, -1));
	}
	
	inline void U(int x, int v) {
		int b = x / B;
		for (int i = x; i <= rgt(b); i++) chmax(pre[i], v);
		for (int i = x; i >= lft(b); i--) chmax(suf[i], v);
		
		chmax(st[0][b], v);
		for (int i = 1; (1 << i) <= blocks; i++) {
			int L = max(0, b - (1 << i) + 1), R = min(b, blocks - (1 << i));
			for (int j = L; j <= R; j++) chmax(st[i][j], v);
		}
	}
	
	inline int Q(int l, int r) {
		int bl = l / B, br = r / B;
		if (bl == br) return -1;
		if (bl + 1 == br) return max(suf[l], pre[r]);
		int k = __lg(br - bl - 1);
		return max({suf[l], pre[r], st[k][bl + 1], st[k][br - (1 << k)]});
	}
};

struct Block {
	int n, B, blocks;
	vector<int> a, pre;
	
	inline Block() {}
	inline Block(int _n) : n(_n), B(sqrt(_n)), blocks((_n + B - 1) / B) { clear(); }
	
	inline void clear() {
		a.assign(n, 0);
		pre.assign(blocks, 0);
	}
	
	inline void add(int x, int v) {
		const int bl = x / B;
		for (int i = x; i < n && i / B == bl; i++) a[i] += v;
		for (int i = bl; i < blocks; i++) pre[i] += v;
	}
	
	inline int ask(int x) {
		if (x < 0) return 0;
		const int bl = x / B;
		if (bl == 0) return a[x];
		else return pre[bl - 1] + a[x];
	}
	
	inline int ask(int l, int r) {
		return ask(r) - ask(l - 1);
	}
};

struct Query {
	int l, r, id;
	inline Query() {}
	inline Query(int l, int r, int id) : l(l), r(r), id(id) {}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, m, q;
	qin >> n >> m >> q;
	
	vector<int> a(n), idx(n);
	vector<basic_string<int>> pos(n);
	for (int i = 0; i < n; i++) {
		qin >> a[i], a[i]--;
		idx[i] = pos[a[i]].size();
		pos[a[i]] += i;
	}
	
	vector<int> L(m), R(m);
	vector<basic_string<int>> F(n);
	for (int i = 0; i < m; i++) {
		qin >> L[i] >> R[i];
		L[i]--, R[i]--;
		F[L[i]] += i;
	}
	
	const int B = sqrt(n);
	vector<vector<Query>> qry(n);
	
	for (int i = 0, l, r, k; i < q; i++) {
		qin >> l >> r >> k;
		l--, r--, k--;
		qry[k].emplace_back(l, r, i);
	}
	
	// Segment Tree
	int size;
	for (size = 1; size < m; size <<= 1);
	
	vector<int> d(size << 1), pre(n + 1);
	auto query = [&](int l, int r) {
		if (l > r) return 0;
		l += size, r += size + 1;
		int ans = 0;
		while (l < r) {
			if (l & 1) chmax(ans, d[l++]);
			if (r & 1) chmax(ans, d[--r]);
			l >>= 1, r >>= 1;
		}
		return ans;
	};
	
	Block ds(n);
	RMQ rmq(m); rmq.I();
	vector<int> ans(q), pt(q, -1);
	vector<bool> vis(q);
	
	for (int k = 0; k < n; k++) {
		// Large
		if (pos[k].size() > B) {
			for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + (a[i] == k);
			
			d.assign(size << 1, 0);
			for (int i = 0; i < m; i++) d[size + i] = pre[R[i] + 1] - pre[L[i]];
			for (int i = size - 1; i >= 1; i--) d[i] = max(d[i << 1], d[i << 1 | 1]);
			
			for (auto [l, r, id] : qry[k]) ans[id] = query(l, r);
		}
		
		// Partial blocks of small
		else {
			for (auto i : pos[k]) ds.add(i, 1);
			for (auto [l, r, id] : qry[k]) {
				if (l / rmq.B == r / rmq.B) {
					vis[id] = true;
					for (int j = l; j <= r; j++) 
						chmax(ans[id], ds.ask(L[j], R[j])); 
				}
			}
			for (auto i : pos[k]) ds.add(i, -1);
		}
	}
	
	// Small
	for (int i = 0; i < n; i++) {
		for (auto j : F[i]) rmq.U(j, R[j]);
		const int k = a[i];
		if (pos[k].size() > B) continue;
		for (auto [l, r, id] : qry[k]) {
			if (vis[id]) continue;
			int R = rmq.Q(l, r);
			while (pt[id] + 1 < pos[k].size() && pos[k][pt[id] + 1] <= R) pt[id]++;
			chmax(ans[id], pt[id] - idx[i] + 1);
		}
	}
	
	for (int i = 0; i < q; i++) qout << ans[i] << '\n';
	return 0;
}
```
::::
