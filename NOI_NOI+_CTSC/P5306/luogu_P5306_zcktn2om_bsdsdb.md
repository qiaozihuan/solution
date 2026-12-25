题意：有一棵带点权和边权的树。现在你想从节点 $u$ 走到节点 $v$，你每走到一个节点（包括 $u$）手里的钱都会多出对应的点权块，但是每条边都会收你边权块过路费。问有多少对点 $(u,v)$ 使得你在一开始没钱（拿 $u$ 的钱之前没钱，$u$ 的钱可以拿）的情况下走到 $v$。

解：路径问题，所以可以考虑设 $r$ 为根，只处理经过 $r$ 的，剩下的点分治。对于经过 $r$ 的 $(u,v)$，可以分为两部分：从 $u$ 开始走到 $r$；如果走到了，拿着剩下的钱从 $r$ 走到 $v$。由此我们可以设四个数组 $\mathrm{Uc},\mathrm{Ur},\mathrm{Dc},\mathrm{Dr}$，分别表示：从 $x$ 走到 $r$ 最少需要多少启动资金（可能为负，为正表示走不到）；从 $x$ 走到 $r$ 能剩下多少块钱（不拿 $r$ 的钱）；从 $r$ 走到 $x$ 所需启动资金和剩下的钱（拿 $r$ 不拿 $v$）。**本人踩过的坑：并不总是 $\mathrm{Uc}_x=-\mathrm{Ur}_x$**。设 $p$ 为 $x$ 的父亲，$w$ 为边 $(p,x)$ 的权值，$a_x$ 为 $x$ 的权值，那么这四个数组可以如下递推：

$$
\mathrm{Uc}_x=\max(w-a_x,\mathrm{Uc}_p+w-a_x)\\
\mathrm{Ur}_x=a_x-w+\mathrm{Ur}_p\\
\mathrm{Dc}_x=
\begin{aligned}\begin{cases}
w-a_p,\quad&p=r\\
\max(\mathrm{Dc}_p,w-a_p-\mathrm{Dr}_p),\quad&\text{otherwise}
\end{cases}\end{aligned}\\
\mathrm{Dr}_x=\mathrm{Dr}_p+a_p-w\\
\mathrm{Uc}_r=\mathrm{Ur}_r=\mathrm{Dc}_r=\mathrm{Dr}_r=0
$$

有了这四个数组之后，$u$ 能走到 $v$ 就当且仅当 $\mathrm{Uc}_u\le0\land\mathrm{Ur}_u\ge\mathrm{Dc}_v$。

法一：开一个线段树，每个子树两轮dfs，第一轮对每个 $u$ 将答案加上 $[\mathrm{Dc}_v,+\infty]$ 上的区间和；第二轮当 $\mathrm{Uc_u}\le0$ 的时候将线段树的 $\mathrm{Ur}_u$ 位置加上 $1$。**本人踩过的坑：这样子统计出来的 $(u,v)$ 对只有 $u$ 的所处子树比 $v$ 靠前的情况，想要统计所有答案应该倒着再扫一遍**。时间复杂度 $\Omicron(n\log n\log nV)=\Omicron(n\log n\log V)$。

法二：对两个可重集 $S,T$ 设函数 $f(S,T)\coloneqq\sum_{i\in S}\sum_{j\in T}[i\ge j]$，那么他是可以双指针 $\Omicron(|S|\log|S|+|T|\log|T|)$ 计算的（要排序）。但是我们不能直接将所有的 $\mathrm{Ur}_x(\mathrm{Uc}_x\le0)$ 和 $\mathrm{Dc}_x$ 拉在一起计算，因为这样可能会将来自同一子树的两个节点也算进答案中。所以我们还要将每个子树内部的 $\mathrm{Ur}$ 和 $\mathrm{Dc}$ 求一遍 $f$，把它从答案中减去。注意还要从答案中减掉由 $(r,r)$ 贡献的 $1$。在 $r$ 为根的树上单次统计的复杂度为 $\Omicron(n\log n)$，总复杂度也就是 $\Omicron(n\log^2n)$。

