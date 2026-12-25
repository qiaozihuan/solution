令 $A_i\gets (-1)^{i+1}A_i$。

每次询问有显然的 $O(n)$ 贪心。依次考虑每一个 $A_i$，在过程中维护 $s,ans$。

1. $s\gets\max\{0,s+A_i\}$
2.  $ans\gets ans+\left\lfloor\frac{s}{k}\right\rfloor$
3.  $s\gets s \bmod k$

考虑 $k\le 10$ 怎么做。发现如果两个 $l$ 在某一时刻对应的 $s$ 相同，那么之后两者的 $s$ 一定一直相同，并且之后 $r$ 增加对两个位置的 $ans$ 带来的贡献也相同。可以用带权并查集维护 $k$ 个集合实现给所有集合内的数的 $ans$ 加某一个值。如果有若干 $s$ 变成 $0$ 了，就把集合合并。

$k$ 大的时候不能每次暴力对每一个集合修改 $s$ 和 $ans$，考虑用线段树维护。把 $s\bmod k=t$ 的点放到集合 $S_t$，把这个集合放到线段树 $t$ 的位置上。

如果当前考虑到的 $A_i>0$，那么更新 $ans$ 的操作，对不同集合加的值只有 $2$ 种不同的值，并且是连续的区间，线段树区间加即可。然后是维护的所有集合的位置需要在环上平移，这个操作是不容易实现的，但是可以反向平移环的起点，任意时刻线段树维护的序列对应的 $\text{}\bmod k$ 的值都是形如 $p+1,p+2,\dots,k-1,0,1,2,\dots,p$ 这种。这样可以 $O(1)$ 完成这个 $s\gets s \bmod k$ 的操作，同时不改变更新 $ans$ 时两种值是连续的区间的性质（一个区间可能平移后是一个前缀和一个后缀，因此更新 $ans$ 至多只需要 $3$ 次区间加）。

如果当前考虑到的 $A_i<0$，那么会有一些位置变成 $0$，暴力合并即可。然后平移操作和之前一样。

时空复杂度 $O(N\log K)$。


代码写太丑了。

::::info[code]

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 5e5 + 5;
int n, q, k, rt = 1;
int a[N], ans[N], mp[N];
vector<pair<int, int>> Q[N];
int lc[N * 47], rc[N * 47], t[N * 47], tot = 1;
map<int, int> rep;
void pd(int p) {
	if(t[p]) {
		if(lc[p]) t[lc[p]] += t[p];
		if(rc[p]) t[rc[p]] += t[p];
		t[p] = 0;
	}
}
void ins(int &p, int l, int r, int x, int v) {
	if(!p) p = ++tot;
	if(l == r) {
		rep[x] = v;
		if(v) mp[v] = x;
		t[p] = 0;
		return;
	}
	pd(p);
	int mid = (l + r) >> 1;
	if(x <= mid) ins(lc[p], l, mid, x, v);
	else ins(rc[p], mid + 1, r, x, v);
}
void add(int &p, int l, int r, int L, int R, int v) {
	if(!p) return;
	if(L <= l && r <= R) {
		t[p] += v;
		return;
	}
	pd(p);
	int mid = (l + r) >> 1;
	if(L <= mid) add(lc[p], l, mid, L, R, v);
	if(R > mid) add(rc[p], mid + 1, r, L, R, v);
}
int qry(int &p, int l, int r, int x) {
	if(!p) return 0;
	if(l == r) return t[p];
	pd(p);
	int mid = (l + r) >> 1;
	if(x <= mid) return qry(lc[p], l, mid, x);
	else return qry(rc[p], mid + 1, r, x);
}
int fa[N], val[N];
int find(int x) {
	if(fa[x] == x) return x;
	int p = find(fa[x]);
	val[x] += val[fa[x]];
	fa[x] = p;
	return p;
}
void merge(int x, int y) {
	x = find(x), y = find(y);
	if(x == y) return;
	fa[x] = y;
	val[x] = (rep[mp[x]] == x ? qry(rt, 0, k - 1, mp[x]) : 0) - (rep[mp[y]] == y ? qry(rt, 0, k - 1, mp[y]) : 0);
}
int qry(int x) {
	int p = find(x);
	return val[x] + qry(rt, 0, k - 1, mp[p]);
}
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	cin >> n >> q >> k;
	for(int i = 1; i <= n; i++) cin >> a[i], fa[i] = i;
	for(int i = 1; i <= q; i++) {
		int l, r; cin >> l >> r;
		Q[r].push_back({l, i});
	}
	set<int> s;
	int shift = 0;
	for(int i = 1; i <= n; i++) {
		if(i & 1) {
			int tmp = a[i] / k;
			int lim = k - a[i] % k;
			int u = rep[shift];
			if(u) merge(i, u);
			else ins(rt, 0, k - 1, shift, i);
			auto add1 = [&](int l, int r, int v) {
				l = (l + shift) % k;
				r = (r + shift) % k;
				if(l <= r) {
					add(rt, 0, k - 1, l, r, v);
				} else {
					add(rt, 0, k - 1, l, k - 1, v);
					add(rt, 0, k - 1, 0, r, v);
				}
			};
			if(lim < k) add1(lim, k - 1, 1);
			add1(0, k - 1, tmp);
			s.insert(shift);
			shift = (shift - a[i] % k + k) % k;
		} else {
			int shift1 = (shift + a[i]) % k;
			int u = rep[shift1];
			if(u) merge(i, u);
			else ins(rt, 0, k - 1, shift1, i), u = i;
			a[i] = min(a[i], k - 1);
			int l = shift, r = (shift + a[i]) % k;
			auto del = [&](int x) {
				if(x == shift1) return;
				merge(rep[x], u);
				rep[x] = mp[rep[x]] = 0;
				ins(rt, 0, k - 1, x, 0);
			};
			if(l <= r) {
				auto it = s.lower_bound(l);
				while(it != s.end() && *it <= r) {
					del(*it);
					it = s.erase(it);
				}
				shift = shift1;
			} else {
				auto it = s.lower_bound(l);
				while(it != s.end()) {
					del(*it);
					it = s.erase(it);
				}
				it = s.begin();
				while(it != s.end() && *it <= r) {
					del(*it);
					it = s.erase(it);
				}
				shift = shift1;
			}
			s.insert(shift1);
		}
		for(auto [l, id] : Q[i]) 
			ans[id] = qry(l);
	}
	for(int i = 1; i <= q; i++) cout << ans[i] << "\n";
}

#undef int

}


int main()
{
	z::main();
	return 0;
}
```

::::
