构式宝宝题。爆炸吧这坨构式。会做法花了 30min，写代码花了 3h。

先不考虑操作 3。先维护原序列，区间覆盖区间翻转都可以简单线段树。考虑一个 VS 串的性质，相邻两位都不同，所以是 01 交替序列，如果 $a_i=a_{i+1}$ 那么 $i$ 和 $i+1$ 之间是一个断点。不妨考察一个新序列 $b_i=a_i\oplus a_{i+1}$，此时一个好区间在 $b_i$ 上表现为一个全一区间。操作 4 等价于查询 $b$ 序列的区间极长连续 $1$ 段。考虑维护序列 $b$，区间覆盖等于把 $b[l,r-1]$ 推平为 $0$，区间翻转没有影响，然后特殊单点修改左右两个端点 $l-1,r$。对每个结点维护区间极长连续 $1$ 段以及前后缀极长段用于询问，简单线段树维护可以做到 1log。

对于操作 4，发现它等于查询区间所有极长 $1$ 段中，长度大于 $k-1$ 的段的长度减去 $k-2$ 之和，我们需要求出他们的长度之和以及个数。考察当前的 $b$ 序列，首先首尾两段 $1$ 要特殊处理，这两段可以在上一步的线段树维护出来，然后考虑中间的完整 $1$ 段。我们把一个极长连续段 $(l,r)$ 的信息挂在左端点上，记录一个数组 $p_l$ 表示以 $l$ 开头的极长连续段的长度，即让 $p_l=r-l+1$，那么询问变为查询 $p$ 数组区间大于等于 $k-1$ 的数的个数以及和。对于修改，发现对 $b$ 数组的更改是单点修改，区间推平，维护极长连续段信息，所以使用 ODT。最后会对 $p$ 数组单点修改。维护 $p$ 直接上树状数组套动态开点线段树即可。复杂度 2log。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;

const int N = 5e5 + 10;
int n, Q; bool A[N];

#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
namespace SeqA {

int tr[N << 2], rept[N << 2]; bool revt[N << 2];
void build(int p, int l, int r) {
	rept[p] = -1, revt[p] = false;
	if (l == r) { tr[p] = A[l]; return ; }
	int mid = (l + r) >> 1;
	build(ls(p), l, mid); build(rs(p), mid + 1, r);
}
void frep(int p, int k) { rept[p] = k, tr[p] = k, revt[p] = false; }
void frev(int p) { revt[p] ^= 1, tr[p] ^= 1; }
void pushdown(int p) {
	if (rept[p] != -1) frep(ls(p), rept[p]), frep(rs(p), rept[p]), rept[p] = -1;
	if (revt[p]) frev(ls(p)), frev(rs(p)), revt[p] = false;
}
void replace(int p, int l, int r, int x, int y, int k) {
	if (x <= l && y >= r) return frep(p, k);
	int mid = (l + r) >> 1; pushdown(p);
	if (x <= mid) replace(ls(p), l, mid, x, y, k);
	if (y > mid) replace(rs(p), mid + 1, r, x, y, k);
	return ;
}
void reverse(int p, int l, int r, int x, int y) {
	if (x <= l && y >= r) return frev(p);
	int mid = (l + r) >> 1; pushdown(p);
	if (x <= mid) reverse(ls(p), l, mid, x, y);
	if (y > mid) reverse(rs(p), mid + 1, r, x, y);
}
int query(int p, int l, int r, int x) {
	if (l == r) return tr[p];
	int mid = (l + r) >> 1; pushdown(p);
	return (x <= mid ? query(ls(p), l, mid, x) : query(rs(p), mid + 1, r, x));
}

}

int CNT = 0;
namespace DS {

int Ansc, Anss;
int trs[N * 80], trc[N * 80], ptot, ls[N * 80], rs[N * 80], cur[N];
void query(int p, int l, int r, int x, int y) {
	if (!p) return ;
	if (x <= l && y >= r) { Ansc += trc[p], Anss += trs[p]; return ; }
	int mid = (l + r) >> 1;
	if (x <= mid) query(ls[p], l, mid, x, y);
	if (y > mid) query(rs[p], mid + 1, r, x, y);
}
void update(int& p, int l, int r, int x, int k) {
	++ CNT;
	if (!p) p = ++ ptot;
	trs[p] += k * x; trc[p] += k;
	if (l == r) return ;
	int mid = (l + r) >> 1;
	if (x <= mid) update(ls[p], l, mid, x, k); 
	else update(rs[p], mid + 1, r, x, k);
}
int rt[N];
void modify(int x, int k) {
	for (int i = x; i <= n; i += i & -i)
		update(rt[i], 0, n, cur[x], -1), update(rt[i], 0, n, k, 1);
	cur[x] = k;
}
void query(int u, int k) {
	for (int i = u; i; i ^= i & -i) query(rt[i], 0, n, k, n);
}
int query(int l, int r, int k) {
	Ansc = Anss = 0; query(l - 1, k); Ansc = -Ansc, Anss = -Anss;
	query(r, k); 
	return Anss - Ansc * (k - 1);
}

}

