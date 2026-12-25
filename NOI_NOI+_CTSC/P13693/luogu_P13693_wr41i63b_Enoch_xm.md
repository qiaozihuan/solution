# Statement

对于一个序列 $a$，定义其权值为满足以下条件的正整数 $k$ 的数量：

- 存在一种将 $a$ 划分成 $k$ 段的方案，使得每一段中没出现的最小正整数相同。

给定长度为 $n$ 的序列 $a$。$q$ 次询问 $l,r$，求 $a[l,r]$ 的权值。$1\leq n,q\leq 6\times 10^5$，$1\leq a_i\leq 4\times 10^5$。

# Solution

前置知识

- [P4137](https://www.luogu.com.cn/problem/P4137) $O(\log n)$ 求区间 $\operatorname{mex}$。
- [CF1870E](https://codeforces.com/problemset/problem/1870/E) 的『极小 $\operatorname{mex}$ 区间』结论。
- [P9970](https://www.luogu.com.cn/problem/P9970) $O(n \log n)$ 求出『极小 $\operatorname{mex}$ 区间』。

我们令 $a_i \leftarrow v_i −1$，那么没出现的最小缺失元素也就是区间 $\operatorname{mex}$。

两个子区间可以合并，且合并后的 $\operatorname{mex}$ 不变。所以若能拆分成 $k$ 个子区间，则一定能分成 $\le k$ 个子区间。

根据这个性质，我们将所有子区间合并成 $1$ 段，还能得出每个子区间的 $\operatorname{mex}$ 等于询问区间的 $\operatorname{mex}$。

那么问题其实就是求最多能划分成多少段，使得每段的 $\operatorname{mex}$ 值相同。

对于一个区间 $[l,r]$，若不存在 $[l',r'] \subsetneqq [l,r]$ 使得 $\operatorname{mex}(a[l',r'])=\operatorname{mex}(a[l,r])$，则称 $[l,r]$ 是一个极小 $\operatorname{mex}$ 区间。根据经典结论，极小 $\operatorname{mex}$ 区间最多只有 $3n$ 个，证明在文末给出。

询问区间 $\operatorname{mex}(a[l,r])=x$，易知区间内不存在 $\operatorname{mex}>x$ 的极小区间。考虑两个不交的『极小的 $\operatorname{x-mex}$ 区间』$[l_1,r_1],[l_2,r_2]$，中间未覆盖的部分由上知 $\operatorname{mex}<x$，拓展极小 $\operatorname{x-mex}$ 区间左右端点覆盖这些位置也不会改变 $\operatorname{mex}$。

那么我们现在的问题转化为，最大化询问区间内极小的 $\operatorname{x-mex}$ 区间个数。由于极短没有包含关系，我们贪心选择即可，跳区间倍增维护。

时间复杂度 $O((n+q) \log n)$

## Proof：

考虑长度大于 $1$ 的极小 $\operatorname{mex}$ 区间 $[l, r](l < r)$。

根据『极小的』定义，我们删去 $a_l,a_r$ 中的任何一个都会导致 $\operatorname{mex}$ 值改变，即 $\operatorname{mex}(a[l, r])>a_l,a_r$。立刻推出 $a_l \neq a_r$，否则删除任意一个都不会改变 $\operatorname{mex}$。

不妨设 $a_l>a_r$，可得到 $a_r$ 在 $a[l, r]$ 中第一次出现一次，因为去掉右端点后 $\operatorname{mex}(a[l,r-1])=a_r$。

又因为 $\operatorname{mex}(a_{l, r})>a_l>a_r$，所以值 $[0,a_l]$ 在 $a[l,r]$ 中全都出现过。

上面的限制是很强的，区间 $a[l, r]$ 内 $[0, a_l]$ 都出现过且 $a_r$ 在区间第一次出现，$r$ 是第一个满足 $[0, a_l]\in a[l, r]$ 的下标。

因此每个左端点 $l$ **有至多** $1$ 个满足 $a_l > a_r$ 的极小 $\operatorname{mex}$ 区间。

同理，可以证明每个右端点 $r$ **有至多** $1$ 个满足 $a_l < a_r$ 的极小 $\operatorname{mex}$ 区间。

加上一开始没讨论的长为 $1$ 的区间，得到结论：极小 $\operatorname{mex}$ 区间最多只有 $3n$ 个。

# Code

代码使用了很唐的方式求『极小 $\operatorname{mex}$ 区间』，高妙的求法请看 P2441M 的题解。

```cpp
// by xm
// 2025.9.6
// Problem: P13693 [CEOI 2025] Equal Mex
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P13693
// Memory Limit: 1024 MB
// Time Limit: 5000 ms

// #pragma GCC optimize("Ofast,unroll-loops")

#include <bits/stdc++.h>
using namespace std;
using ll = long long; using ull = unsigned long long; using pii = pair<int, int>; using pll = pair<ll, ll>;
using ld = long double; using i128 = __int128; using u128 = unsigned __int128;
template<typename T, size_t N, size_t M > using matrix = array<array<T, M>, N>;
template<typename T1, typename T2> bool chkmin(T1& a, const T2& b) { return b < a ? (a = b, true) : false; }
template<typename T1, typename T2> bool chkmax(T1& a, const T2& b) { return b > a ? (a = b, true) : false; }
template<class... T> void debug(T&&... x) { ((cerr << x << " "), ...); cerr << "\n"; }
void fileIO(const string& x) { freopen((x + ".in").c_str(), "r", stdin), freopen((x + ".out").c_str(), "w", stdout); }
mt19937_64 gen(random_device{}());
namespace FAST_READ {
	const ll MAX_BUF = 1ll << 20;
	char buf[MAX_BUF + 5], *p1 = buf, *p2 = buf;
	char gc() {
		if(p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAX_BUF, stdin);
		if(p1 == p2) return EOF;
		else return *p1++;
	}
	ll read() {
		ll x = 0, f = 1; char ch = gc();
		while(ch < '0' || ch > '9') f = ch == '-' ? -1 : f, ch = gc();
		while(ch >= '0' && ch <= '9') x = x * 10 + ch - '0', ch = gc();
		return f * x;
	}
}
using FAST_READ::read;

const ll N = 6e5 + 5, Inf = 1e18, Mod = 1e9 + 7;

ll test_num = 1, test_case = 1, n, a[N], q, nxt[N * 4][21], tot = 0;

vector<pll> h[N];
vector<ll> pos[N];
set<pll> st[N];
pll rng[N * 4];
map<pll, ll> id;

ll pre_pos(const vector<ll> &vec, const ll &x) {
	auto p = upper_bound(vec.begin(), vec.end(), x);
	if(p != vec.begin()) return *prev(p);
	return -1;
}

ll nxt_pos(const vector<ll> &vec, const ll &x) {
	auto p = lower_bound(vec.begin(), vec.end(), x);
	if(p != vec.end()) return *p;
	return -1;
}

struct PSGT {
	struct node {
		int lson,rson,val;
	}; node tree[N*32];
	int p;
	inline int new_node(const int& k) {
		tree[++p]=tree[k];
		return p;
	}
	inline void push_up(const int& k) {
		tree[k].val=min(tree[tree[k].lson].val,tree[tree[k].rson].val);
	}
	void update(int &k,const int& l,const int& r,const int& qx,const int& val) {
		k=new_node(k);
		if(l==r) {
			tree[k].val=val;
			return;
		}
		int mid=(l+r)>>1;
		if(qx<=mid)
			update(tree[k].lson,l,mid,qx,val);
		if(qx>=mid+1)
			update(tree[k].rson,mid+1,r,qx,val);
		push_up(k);
	}
	int query(const int& k,const int& l,const int& r,const int& ql,const int& qr) {
		if(l==r)
			return l;
		int mid=(l+r)>>1,val=tree[tree[k].lson].val;
		if(val<ql)
			return query(tree[k].lson,l,mid,ql,qr);
		return query(tree[k].rson,mid+1,r,ql,qr);
	}
	int root[N],cnt;
	inline void ins(const int& x) {
		++cnt;
		root[cnt]=root[cnt-1];
		update(root[cnt],0,n,x,cnt);
	}
}; PSGT T2;
inline int mex(const int& l,const int& r) {
	return T2.query(T2.root[r],0,n,l,r);
}

void solution() {
	for(int i = 1; i <= n; i++) {
		pos[a[i]].push_back(i);
		if(a[i] > 0) h[0].push_back({i, i});
		else h[1].push_back({i, i});
		T2.ins(a[i]);
	}
	
	for(int x = 1; x <= n; x++) {
		for(auto [l, r] : h[x - 1]) {
			ll pl = pre_pos(pos[x - 1], l), pr = nxt_pos(pos[x - 1], r);
			if(pl != -1) h[mex(pl, r)].push_back({pl, r});
			if(pr != -1) h[mex(l, pr)].push_back({l, pr});
		}
		sort(h[x].begin(), h[x].end(), [](const pll &x, const pll &y) {
			auto [xl, xr] = x;
			auto [yl, yr] = y;
			if(xl == yl) return xr < yr;
			else return xl > yl;
		});
		vector<pll> tmp; ll lst = Inf;
		for(auto [l, r] : h[x]) {
			if(chkmin(lst, r)) tmp.push_back({l, r});
		}
		swap(tmp, h[x]);
		sort(h[x].begin(), h[x].end(), [](const pll &x, const pll &y) {
			auto [xl, xr] = x;
			auto [yl, yr] = y;
			if(xl == yl) return xr < yr;
			else return xl < yl;
		});
		
	}
	for(int x = 0; x <= n; x++) {
		for(auto [l, r] : h[x]) {
			id[{l, r}] = ++tot;
			rng[tot] = {l, r};
		}
		reverse(h[x].begin(), h[x].end());
		
		for(auto [l, r] : h[x]) {
			auto it = st[x].lower_bound({r + 1, 0});
			if(it == st[x].end()) nxt[id[{l, r}]][0] = Inf;
			else nxt[id[{l, r}]][0] = (*it).second;
			st[x].insert({l, id[{l, r}]});
		}
		
		reverse(h[x].begin(), h[x].end());
	}
	
	for(int k = 1; k <= 20; k++) {
		for(int u = 1; u <= tot; u++) {
			if(nxt[u][k - 1] != Inf) nxt[u][k] = nxt[nxt[u][k - 1]][k - 1];
			else nxt[u][k] = Inf;
		}
	}
}

std::vector<int> solve(
int n_, std::vector<int>& v,
int q_, std::vector<std::pair<int, int>>& queries) {
	ios::sync_with_stdio(false), cin.tie(nullptr);
	n = n_;
	for(size_t i = 0; i < v.size(); i++) a[i + 1] = v[i] - 1; // 令 a_i -> a_i - 1
	q = q_;
	
	solution();
	
	vector<int> ans;
	for(auto [l, r] : queries) {
		ll x = mex(l, r), res = 0;
		auto it = st[x].lower_bound({l, 0});
		ll u = -1;
		if(it == st[x].end()) { ans.push_back(0); continue; }
		else u = (*it).second;
		
		res++;
		
		for(int i = 20; i >= 0; i--) {
			if(nxt[u][i] != Inf && rng[nxt[u][i]].second <= r) u = nxt[u][i], res += (1ll << i);
		}
		ans.push_back(res);
	}
	return ans;
}
```
