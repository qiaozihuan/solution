别样的拆贡献大战。

## Solution

思考一下链怎么做，发现相当于每次将连续段长度 $+1$，可以拆贡献解决。类推做法，考虑拆贡献。

树和链的区别就是链是每次加一个点，而树是每次合并两个点集。求解 $u$ 的子树时，维护一个点集 $S$，初始为 $\{u\}$，依次将这个 $S$ 与 $u$ 儿子 $v$ 的子树点集合并。

对于给 $u$ 子树内的点染色的一种方案，设 $P,Q,x$ 分别为 $S$ 内和 $u$ 颜色相同的联通块大小平方和、另一种颜色的联通块大小平方和、$u$ 所在联通块的大小；类似定义 $P',Q',x'$ 表示 $y$ 的对应量。

考虑给新点集内的点染色，$u,v$ 颜色相同的所有方案，新点集的答案之和：
$$
\begin{aligned}
&\sum_{(P,Q,x)}\sum_{(P',Q',x')}(P+P'+(x+x')^2-x^2-x'^2)(Q+Q')\\
=&\sum_{(P,Q,x)}\sum_{(P',Q',x')}(PQ+P'Q+2xx'Q+PQ'+P'Q'+2xx'Q')
\end{aligned}
$$

可以发现维护 $\sum PQ,\sum P,\sum Q,\sum x,\sum xQ,\sum 1$ 即可维护。

对于 $u,v$ 颜色不同的方案，同样推一个式子：
$$
\begin{aligned}
&\sum_{(P,Q,x)}\sum_{(P',Q',x')}(P+P')(Q+Q')\\
=&\sum_{(P,Q,x)}\sum_{(P',Q',x')}(PQ+P'Q+PQ'+P'Q')
\end{aligned}
$$

用这六个量仍然可以维护。

因此，直接设 $f_u,g_u$ 为 $u$ 染成红色 / 蓝色时的 $(\sum PQ,\sum P,\sum Q,\sum x,\sum xQ,\sum 1)$，利用上面的式子转移即可。复杂度线性。

注意直接 DFS 会 MLE 一个点，要跑出 DFS 序之后跑。这里放一个直接 DFS 的代码。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define CUP(i, l, r) for (int i = (l); i < (r); ++ i)
#define CDW(i, r, l) for (int i = (r) - 1; i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
using namespace std;
namespace math { ... }
namespace Milkcat {
	using namespace math;
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 2e6 + 5, mod = 998244353;
	typedef mint<mod> MI;
	struct info {
		MI PQ, P, Q, x, xQ, c;
		friend info operator + (info x, info y) {
			return {x.PQ + y.PQ, x.P + y.P, x.Q + y.Q, x.x + y.x, x.xQ + y.xQ, x.c + y.c};
		}
		friend info mrg(info x, info y) {
			return {
				x.PQ * y.c + y.PQ * x.c + x.P * y.Q + x.Q * y.P + (x.x * y.xQ + x.xQ * y.x) * 2,
				x.P * y.c + y.P * x.c + x.x * y.x * 2,
				x.Q * y.c + y.Q * x.c,
				x.x * y.c + y.x * x.c,
				x.xQ * y.c + y.xQ * x.c + x.Q * y.x + x.x * y.Q,
				x.c * y.c
			};
		}
		friend info add(info x, info y) {
			return {
				x.PQ * y.c + y.PQ * x.c + x.P * y.P + x.Q * y.Q,
				x.P * y.c + y.Q * x.c,
				x.Q * y.c + y.P * x.c,
				x.x * y.c,
				x.xQ * y.c + x.x * y.P,
				x.c * y.c
			};
		}
	} f[N], g[N];
	int n, x, y; char c[N];
	vector<int> G[N];
	void dfs(int x, int fa) {
		for (int y : G[x])
			if (y != fa) dfs(y, x);
		if (c[x] != 'b') {
			f[x] = {0, 1, 0, 1, 0, 1};
			for (int y : G[x]) {
				if (y == fa) continue;
				if (c[y] == 'r') f[x] = mrg(f[x], f[y]);
				if (c[y] == 'b') f[x] = add(f[x], g[y]);
				if (c[y] == 'w') f[x] = mrg(f[x], f[y]) + add(f[x], g[y]);
			}
		}
		if (c[x] != 'r') {
			g[x] = {0, 1, 0, 1, 0, 1};
			for (int y : G[x]) {
				if (y == fa) continue;
				if (c[y] == 'b') g[x] = mrg(g[x], g[y]);
				if (c[y] == 'r') g[x] = add(g[x], f[y]);
				if (c[y] == 'w') g[x] = mrg(g[x], g[y]) + add(g[x], f[y]);
			}
		}
	}
	int main() {
		cin >> n;
		REP(i, 2, n) cin >> x >> y, G[x].pb(y), G[y].pb(x);
		REP(i, 1, n) cin >> c[i];
		dfs(1, 0);
		cout << f[1].PQ + g[1].PQ << '\n';
		return 0;
	}
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
:::
:::info[代码中的 math]
```cpp
namespace math {
	typedef long long LL;
	template <class T> T qpow(T a, LL b) { if (!b) return {1}; T rs = a; b --; for (; b; b >>= 1, a = a * a) if (b & 1) rs = rs * a; return rs; }
	LL mul(LL a, LL b, LL p) { LL rs = a * b - LL(1.L * a * b / p) * p; rs %= p; if (rs < 0) rs += p; return rs; }
	template <unsigned P = 0> struct mint {
		unsigned v; static unsigned mod; mint() = default;
		template <class T> mint(T x) { x %= (int)getmod(), v = x < 0 ? x + getmod() : x; }
		constexpr static unsigned getmod() { if (P > 0) return P; else return mod; }
		static void setmod(unsigned m) { mod = m; }
		mint operator + () const { return *this; }
		mint operator - () const { return mint(0) - *this; }
		mint inv() const { return assert(v), qpow(*this, getmod() - 2); }
		int val() const { return v; }
		mint &operator += (const mint &q) { if (v += q.v, v >= getmod()) v -= getmod(); return *this; }
		mint &operator -= (const mint &q) { if (v -= q.v, v >= getmod()) v += getmod(); return *this; }
		mint &operator *= (const mint &q) { v = 1ull * v * q.v % getmod(); return *this; }
		mint &operator /= (const mint &q) { return *this *= q.inv(); }
		friend mint operator + (mint p, const mint &q) { return p += q; }
		friend mint operator - (mint p, const mint &q) { return p -= q; }
		friend mint operator * (mint p, const mint &q) { return p *= q; }
		friend mint operator / (mint p, const mint &q) { return p /= q; }
		friend bool operator == (const mint &p, const mint &q) { return p.v == q.v; }
		friend bool operator != (const mint &p, const mint &q) { return p.v != q.v; }
		friend bool operator < (const mint &p, const mint &q) { return p.v < q.v; }
		friend bool operator > (const mint &p, const mint &q) { return p.v > q.v; }
		friend bool operator <= (const mint &p, const mint &q) { return p.v <= q.v; }
		friend bool operator >= (const mint &p, const mint &q) { return p.v >= q.v; }
		friend istream &operator >> (istream &is, mint &a) { LL x; is >> x, a = x; return is; }
		friend ostream &operator << (ostream &os, const mint &a) { os << a.v; return os; }
	};
	template <> unsigned mint<0>::mod = 998244353;
}
```
:::
