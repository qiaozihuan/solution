# Description
给定序列 $a=(a_1,a_2,\cdots,a_n)$，执行 $q$ 次操作，操作分两种：

- `1 l r x y`：对每个 $i\in [l,r]$，若 $a_i=x$ 则执行 $a_i\gets y$。
- `2 l r`：求下面式子的值。
$$(\prod_{i=l}^r \binom{\sum_{j=l}^i a_j}{a_i})\bmod 998244353$$

# Limitations
$1\le n,q,a_i,x,y\le 10^5$

$1\le l\le r\le n$

任意时刻 $\sum a_i\le 10^7$

$1.5\text{s},511\text{MB}$

# Solution

容易将式子化为 
$$\frac{(\sum_{i=l}^r a_i)!}{\prod_{i=l}^r (a_i!)}$$

我们只需维护：区间和 $sum$，区间阶乘**逆元**之积 $prod$。

因为值域不大，我们可以直接预处理阶乘和逆元。

然后需要处理区间替换，考虑 [P4119](https://www.luogu.com.cn/problem/p4119) 的套路，分块，对每块开一个并查集，并维护每种数在并查集中的代表节点 $rt_i$，以及 $rt_i$ 的子树大小 $siz_i$。整块替换时：

- 若 $x$ 不存在，直接忽略。
- 若 $x$ 存在，$y$ 不存在，直接 $rt_y\gets rt_x$。
- 否则更新 $sum\gets sum+(y-x)\times siz_x, prod\gets prod\times (x!)^{siz_x}\times ((y!)^{-1})^{siz_x}$，然后把 $rt_y$ 合并到 $rt_x$ 上。这里需要提前预处理 $(x!)^i$ 和 $((y!)^i)^{-1}$。

散块直接暴力修改然后重构整个块。

然后做完了，时间复杂度 $O(n\sqrt n)$，空间可以逐块处理做到 $O(n)$，不是很卡常，实测取 $B=256$ 能过。

# Code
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

namespace fastio {}
using fastio::read;
using fastio::write;

constexpr int B = 256, mod = 998244353, V = 1e5 + 10, W = 1e7 + 10;
using pii = pair<int, int>;

inline int add(int a, int b) { return (a + b >= mod) ? (a + b - mod) : (a + b); }
inline int mul(int a, int b) { return 1LL * a * b % mod; }
inline int qpow(int a, int b) {
	int res = 1;
	while (b){
		if (b & 1) res = mul(res, a);
		a = mul(a, a);
		b >>= 1;
	}
	return res;
}

int fac[W], inv[V], hfac[V][B + 1], hinv[V][B + 1];

inline void init() {
	inv[0] = fac[0] = fac[1] = 1;
	for (int i = 2; i < W; i++) fac[i] = mul(fac[i - 1], i);
	inv[V - 1] = qpow(fac[V - 1], mod - 2);
	for (int i = V - 2; i; i--) inv[i] = mul(inv[i + 1], i + 1);
	
	for (int i = 1; i < V; i++) {
		hfac[i][0] = hinv[i][0] = 1;
		for (int j = 1; j <= B; j++) {
			hfac[i][j] = mul(hfac[i][j - 1], fac[i]);
			hinv[i][j] = mul(hinv[i][j - 1], inv[i]);
		}
	}
}

struct Block {
	int bl, br, len, sum, mul;
	vector<pii> e;
	vector<int> v, fa;
	
	inline void init(vector<int>& a, int _bl, int _br) {
		bl = _bl, br = _br;
		len = br - bl + 1;
		sum = 0, mul = 1;
		
		e.assign(V, {-1, 0});
		v.resize(len), fa.resize(len, -1);
		build(a);
	}
	
	inline void build(vector<int>& a) {
		sum = 0, mul = 1;
		for (int i = bl; i <= br; i++) {
			auto & [root, siz] = e[a[i]];
			if (root == -1) {
				root = i - bl, siz = 1;
				fa[i - bl] = i - bl, v[i - bl] = a[i];
			}
			else siz++, fa[i - bl] = root;
			
			sum = ::add(sum, a[i]);
			mul = ::mul(mul, inv[a[i]]);
		}
	}
	
	inline int find(int x) {
		if (x == -1) return -1;
		while (x != fa[x]) x = fa[x] = fa[fa[x]];
		return x;
	}
	
	inline int get(int x) {
		int p = find(x);
		return (p == -1 ? 0 : v[p]);
	}
	
	inline void _replace(vector<int>& a, int l, int r, int x, int y) {
		for (int i = bl; i <= br; i++) {
			a[i] = get(i - bl);
			e[a[i]] = pii(-1, 0);
		}
		fa.assign(len, -1);
		
		for (int i = l; i <= r; i++)
		    if (a[i] == x) a[i] = y;
		build(a);
	}
	
	inline void _replace(int x, int y) {
		auto & [xroot, xsiz] = e[x];
		auto & [yroot, ysiz] = e[y];
		if (xroot == -1) return;
		
		sum = ::add(sum, ::mul(y - x, xsiz));
		mul = ::mul(mul, ::mul(hfac[x][xsiz], hinv[y][xsiz]));
		ysiz += xsiz;
		
		if (yroot == -1) {
			yroot = xroot;
			v[yroot] = y;
		}
		else fa[xroot] = yroot;
		xroot = -1, xsiz = 0;
	}
	
	inline void replace(vector<int>& a, int l, int r, int x, int y) {
		if (l > br || r < bl || x == y) return;
		if (l <= bl && br <= r) _replace(x, y);
		else _replace(a, max(l, bl), min(r, br), x, y);
	}
	
	inline void _query(int l, int r, int& x, int& y) {
		for (int i = l; i <= r; i++) {
			int t = get(i - bl);
			x = ::add(x, t);
			y = ::mul(y, inv[t]);
		}
	}
	
	inline void _query(int& x, int& y) {
		x = ::add(x, sum);
		y = ::mul(y, mul);
	}
	
	inline void query(int l, int r, int& x, int& y) {
		if (l > br || r < bl) return;
		if (l <= bl && br <= r) _query(x, y);
		else _query(max(l, bl), min(r, br), x, y);
	}
};

struct Query {
	int op, l, r, x, y;
	inline Query() {}
	inline Query(int _op, int _l, int _r, int _x, int _y) 
    : op(_op), l(_l), r(_r), x(_x), y(_y) {}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	const int n = read<int>(), m = read<int>();
	
	vector<int> a(n);
	for (int i = 0; i < n; i++) a[i] = read<int>();
	
	vector<Query> qry(m);
	for (int i = 0, op, l, r, x, y; i < m; i++) {
		op = read<int>(), l = read<int>(), r = read<int>(), l--, r--;
		if (op == 1) x = read<int>(), y = read<int>();
		else x = 0, y = 1;
		qry[i] = Query(op, l, r, x, y);
	}
    
	init();
	Block blk;
	
	auto solve = [&](int bl, int br) {
		blk.init(a, bl, br);
		for (auto & [op, ql, qr, x, y] : qry) {
			if (op == 1) blk.replace(a, ql, qr, x, y);
			else blk.query(ql, qr, x, y);
		}
	};
	
	const int blocks = (n + B - 1) / B;
	for (int i = 0; i < blocks; i++) {
		const int bl = i * B;
		const int br = min(bl + B, n) - 1;
		solve(bl, br);
	}
	
	for (auto & [op, ql, qr, x, y] : qry)
		if (op == 2) {
			write(mul(fac[x], y));
			putchar_unlocked('\n');
		}
	return 0;
}
```