```cpp
#include <bits/stdc++.h>
//#define CODEFORCES
#ifdef CODEFORCES 
#pragma GCC optimize(1,2,3,"Ofast","inline","unroll-loops")
#endif
bool memtest1;
using namespace std; 
namespace heead {
	// types
	using i32 = int32_t;
	using i64 = int64_t;
	using i128 = __int128;
	using u32 = unsigned int;
	using u64 = unsigned long long;
	using f32 = float;
	using f64 = double;
	using f128 = __float128;
	using ll = i64;
	using ull = u64;
	using ldb = long double;
	#define umap unordered_map
	#define uset unordered_set
	#define prque priority_queue
	#define pi32 pair<i32, i32>
	#define pi64 pair<i64, i64>
	#define pll pair<ll, ll>
	// functions
	#define emp emplace
	#define empb emplace_back
	#define empf emplace_front
	#define mkp make_pair
//	mt19937_64 rd(chrono::high_resolution_clock().now().time_since_epoch().count());
	mt19937_64 rd(1);
	ldb randreal() {
		return ldb(rd()) / (1ll << 32) / (1ll << 32);
	}
	bool dice(ldb x) {
		return randreal() <= x;
	}
	// constants
	#define csep constexpr
	csep i64 inf = 0x3f3f3f3f3f3f3f3fll;
	csep f64 eps = 1e-8;
	csep f64 PI = 3.14159265358979323846264338327950288419716939937510582097;
	// non-std type io
	istream& operator>>(istream& in, i128& x) {
		string input;
		in >> input;
		x = 0;
		for (char c : input) {
			if (c == '-') {
				continue;
			}
			x = (x << 3) + (x << 1) + (c & 15);
		}
		if (input[0] == '-') {
			x *= -1;
		}
		return in;
	}
	ostream& operator<<(ostream& out, i128 x) {
		stack<char> output;
		if (x < 0) {
			out << '-';
			x *= -1;
		}
		if (!x) {
			out << '0';
			return out;
		}
		while (x) {
			output.emp((x % 10) | 48);
			x /= 10;
		}
		while (!output.empty()) {
			out << output.top();
			output.pop();
		}
		return out;
	}
	istream& operator>>(istream& in, f128& x) {
		string input;
		in >> input;
		f128 mul = 1;
		i64 id = (input.find('.') == string::npos ? input.length() : input.find('.')) - (input[0] == '-') - 1;
		for (ll i = 1; i <= id; ++i) {
			mul *= 10;
		}
		x = 0;
		for (char c : input) {
			if (c == '.' || c == '-') {
				continue;
			}
			x += mul * (c & 15);
			mul /= 10;
		}
		if (input[0] == '-') {
			x *= -1;
		}
		return in;
	}
	csep i64 F128ACC = 12;
	ostream& operator<<(ostream& out, f128 x) {
		// negative case
		if (x < 0) {
			out << '-';
			x *= -1;
		}
		// integer part
		out << i128(x);
		x -= i128(x);
		// fractional part
		for (ll i = 1; i <= F128ACC; ++i) {
			x *= 10;
		}
		if (!x) {
			return out;
		}
		out << '.';
		// prefix 0
		i128 y = x;
		i128 _y = y;
		for (ll i = 1; i <= F128ACC; ++i) {
			if (!_y) {
				out << '0';
			}
			_y /= 10;
		}
		// suffix 0
		while (y && y % 10 == 0) {
			y /= 10;
		}
		// out
		out << i128(y);
		return out;
	}
}
using namespace heead;

//#define DEBUG
#define DEBUG_USAGE

// 1. build centroid tree
// 2. for all centroid node x:
//   1. calculate U, D with x rooted
//   2. path (a,b) is legal iff -U_a\ge0 and rest_a\ge D_b

csep ll MAXN = 1e5 + 5, V = 1e14 + 5;
ll n, a[MAXN], ans;
vector<pll> e[MAXN];

// centroid tree part
vector<ll> ct[MAXN];
ll ctroot;
namespace centree {
	ll sz[MAXN], mxs[MAXN];
	bool vis[MAXN];
	#define cli if (i.first == pr || vis[i.first]) continue
	void clear(ll x, ll pr) {
		sz[x] = mxs[x] = 0, mxs[0] = inf;
		for (auto i : e[x]) {
			cli;
			clear(i.first, x);
		}
	}
	void setsz(ll x, ll pr) {
		sz[x] = 1;
		for (auto i : e[x]) {
			cli;
			setsz(i.first, x);
			sz[x] += sz[i.first];
		}
	}
	void fndcen(ll x, ll pr, ll crt, ll& ret) {
		mxs[x] = 0;
		for (auto i : e[x]) {
			cli;
			fndcen(i.first, x, crt, ret);
			mxs[x] = max(mxs[x], sz[i.first]);
		}
		mxs[x] = max(mxs[x], sz[crt] - sz[x]);
		if (mxs[x] < mxs[ret]) {
			ret = x;
		}
	}
	void bdct(ll x, ll pr) {
		ll cen = 0;
		clear(x, pr), setsz(x, pr), fndcen(x, pr, x, cen);
		if (pr) {
			ct[pr].empb(cen);
		} else {
			ctroot = cen;
		}
		vis[cen] = 1;
		for (auto i : e[cen]) {
			cli;
			bdct(i.first, cen);
		}
	}
	#undef cli
}

// dp part
namespace tdv {
	ll U[MAXN], D[MAXN], Ure[MAXN], Dre[MAXN];
	bool vis[MAXN];
	#define cli if (i.first == pr || vis[i.first]) continue
	void clear(ll x, ll pr) {
		U[x] = D[x] = Ure[x] = Dre[x] =  0;
		for (pll i : e[x]) {
			cli;
			clear(i.first, x);
		}
	}
	void dp(ll x, ll pr, ll v, ll sp, vector<ll> &retU, vector<ll> &retD) {
		U[x] = max(v - a[x], U[pr] + v - a[x]);
		Ure[x] = a[x] - v + Ure[pr];
		Dre[x] = Dre[pr] + a[pr] - v;
		if (pr == sp) {
			D[x] = v - a[pr];
		} else {
			D[x] = max(D[pr], v - a[pr] - Dre[pr]);
		}
		if (U[x] <= 0) {
			retU.empb(Ure[x]);
		}
		retD.empb(D[x]);
		for (pll i : e[x]) {
			cli;
			dp(i.first, x, i.second, sp, retU, retD);
		}
	}
	ll doublepointer(vector<ll> &u, vector<ll> &d) {
		// (a,b):u_a\ge d_b
		ll ret = 0;
		sort(u.begin(), u.end());
		sort(d.begin(), d.end());
		ll p1 = 0, p2 = -1;
		while (p1 < u.size()) {
			while (p2 + 1 < d.size() && d.at(p2 + 1) <= u.at(p1)) {
				++p2;
			}
			ret += p2 + 1;
			++p1;
		}
		return ret;
	}
	void calans(ll x, ll pr) {
		clear(x, 0);
		vector<ll> urev, dv;
		for (auto i : e[x]) {
			cli;
			vector<ll> cu, cd;
			dp(i.first, x, i.second, x, cu, cd);
			ans -= doublepointer(cu, cd);
			urev.insert(urev.end(), cu.begin(), cu.end());
			dv.insert(dv.end(), cd.begin(), cd.end());
		}
		urev.empb(0), dv.empb(0);
		ans += doublepointer(urev, dv) - 1;
		clear(x, 0); 
		vis[x] = 1;
		for (ll i : ct[x]) {
			calans(i, x);
		}
	}
}

void precalc();
void init();
int mian(); 

bool memtest2;
#define OFFSYNC
//#define MULTITEST
int main() {
	auto st = clock();
//	freopen("in.txt", "r", stdin);
//	freopen("out.txt", "w", stdout);
//	freopen("err.txt", "w", stderr);
	#ifdef OFFSYNC
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	#endif
	precalc();
	#ifdef MULTITEST
	i32 T;
	cin >> T;
	while (T--) {
		#ifdef DEBUG
		cerr << "-------------------------------\n";
		#endif
		init();
		mian();
	}
	#else
	mian();
	#endif
	auto ed = clock();
	#ifdef DEBUG_USAGE
	cerr << "memory usage: " << abs(&memtest2 - &memtest1) << " Bytes\n";
	cerr << "time usage: " << f64(ed - st) / CLOCKS_PER_SEC * 1000 << " ms\n";
	#endif
	return 0;
}

void precalc() {}
void init() {}
int mian() {
	cin >> n;
	for (ll i = 1; i <= n; ++i) {
		cin >> a[i];
	}
	for (ll i = 1, u, v, w; i < n; ++i) {
		cin >> u >> v >> w;
		e[u].empb(v, w);
		e[v].empb(u, w);
	}
	centree::bdct(1, 0);
	tdv::calans(ctroot, 0);
	cout << ans << endl;
	return 0;
}
```
