## Solution

设满足 $p$ 构建的图中 $\{1,2,\cdots,x\}$ 的点组成的导出子图联通的点 $x$ 组成的集合为 $A_p$，则 $\sum_{T\subseteq S}\sum_{p\in P}f_T(p)=\sum_{p\in P}f_{\varnothing}(p)2^{\lvert S\cap A_p\rvert}$。

我们希望存在一种方法求出所有导出子图联通的前缀。

引理：联通块包含的点是一个区间。

:::info[证明]
考虑连的边的两个点 $x,y$，设 $x<y$，有 $p_x>p_y$

对于所有 $z\in(x,y)$：
- 若 $p_x>p_z$，此时 $(x,z)$ 存在边。
- 否则 $p_x<p_z$，又 $p_y<p_x$，故 $p_z>p_y$，此时 $(y,z)$ 存在边。

故对于所有连的边的点 $x,y$，$[x,y]$ 内的点属于同一个联通块。因此联通块是区间。
:::

定义 $i$ 在 $[l,r]$ 中的排名为 $1+\sum_{j=l}^r[p_j<p_i]$，设 $q_i$ 为 $i$ 在 $[1,i)$ 中的排名。设 $b_i$ 为只考虑 $[1,i]$ 的点，$1$ 所在的联通块中 $p_x$ 最大的 $x$ 在 $[1,i]$ 中的排名。

如果已知 $b_{i-1}$ 与 $q_i$，分类讨论得到 $b_i$：
- 若 $q_i\le b_{i-1}$，则 $p_i<p_x$，此时 $[1,i]$ 整个联通，$b_i=i$。
- 否则 $b_i=b_{i-1}$。

$[1,i]$ 联通的充要条件为 $b_i=i$，故 $A_p=\{i\mid b_i=i\}$。因此，设 $f_{i,j}$ 表示确定了 $q_1,q_2\cdots,q_i$，$b_i=j$ 的所有排列 $p$ 的 $2^{\lvert S\cap A_p\cap\{1,2,\cdots,i\}\rvert}\prod_{x<y\le i\land p_x>p_y}a_y$ 之和。转移枚举 $q_i$，可以算出 $i$ 有多少连向前面的边。

注意到 $f_{i,j}$ 只会转移到 $f_{i+1,i+1}$ 和 $f_{i+1,j}$，容易使用等比数列求和优化到 $\mathcal O(n^2)$。

:::info[std]
```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
using namespace std;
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
namespace Milkcat {
	using namespace math;
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 5005, mod = 998244353;
	typedef mint<mod> MI;
	LL n, a[N]; char b[N]; MI rs, iv[N], pw[N][N], f[N][N];
	MI calc(int x, int y) {
		if (a[x] == 1) return y + 1;
		return (pw[x][y + 1] - 1) * iv[x];
	}
	int main() {
		cin >> n, rs = 0;
		REP(i, 1, n) {
			cin >> a[i], pw[i][0] = 1;
			REP(j, 1, i) pw[i][j] = pw[i][j - 1] * a[i];
			iv[i] = (a[i] == 1 ? 0 : (MI)1 / (a[i] - 1));
		}
		REP(i, 1, n) cin >> b[i];
		REP(i, 1, n) fill_n(f[i], i + 1, 0);
		f[1][1] = 1;
		REP(i, 1, n) REP(j, 0, i) {
			if (b[i] == '1' && j == i) f[i][j] *= 2;
			MI x = calc(i + 1, i - j), y = calc(i + 1, i);
			f[i + 1][i + 1] += f[i][j] * (y - x);
			f[i + 1][j] += f[i][j] * x;
		}
		REP(i, 1, n) rs += f[n][i];
		cout << rs << '\n';
		return 0;
	}
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	int T = 1; cin >> T;
	while (T --) Milkcat::main();
	return 0;
}
```
:::
