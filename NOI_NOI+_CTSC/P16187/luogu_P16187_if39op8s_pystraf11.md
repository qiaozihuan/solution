# Description
给定值域 $[0,2^w)$ 的序列 $a_1\sim a_n$，定义 $F(l,r)=\min\limits_{i\in [l,r]}\max\limits_{j\in [l,r]} \{a_i\oplus a_j\}$。

$q$ 次查询 $l,r,d$，求有几个 $[L,R]\in [l,r]$，满足 $F(L,R)$ 的最高 $0$ 位下标（若没有 $0$ 位，则定义为 $-1$）$\le d$。

# Limitations
$1\le n,q\le 10^5,0\le d+1\le w\le 30$

$0\le a_i<2^w,1\le l\le r\le n$

$3.25\text{s},512\text{MB}$

# Solution
视 $n,q$ 同阶，把询问按 $d$ 分组，每组内设 $b_i$ 为 $a_i$ 的高 $k=w-d-1$ 位，那么条件变为 $F(L,R)=2^k-1$，此时容易证明：若 $[L,R]$ 满足条件，那么 $b_L\sim b_R$ 中出现的值能全部配成 $x\oplus y=2^k-1$ 的 pair。

扫描线扫 $r$，维护 $p_x$ 表示 $x$ 上一次出现位置，$c_l$ 表示 $[l,r]$ 中没配对的值个数。考虑加入 $r$ 的影响，设 $x=b_r,y=b_r\oplus (2^k-1)$，画数轴分析可以得到，$c(\min(p_x,p_y),\max(p_x,p_y)]$ 会减去 $1$，$c(p_y,r]$ 会加上 $1$。显然单个 $r$ 的贡献是 $c_l=0$ 的个数，查询变为区间 $0$ 个数的历史和，线段树维护一下即可。

复杂度 $O(wn\log n)$，注意卡常，特判 $d=w-1$ 的情况。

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

#define ls (u << 1)
#define rs (u << 1 | 1)

struct SGT {
	struct node { int min, cnt, add, his; i64 ans; }; int n; vector<node> tr;
	void init(int _n) { n = _n, tr.assign(n << 2, {}), build(1, 0, n - 1); }
	
	void push_add(int u, int x) { tr[u].min += x, tr[u].add += x; }
	void push_his(int u, int x) { tr[u].ans += 1LL * tr[u].cnt * x, tr[u].his += x; }
	
	void push_down(int u) {
		push_add(ls, tr[u].add), push_add(rs, tr[u].add);
		if (tr[ls].min == tr[u].min) push_his(ls, tr[u].his);
		if (tr[rs].min == tr[u].min) push_his(rs, tr[u].his);
		tr[u].add = tr[u].his = 0;
	}
	
	void push_up(int u) {
		tr[u].min = min(tr[ls].min, tr[rs].min), tr[u].cnt = 0;
		if (tr[u].min == tr[ls].min) tr[u].cnt += tr[ls].cnt;
		if (tr[u].min == tr[rs].min) tr[u].cnt += tr[rs].cnt;
		tr[u].ans = tr[ls].ans + tr[rs].ans;
	}
	
	void build(int u, int l, int r) {
		tr[u].cnt = r - l + 1;
		if (l == r) return;
		const int mid = (l + r) >> 1;
		build(ls, l, mid);
		build(rs, mid + 1, r);
	}
	
	void add(int u, int l, int r, int L, int R, int x) {
		if (L > R) return;
		if (L <= l && r <= R) { push_add(u, x); return; }
		const int mid = (l + r) >> 1; push_down(u);
		if (L <= mid) add(ls, l, mid, L, R, x);
		if (R > mid) add(rs, mid + 1, r, L, R, x);
		push_up(u);
	}
	
	void his(int u, int l, int r, int L, int R, int x) {
		if (L > R) return;
		if (L <= l && r <= R) { if (tr[u].min == 0) push_his(u, x); return; }
		const int mid = (l + r) >> 1; push_down(u);
		if (L <= mid) his(ls, l, mid, L, R, x);
		if (R > mid) his(rs, mid + 1, r, L, R, x);
		push_up(u);
	}
	
	i64 ask(int u, int l, int r, int L, int R) {
		if (L > R) return 0;
		if (L <= l && r <= R) return tr[u].ans;
		const int mid = (l + r) >> 1; push_down(u);
		i64 ans = 0;
		if (L <= mid) ans += ask(ls, l, mid, L, R);
		if (R > mid) ans += ask(rs, mid + 1, r, L, R);
		return ans;
	}
	
	void add(int l, int r, int x) { add(1, 0, n - 1, l, r, x); }
	void his(int l, int r, int x) { his(1, 0, n - 1, l, r, x); }
	i64 ask(int l, int r) { return ask(1, 0, n - 1, l, r); }
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q, w;
	cin >> n >> q >> w;
	
	vector<int> a(n);
	for (int i = 0; i < n; i++) cin >> a[i];
	
	vector<vector<array<int, 3>>> qry(w);
	vector<i64> ans(q);
	for (int i = 0, l, r, d; i < q; i++) {
		cin >> l >> r >> d, l--, r--, d++;
		if (d == w) { int len = r - l + 1; ans[i] = 1ll * len * (len + 1) / 2; }
		else qry[d].push_back({l, r, i});
	}
	
	vector<int> disc, last; SGT seg;
	auto find = [&](int x) { return lower_bound(disc.begin(), disc.end(), x) - disc.begin(); };
	
	vector<vector<array<int, 2>>> adj(n);
	for (int d = 0; d < w; d++) {
		if (qry[d].empty()) continue;
		int mask = (1 << (w - d)) - 1; disc.clear();
		for (int i = 0; i < n; i++) {
			int t = a[i] >> d;
			disc.push_back(t), disc.push_back(t ^ mask);
		}
		sort(disc.begin(), disc.end());
		disc.erase(unique(disc.begin(), disc.end()), disc.end());
		for (auto [l, r, id] : qry[d]) adj[r].push_back({l, id});
		
		seg.init(n), last.assign(disc.size(), -1); 
		for (int r = 0; r < n; r++) {
			int t = a[r] >> d, ip = find(t), iq = find(t ^ mask);
			seg.add(min(last[ip], last[iq]) + 1, max(last[ip], last[iq]), -1);
			seg.add(last[iq] + 1, r, 1), last[ip] = r, seg.his(0, r, 1);
			for (auto [l, id] : adj[r]) ans[id] = seg.ask(l, r); adj[r].clear();
		}
	}
	
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';
	return 0;
}
```
::::
