第一篇 Ynoi 题解！

---

题意很清楚的！不讲了。

离线静态区间询问，考虑莫队。

$1$、$2$ 操作比较容易，直接拿 bitset 维护。具体地，$1$ 操作中维护一个区间数字出现的 bitset，那么只要 `f & (f << x)` 不为空就一定存在两个数差为 $x$。

同理，$2$ 操作维护一个包含所有出现数字 $x$ 的 $V - x$ 的 bitset，只要 `f & (g >> (V - x))` 不为空就一定存在两个数和为 $x$。

$3$ 操作也是简单的，暴力枚举 $x$ 的因数即可，每次是 $\mathcal{O}(\sqrt{V})$ 的，可以接受。

$4$ 操作较为困难，根据套路根号分治一下。如果 $x \gt \sqrt{V}$，这部分依旧是简单的，因为除数一定不会大于 $\sqrt{V}$，故枚举除数即可。

考虑 $x \le \sqrt{V}$ 的情况，我们发现这种情况的优点是 $x$ 种类数较少，可以从莫队中跳出来想问题、枚举 $x \in \left[ 1, \sqrt{V} \right]$。

对于每一个 $x$，遍历序列，同时维护所有数最后一次出现的位置，并拿一个前缀最大值数组维护每个位置 $r$ 需要合法的最大 $l = p_r$，对于每次询问查一下是否有 $L \le p_R$ 即可。

时间复杂度 $\mathcal{O}\left ( \frac{qV^{1.5}}{\omega} \right )$。

:::info[code]

实现方面，加上奇偶优化就不怎么卡常。

