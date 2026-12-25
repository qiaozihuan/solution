# Description
给你序列 $a_1\sim a_n$ 和 $m$ 个初始为空的集合 $s_1\sim s_m$。

执行 $q$ 次操作，分两种：

- $1\; l\; r\; k$：令 $s_k\gets s_k\cup [l,r]$。
- $2 \;l \;r \;k$：求 $\sum_{i\in [l,r]} [a_i\in s_k]$。

# Limitations
$1\le n,q\le 10^6,1\le a_i,m\le 10^9,1\le k\le m$

对于操作 $1$，$1\le l\le r\le 10^9$。对于操作 $2$，$1\le l\le r\le n$。

**保证 $m>1$ 时 $1\le n,q\le 3\times 10^5$**。

# Solution
值域是假的，我们直接对 $a_i$ 和每个询问的 $k$ 离散化。下面忽略并查集复杂度，且认为 $n,m,q$ 同阶。

若 $m=1$，维护 $f_i=[a_i\in s]$。对于 $1$ 操作，遍历每个 $x\in [l,r]$，对每个 $a_i=x$，将 $f_i$ 加上 $1$，对于 $2$ 操作，答案就是 $f$ 的区间和。注意到每个值只会被加入 $S$ 一次，所以用并查集跳过已经加入的值，并用 BIT 维护 $f$，时间复杂度 $O(n\log n)$。

若 $m>1$，$n\le 3\times 10^5$ 明示根号，由于每个 $s_k$ 独立，可设 $p_k$ 表示对第 $k$ 个集合的操作序列。

考虑根号分治。对于 $|p_k|>\sqrt n$ 的 $k$，这样的 $k$ 只有 $O(\sqrt n)$ 个。直接套用 $m=1$ 的做法，则总共有 $O(n\sqrt n)$ 次修改，$O(n)$ 次询问，用 $O(1)-O(\sqrt n)$ 分块维护 $f$ 即可。

对于 $|p_k|\le \sqrt n$ 的 $k$，它们的 $s_k$ 上的值域连续段只有 $O(\sqrt n)$ 段。对每个 $k$，在值域维上用 ODT 求出若干个矩形 $(l_j,r_j,s_j,e_j)$，表示 $[l_j,r_j]$ 这个值域连续段在第 $[s_j,e_j]$ 个操作间存在。那么询问（在 $p_k$ 中）就是求：
$$\sum_{i\in [l,r]} \sum_{j}^{} [a_i\in [l_j,r_j]\land \text{id}\in [s_j,e_j]]$$

其中 $\text{id}$ 为该询问的编号。

这是个二维数点（由于矩形只有 $O(\sqrt n)$ 个，可以直接枚举矩形），将所有矩形挂在其对应的 $k$ 上，所有询问 $(l,r,k)$ 差分后挂在序列维上。

对序列维做扫描线，用一个 DS 维护值域维。总共有 $O(n)$ 次修改，$O(n\sqrt n)$ 次询问，使用 $O(\sqrt n)-O(1)$ 分块即可。

以上全部可以做到 $O(n\sqrt n)$ 时间，$O(n)$ 空间，做完了。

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

struct dsu {
	vector<int> fa;
	inline dsu() {}
	inline void init(int n) {
		fa.resize(n);
        for (int i = 0; i < n; i++) fa[i] = i;
    }
    
    inline int find(int x) {
        while (x != fa[x]) x = fa[x] = fa[fa[x]];
        return x;
    }
    
    inline void unite(int u, int v) {
        u = find(u), v = find(v);
        if (u != v) fa[u] = v;
    }
};

inline int lowbit(int x) {
	return x & -x;
}

template<class T>
struct fenwick {
	int n;
	vector<T> c;
	
	inline fenwick() {}
	inline fenwick(int _n): n(_n) { c.resize(n + 1); }
	
