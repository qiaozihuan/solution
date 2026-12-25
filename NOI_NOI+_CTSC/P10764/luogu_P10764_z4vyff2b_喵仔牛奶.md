tag：数数，线段树

每一步都不难，如果积累了较多经验可以顺畅地做出来。

# Solution

记 $p_i,s_i$ 分别表示 $[1,i],[i,n]$ 的 $h_i$ 的最大值。可以发现位置 $i$ 的积水量 $H_i=\min(p_i,s_i)-h_i$。

$\min$ 里面套个最大值非常麻烦，我们把 $\min$ 拆掉：
$$
\begin{aligned}
H_i&=\min(p_i,s_i)-h_i\\
&=p_i+s_i-\max(p_i,s_i)-h_i\\
&=p_i+s_i-p_n-h_i
\end{aligned}
$$

我们对每个部分分开算。

先考虑 $h_i$ 的和，答案显然为 $2^{n-1}\sum_{i=1}^{n}(a_i+b_i)$。

接着考虑 $p_i$ 的贡献和。因为数可能相同，我们先规定有多个相同的前缀最大值只把最前面的当作前缀最大值。每个位置对贡献它的前缀最大值，我们枚举贡献的位置 $j$ 与它的前缀最大值的位置 $i$，再枚举取了 $a_i$ 还是 $b_i$（记取了 $h_i$），计算有多少种方案使得 $j$ 贡献了 $h_i$。

对于 $k<i$，需要保证 $h_k<h_i$，方案数为 $\prod_{k=1}^{i-1}([a_k<h_i]+[b_k<h_i])$。对于 $i<k\le j$，需要保证 $h_k\le h_i$，方案数为 $\prod_{k=i+1}^{j}([a_k\le h_i]+[b_k\le h_i])$。对于 $k>j$，可以随便选，方案数为 $2^{n-j}$。故 $(i,j,h_i)$ 的总贡献为：
$$h_i\times 2^{n-j}\times\left(\prod_{k=1}^{i-1}[a_k<h_i]+[b_k<h_i]\right)\times\left(\prod_{k=i+1}^{j}[a_k\le h_i]+[b_k\le h_i]\right)$$

$s_i$ 的贡献就是翻转序列后 $p_i$ 的贡献。$p_n$ 的贡献只需要枚举 $p_n$ 的位置与值，计算方法类似。这样我们就得到了 $\mathcal{O}(n^2)$ 做法。

```cpp
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
... // modint
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5, mod = 1e9 + 7;
	typedef Math::Mint<mod> MI;
	int n, a[N], b[N]; MI rs, pw[N];
	void solve(int n, int* a, int* b) {
		REP(i, 1, n) for (int x : {a[i], b[i]}) {
			MI coe = 1;
			REP(j, 1, i - 1) coe *= (a[j] < x) + (b[j] < x);
			rs += coe * pw[n - i] * x; // 特判 i=j
			REP(j, i + 1, n) {
				coe *= (a[j] <= x) + (b[j] <= x);
				rs += coe * x * pw[n - j];
			}
		}
	}
	int main() {
		cin >> n, pw[0] = 1;
		REP(i, 1, n) cin >> a[i];
		REP(i, 1, n) cin >> b[i];
		REP(i, 1, n) pw[i] = pw[i - 1] * 2;
		REP(i, 1, n)
			rs -= pw[n - 1] * (a[i] + b[i]);
		REP(i, 1, n) for (int x : {a[i], b[i]}) {
			MI coe = 1;
			REP(j, 1, n) {
				if (j < i) coe *= (a[j] < x) + (b[j] < x);
				if (j > i) coe *= (a[j] <= x) + (b[j] <= x);
			}
			rs -= coe * x * n;
		} // 计算 p[n] 的贡献
		solve(n, a, b);
		reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + n);
		solve(n, a, b);
		cout << rs << '\n';
		return 0; 
	}
}
```

考虑优化。先来优化 `solve` 部分。仍然枚举 $i,h_i$，你发现枚举 $j$ 的过程相当于要计算两个值：
$$\prod_{k=1}^{i-1}([a_k<h_i]+[b_k<h_i])$$
$$\sum_{j=i+1}^{n}2^{n-j}\prod_{k=i+1}^{j}([a_k\le h_i]+[b_k\le h_i])$$

我们它看作两次询问，给出 $i,x$，计算上面的值。我们求第一个值时将 $h_i$ 减一，将 $<$ 变为 $\le$。

令 $w(i,x)=[a_i\le x]+[b_i\le x]$。这个形式相当于给出 $l,r,x$，求：
$$\prod_{i=l}^{r}w(i,x)$$
$$\sum_{i=l}^{r}v_i\prod_{j=l}^{i}w(i,x)$$