```cpp
#include <bits/stdc++.h>
// #define fastio
#define int long long
#define bw(x) (1 << (x))
#define eb emplace_back
#define pii pair<int, int>
#ifdef int
#define inf (0x3f3f3f3f3f3f3f3f)
#define ppc(x) __builtin_popcountll(x)
#else
#define inf (0x3f3f3f3f)
#define ppc(x) __builtin_popcount(x)
#endif
#define F(x, v) for (auto x : (v))
#define ALL(x) (x).begin(), (x).end()
#define L(i, a, b) for (int i = (a), i##END = (b); i <= i##END; ++i)
#define R(i, a, b) for (int i = (a), i##END = (b); i >= i##END; --i)
#define FRE(i, o) freopen(i, "r", stdin), freopen(o, "w", stdout)
#define debug(a) cerr << "\033[32m[DEBUG] " << #a << " = " << (a) << " at line " << __LINE__ << "\033[0m\n"
using namespace std; bool bgmem;
#ifdef fastio
struct IO {
#define ion bw(20)
	char i[ion], o[ion], *icl = i, *icr = i, *oc = o;
	char gc() { return (icl == icr && (icr = (icl = i) + fread(i, 1, ion, stdin), icl == icr)) ? EOF : *icl++; }
	void pc(char c) { if (oc - o == ion) fwrite(o, 1, ion, stdout), oc = o; *oc++ = c; }
	void rd(auto &x) { char c; int f = 1; x = 0; while (c = gc(), c < '0' || c > '9') if (c == '-') f = -1; while ('0' <= c && c <= '9') x = (x << 1) + (x << 3) + (c ^ 48), c = gc(); x *= f; }
	void pr(auto x) { int a[64], p = 0; if (x < 0) x = -x, pc('-'); do a[p++] = x % 10; while (x /= 10); while (p--) pc(a[p] + '0'); }
	IO& operator>>(char &c) { return c = gc(), *this; }
	IO& operator<<(char c) { return pc(c), *this; }
	IO& operator<<(const char *c) { while (*c) pc(*c++); return *this; }
	IO& operator>>(auto &x) { return rd(x), *this; }
	IO& operator<<(auto x) { return pr(x), *this; }
} io;
#define cin io
#define cout io
#endif
template < const int P > class modint { public:
	int x;
	modint(int _ = 0) { x = (_ % P + P) % P; }
	explicit operator int() { return x; }
	friend modint operator+(modint x, modint y) { return x.x + y.x < P ? x.x + y.x : x.x + y.x - P; }
	friend modint operator-(modint x, modint y) { return x.x - y.x < 0 ? x.x - y.x + P : x.x - y.x; }
	friend modint operator*(modint x, modint y) { return modint((__int128)(x.x * y.x)); }
	modint& operator+=(modint x) { return (*this) = (*this) + x; }
	modint& operator-=(modint x) { return (*this) = (*this) - x; }
	modint& operator*=(modint x) { return (*this) = (*this) * x; }
};
inline int cmax(int& x, int c) { return x = max(x, c); }
inline int cmin(int& x, int c) { return x = min(x, c); }
int tes = 1, cas;
namespace _ {
	const int N = 1e5 + 5, lim = 1e5, mit = 300;
	int n, m, bS, bl[N], a[N], cnt[N], pre[N], res[N], tot, oto;
	bool ans[N];
	struct Q {
		int k, l, r, x, id;
		Q() {}
		Q(int k_, int l_, int r_, int x_, int i_) { k = (k_), l = (l_), r = (r_), x = (x_), id = (i_); }
	};
	Q b[N];
	vector<int> tid[N], tl[N], tr[N];
	bitset<N> f, g;
	bool operator<(Q x, Q y) {  // 奇偶优化
		int xl = bl[x.l], xr = bl[x.r];
		int yl = bl[y.l], yr = bl[y.r];
		return (xl != yl) ? (xl < yl) : ((xl & 1) ? (x.r < y.r) : (x.r > y.r));
	}
	void add(int x) { if (++cnt[a[x]] == 1) f[a[x]] = 1, g[lim - a[x]] = 1; }
	void del(int x) { if (--cnt[a[x]] == 0) f[a[x]] = 0, g[lim - a[x]] = 0; }
	void init() {}
	void clear() {}
	void solve() {
		cin >> n >> m; 
		bS = sqrt(n); 
		L(i, 1, n) cin >> a[i], bl[i] = (i - 1) / bS + 1;
		L(i, 1, m) {
			int op, l, r, x;
			cin >> op >> l >> r >> x;
			if (op == 4) {
				if (x == 0) {
					b[++tot] = Q(5, l, r, 0, i);
				} else if (x <= mit) {  // 根号分治
					tid[x].push_back(i);
					tl[x].push_back(l);
					tr[x].push_back(r);
				} else b[++tot] = Q(op, l, r, x, i);
			} else b[++tot] = Q(op, l, r, x, i);
		}
		sort(b + 1, b + tot + 1);
		int l = 1, r = 0;
		L(i, 1, tot) {
			while (l > b[i].l) add(--l);
			while (r < b[i].r) add(++r);
			while (l < b[i].l) del(l++);
			while (r > b[i].r) del(r--);
			if (b[i].k == 1) ans[b[i].id] = ((f & (f << b[i].x)).any());
			else if (b[i].k == 2) ans[b[i].id] = ((f & (g >> (lim - b[i].x))).any());
			else if (b[i].k == 3) {
				bool fl = false;
				for (int d = 1; d * d <= b[i].x; d++) if (b[i].x % d == 0) 
					if (f[d] && f[b[i].x / d]) { fl = true; break; }
				ans[b[i].id] = fl;
			} else if (b[i].k == 4) {
				bool fl = false;
				for (int d = 1; d * b[i].x <= lim; d++) 
					if (f[d] && f[d * b[i].x]) { fl = true; break; }
				ans[b[i].id] = fl;
			} 
			else if (b[i].k == 5) ans[b[i].id] = f[0];
		}
		L(x, 1, mit) {
			memset(pre, 0, sizeof(pre));
			memset(res, 0, sizeof(res));  // 上文 p 数组
			L(i, 1, n) {
				pre[a[i]] = i;
				if (x * a[i] <= lim) cmax(res[i], pre[x * a[i]]);
				if (a[i] % x == 0) cmax(res[i], pre[a[i] / x]);
				res[i] = max(res[i], res[i - 1]);  // 前缀最值
			}
			L(i, 0, (int)tid[x].size() - 1) ans[tid[x][i]] = (res[tr[x][i]] >= tl[x][i]);
		}
		L(i, 1, m) cout << (ans[i] ? "yuno" : "yumi") << "\n";  
	}
} bool edmem; signed main() {
	// FRE("", "");
	// freopen("err.txt", "w", stderr);
#ifndef fastio
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cout << fixed << setprecision(6);
#endif
	// cin >> tes;
	_::init(); while (++cas <= tes) { _::clear(), _::solve(); }
#ifdef fastio
	fwrite(io.o, 1, io.oc - io.o, stdout);
#endif
	cerr << "time  : " << (double)clock() / CLOCKS_PER_SEC * 1000 << "ms\n";
	cerr << "memory: " << fabs(&edmem - &bgmem) / 1024 / 1024 << "mb\n";
	return 0;
}
// I will never love you again. =(
```

:::