	inline fenwick(const vector<T> &a): n(a.B()) {
		c.resize(n + 1);
		for (int i = 1; i <= n; i++) {
			c[i] = c[i] + a[i - 1];
			int j = i + lowbit(i);
			if (j <= n) c[j] = c[j] + c[i];
		}
	}
	
	inline void add(int x, const T& v) {
		for (int i = x + 1; i <= n; i += lowbit(i)) c[i] = c[i] + v;
	}
	
	inline T ask(int x) {
		T ans{};
		for (int i = x + 1; i; i -= lowbit(i)) ans = ans + c[i];
		return ans;
	}

	inline T ask(int l, int r) { return ask(r) - ask(l - 1); }
};

struct FastM {
	int n, B, blocks;
	vector<int> a, s;
	
	inline FastM() {}
	inline FastM(int _n) : n(_n), B(sqrt(_n)) {
		blocks = (n + B - 1) / B;
		clear();
	}
	
	inline void clear() {
		a.assign(n, 0);
		s.assign(blocks, 0);
	}
	
	inline int L(int x) { return B * x; }
	inline int R(int x) { return min(n, L(x) + B) - 1; }
	
	inline void add(int x, int v) { a[x] += v, s[x / B] += v; }
	inline int _ask(int l, int r) {
		int res = 0;
		for (int i = l; i <= r; i++) res += a[i];
		return res;
	}
	
	inline int ask(int l, int r) {
		const int bl = l / B, br = r / B;
		if (bl == br) return _ask(l, r);
		int res = _ask(l, R(bl)) + _ask(L(br), r);
		for (int i = bl + 1; i < br; i++) res += s[i];
		return res;
	}
};

struct FastQ {
	int n, B, blocks;
	vector<int> a, pre;
	
	inline FastQ() {}
	inline FastQ(int _n) : n(_n), B(sqrt(_n)), blocks((_n + B - 1) / B) { clear(); }
	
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

inline vector<int> discrete(const vector<int>& a) {
	auto disc = a;
	sort(disc.begin(), disc.end());
	disc.erase(unique(disc.begin(), disc.end()), disc.end());
	return disc;
}

constexpr int B = 700;
struct Oper {
	int op, l, r, k;
	inline Oper() {}
	inline Oper(int op, int l, int r, int k) : op(op), l(l), r(r), k(k) {}
};

struct Rect {
	int l, r, L, R;
	inline Rect() {}
	inline Rect(int l, int r, int L, int R) : l(l), r(r), L(L), R(R) {}
};

struct ODT {
	struct Node {
		int l, r, bg, val;
		bool operator < (const Node &y) const { return l < y.l; }
		Node(int L): l(L) {}
		Node(int L, int R, int Bg, int Val): l(L), r(R), bg(Bg), val(Val) {}
	};
	
	int tim; set<Node> s;
	vector<Rect> rect;
	
	inline void init(int n) {
		tim = -1;
		vector<Rect>().swap(rect);
		set<Node>().swap(s);
		s.emplace(0, n - 1, -1, 0);
	}
	
	inline set<Node>::iterator split(int p) {
		auto it = s.lower_bound(p);
		if (it != s.end()) if (it->l == p) return it;
		--it; int l = it->l, r = it->r, bg = it->bg, val = it->val;
		if (val) rect.emplace_back(l, r, bg, tim - 1);
		
		s.erase(it);
		s.emplace(l, p - 1, tim, val);
		return s.emplace(p, r, tim, val).first;
	}
	
	inline void assign(int l, int r, int t) {
		tim = t;
		auto it_r = split(r + 1);
		auto it_l = split(l);
		for (auto it = it_l; it != it_r; it++)
			if (it->val != 0) rect.emplace_back(it->l, it->r, it->bg, tim - 1);
		s.erase(it_l, it_r);
		s.emplace(l, r, tim, 1);
	}
	
	inline void final(int t) {
		tim = t;
		for (auto i : s) if (i.val) rect.emplace_back(i.l, i.r, i.bg, tim);
	}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q, m;
	cin >> n >> q >> m;
	