因为有 $[a_k\le h_i]$ 这样的东西，我们记录下所有询问，然后按 $x$ 从小到大排序，每次将所有变化的 $w(i,x)$ 修改。可以发现一个数最多变两次。

接着问题就变成单点修改，区间求乘积，区间求前缀积乘权值之和，用线段树维护即可。

至于求 $p_n$，在它的式子也是这个形式，在计算 $p_i$ 贡献时一并求即可。

总复杂度 $\mathcal{O}(n\log n)$。

# Code

```cpp
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
... // modint
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 3e5 + 5, mod = 1e9 + 7;
	typedef Math::Mint<mod> MI;
	int n, a[N], b[N]; MI rs, pw[N], s[N << 4];
	namespace SGT {
		struct info {
			int x; MI d, s; // x 表示下标，d 表示乘积，s 表示前缀积乘权值之和
			void set(int t, int v) { x = t, d = v, s = pw[n - t] * v; }
		} s[N << 2];
		info merge(const info& x, const info& y) { 
			return {x.x, x.d * y.d, x.s + y.s * x.d};
		}
		void upd(int p, int l, int r, int t, int x) {
			if (l == r) { s[p].set(l, x); return; }
			int mid = (l + r) >> 1;
			if (t <= mid) upd(p << 1, l, mid, t, x);
			if (t > mid) upd(p << 1 | 1, mid + 1, r, t, x);
			s[p] = merge(s[p << 1], s[p << 1 | 1]);
		}
		info ask(int p, int l, int r, int nl, int nr) {
			if (nl <= l && r <= nr) return s[p];
			int mid = (l + r) >> 1;
			if (nl <= mid && nr > mid)
				return merge(ask(p << 1, l, mid, nl, nr), ask(p << 1 | 1, mid + 1, r, nl, nr));
			if (nl <= mid) return ask(p << 1, l, mid, nl, nr);
			if (nr > mid) return ask(p << 1 | 1, mid + 1, r, nl, nr);
		}
		void build(int p, int l, int r) {
			if (l == r) return s[p].set(l, 0);
			int mid = (l + r) >> 1;
			build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r);
			s[p] = merge(s[p << 1], s[p << 1 | 1]);
		}
	}
	struct Q {
		int x, l, r, t, id;
		Q(int _0, int _1, int _2, int _3, int _4) : x(_0), l(_1), r(_2), t(_3), id(_4) {}
		bool operator < (const Q& v) { return x < v.x; }
	};
	vector<tuple<int, int, int>> w;
	void solve(int n, int* a, int* b, int chk) {
		vector<Q> qry; int ct = 0;
		REP(i, 1, n) for (int x : {a[i], b[i]}) {
			qry.pb(x - 1, 1, i - 1, 1, ++ ct);
			qry.pb(x, i + 1, n, 2, ++ ct);
			if (chk) {
				qry.pb(x - 1, 1, i - 1, 1, ++ ct);
				qry.pb(x, i + 1, n, 1, ++ ct);
			} // chk=1 表示顺便求 p[n] 的贡献
		}
		int p = 0;
		SGT::build(1, 1, n), sort(ALL(qry)), ct = 0;
		for (auto t : qry) {
			while (p < SZ(w) && t.x >= get<0>(w[p])) {
				auto [x, y, z] = w[p ++];
				SGT::upd(1, 1, n, y, z);
			} // 改变点权
			if (t.l <= t.r) {
				auto x = SGT::ask(1, 1, n, t.l, t.r);
				s[t.id] = (t.t == 1 ? x.d : x.s);
			} else s[t.id] = (t.t == 1 ? 1 : 0);
		}
		REP(i, 1, n) for (int x : {a[i], b[i]}) {
			auto p = s[++ ct];
			auto q = s[++ ct];
			rs += p * (pw[n - i] + q) * x;
			if (chk) {
				p = s[++ ct], q = s[++ ct];
				rs -= p * q * x * n;
			}
		}
	}
	int main() {
		cin >> n, pw[0] = 1;
		REP(i, 1, n) cin >> a[i];
		REP(i, 1, n) cin >> b[i];
		REP(i, 1, n) pw[i] = pw[i - 1] * 2;
		REP(i, 1, n)
			rs -= pw[n - 1] * (a[i] + b[i]);
		REP(i, 1, n) {
			w.pb(min(a[i], b[i]), i, 1);
			w.pb(max(a[i], b[i]), i, 2);
		}
		sort(ALL(w)), solve(n, a, b, 1);
		reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + n);
		for (auto &[x, y, z] : w) y = n - y + 1;
		solve(n, a, b, 0);
		cout << rs << '\n';
		return 0; 
	}
}
```