set<pair<int, int> > s;
void erase(int l, int r) {
	s.erase({l, r}); DS::modify(l, 0);
}
void insert(int l, int r) {
	s.insert({l, r}); DS::modify(l, r - l + 1);
}
void modify1(int x) {
	auto it = s.upper_bound({x + 1, 0});
	if (it == s.begin()) {
		if (it == s.end() || it->first > x + 1) return insert(x, x);
		else {
			int r = it->second; erase(x + 1, r); insert(x, r);
		}
	} else {
		auto itp = prev(it); int l = x, r = x;
		if (itp->second >= x) return ;
		if (it != s.end() && it->first == x + 1) 
            r = it->second, erase(it->first, it->second);
		if (itp->second == x - 1) l = itp->first, erase(itp->first, itp->second);
		insert(l, r);
	}
}
void modify0(int x) {
	auto it = s.upper_bound({x + 1, 0});
	if (it == s.begin()) return ;
	it = prev(it);
	if (it->second < x) return ;
	int l = it->first, r = it->second; erase(l, r);
	if (l < x) insert(l, x - 1);
	if (r > x) insert(x + 1, r);
}
void clear(int l, int r) {
	if (l > r) return ;
	auto it = s.lower_bound({l, 0});
	vector<pair<int, int> > ins;
	if (it != s.begin()) {
		auto itp = prev(it);
		if (itp->second >= l) {
			auto [x, y] = *itp;
			ins.push_back({x, l - 1});
			if (itp->second > r) ins.push_back({r + 1, y});
			DS::modify(x, 0); s.erase(itp);
		}
	}
	while (it != s.end() && it->first <= r) {
		DS::modify(it->first, 0);
		if (it->second > r) ins.push_back({r + 1, it->second});
		it = s.erase(it);
	}
	for (auto x : ins) insert(x.first, x.second);
}

namespace SeqB {

struct Node { int len, pre, suf, res; } tr[N << 2]; bool rept[N << 2];
const Node operator+(const Node a, const Node b) {
	return {a.len + b.len, (a.pre == a.len ? a.len + b.pre : a.pre),
			(b.suf == b.len ? b.len + a.suf : b.suf), max({a.res, b.res, a.suf + b.pre})};
}
void build(int p, int l, int r) {
	if (l == r) { 
		int t = (A[l] ^ A[l + 1]); tr[p] = {1, t, t, t}; 
		if (t) modify1(l);
		else modify0(l);
		return ; 
	}
	int mid = (l + r) >> 1;
	build(ls(p), l, mid), build(rs(p), mid + 1, r);
	tr[p] = tr[ls(p)] + tr[rs(p)];
}
void frep(int p) { tr[p].pre = tr[p].suf = tr[p].res = 0; rept[p] = true; }
void pushdown(int p) { if (rept[p]) frep(ls(p)), frep(rs(p)), rept[p] = false; }
void replace(int p, int l, int r, int x, int y) {
	if (x > r || y < l) return ;
	if (x <= l && y >= r) return frep(p);
	int mid = (l + r) >> 1; pushdown(p);
	replace(ls(p), l, mid, x, y), replace(rs(p), mid + 1, r, x, y);
	tr[p] = tr[ls(p)] + tr[rs(p)];
}
void update(int p, int l, int r, int x) {
	if (l == r) {
		int t = SeqA::query(1, 1, n, l) ^ SeqA::query(1, 1, n, l + 1);
		tr[p] = {1, t, t, t}; 
		if (t) modify1(l);
		else modify0(l);
		return ;
	}
	int mid = (l + r) >> 1; pushdown(p);
	if (x <= mid) update(ls(p), l, mid, x);
	else update(rs(p), mid + 1, r, x);
	tr[p] = tr[ls(p)] + tr[rs(p)]; return ;
}
Node query(int p, int l, int r, int x, int y) {
	if (x <= l && y >= r) return tr[p];
	int mid = (l + r) >> 1; pushdown(p);
	if (y <= mid) return query(ls(p), l, mid, x, y);
	if (x > mid) return query(rs(p), mid + 1, r, x, y);
	return query(ls(p), l, mid, x, y) + query(rs(p), mid + 1, r, x, y);
}

}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n >> Q;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	SeqA::build(1, 1, n); SeqB::build(1, 1, n - 1);
	int o, l, r, k;
	while (Q --) {
		cin >> o >> l >> r;
		if (o <= 1) {
			SeqA::replace(1, 1, n, l, r, o); 
			SeqB::replace(1, 1, n - 1, l, r - 1);
			clear(l, r - 1);
			if (l > 1) SeqB::update(1, 1, n - 1, l - 1); 
			if (r < n) SeqB::update(1, 1, n - 1, r);
		} else if (o == 2) {
			SeqA::reverse(1, 1, n, l, r); 
			if (l > 1) SeqB::update(1, 1, n - 1, l - 1); 
			if (r < n) SeqB::update(1, 1, n - 1, r);
		} else if (o == 3) {
			cin >> k; -- k; if (l == r) { cout << "0\n"; continue; }
			auto tmp = SeqB::query(1, 1, n - 1, l, r - 1);
			if (tmp.pre == tmp.len) cout << max(0, tmp.len - k + 1) << "\n";
			else {
				int Ans = max(0, tmp.pre - k + 1) + max(0, tmp.suf - k + 1);
				int x = l + tmp.pre, y = r - 1 - tmp.suf;
				if (x <= y) Ans += DS::query(x, y, k);
				cout << Ans << "\n";
			}
		} else {
			if (l == r) cout << "1\n";
			else cout << SeqB::query(1, 1, n - 1, l, r - 1).res + 1 << "\n";
		}
	}
	cerr << CNT << " " << DS::ptot << "\n";
	return 0;
}
```