	vector<int> a(n);
	for (int i = 0; i < n; i++) cin >> a[i];
	
	auto disc = discrete(a);
	const int c = disc.size();
	vector<basic_string<int>> pos(c);
	for (int i = 0; i < n; i++) {
		a[i] = lower_bound(disc.begin(), disc.end(), a[i]) - disc.begin();
		pos[a[i]] += i;
	}
	
	dsu uf;
	if (m == 1) {
		fenwick<int> bit(n);
		uf.init(n + 1);
		
		for (int i = 0, op, l, r, k; i < q; i++) {
			cin >> op >> l >> r >> k;
			if (op == 1) {
				l = lower_bound(disc.begin(), disc.end(), l) - disc.begin();
				r = upper_bound(disc.begin(), disc.end(), r) - disc.begin() - 1;
				if (l > r) continue;
				while (true) {
					int p = uf.find(l);
					if (p > r) break;
					for (auto j : pos[p]) bit.add(j, 1);
					uf.unite(p, p + 1);
				}
			}
			else {
				l--, r--;
				cout << bit.ask(l, r) << '\n';
			}
		}
		return 0;
	}
	
	vector<Oper> ori(q);
	vector<int> tmp;
	for (int i = 0, op, l, r, k; i < q; i++) {
		cin >> op >> l >> r >> k;
		ori[i] = {op, l, r, k};
		tmp.push_back(k);
	}
	
	// Discrete
	tmp = discrete(tmp);
	m = tmp.size();
	for (auto &it : ori) {
		it.k = lower_bound(tmp.begin(), tmp.end(), it.k) - tmp.begin();
		if (it.op == 1) {
			it.l = lower_bound(disc.begin(), disc.end(), it.l) - disc.begin();
			it.r = upper_bound(disc.begin(), disc.end(), it.r) - disc.begin() - 1;
		}
		else it.l--, it.r--;
	}
	
	vector<int>().swap(disc);
	vector<int>().swap(tmp);
	
	vector<basic_string<int>> opt(m);
	for (int i = 0; i < q; i++) 
	    if (ori[i].op == 2 || (ori[i].op == 1 && ori[i].l < c && ori[i].r >= 0)) 
		    opt[ori[i].k] += i;
	
	// Solve
	FastM b1(n); ODT odt;
	vector<int> ans(q);
	vector<vector<Rect>> sec(m);
	vector<vector<pair<int, int>>> qry(n);
	
	for (int i = 0; i < m; i++) {
		// Large
		if (opt[i].size() > B) {
			uf.init(n + 1);
			b1.clear();
			for (auto j : opt[i]) {
				if (ori[j].op == 1) {
					while (true) {
						int p = uf.find(ori[j].l);
						if (p > ori[j].r) break;
						for (auto t : pos[p]) b1.add(t, 1);
						uf.unite(p, p + 1);
					}
				}
				else ans[j] = b1.ask(ori[j].l, ori[j].r);
			}
		}
		
		// Small
		else {
			odt.init(c);
			for (auto j : opt[i]) {
				if (ori[j].op == 1) odt.assign(ori[j].l, ori[j].r, j);
				else {
					qry[ori[j].r].emplace_back(j, 1);
					if (ori[j].l > 0) qry[ori[j].l - 1].emplace_back(j, -1);
				}
			}
			odt.final(q);
			sec[i] = odt.rect;
		}
		basic_string<int>().swap(opt[i]);
	}
	
	FastQ b2(n);
	for (int i = 0; i < n; i++) {
		b2.add(a[i], 1);
		for (auto j : qry[i])
			for (auto t : sec[ori[j.first].k])
				if (t.L <= j.first && j.first <= t.R) 
				    ans[j.first] += j.second * b2.ask(t.l, t.r);
	}
	
	for (int i = 0; i < q; i++) if (ori[i].op == 2) cout << ans[i] << '\n';

	return 0;
}
```
::::
