## Solution

怎么全是 trie？？来一个不用 trie 的做法。

枚举 LCA，那么就需要求 $\sum_{y\in\text{subtree}(x)}f(y+d_x)$，以及为了容斥掉同一儿子的方案，还需要求 $\sum_{y\in\text{subtree}(x)}f(y+d_x-1)$，两者求法相同，考虑前者。

在 DFS 树的过程中维护祖先序列 $a_1,a_2,\cdots,a_k$ 和每个点的答案 $b_1,b_2,\cdots,b_k$，那么相当于支持：
- 在末尾加入一个数；
- 给定 $d$，$\forall i\in[1,k]$，$b_i\gets b_i+f(i+d)$；
- 求出 $b_k$ 的值并弹出第 $k$ 个点。

考虑倍增，维护标记 $s_{i,j}$ 表示 $\forall x\in[0,2^i)$，$b_{j+x}\gets b_{j+x}+s_{i,j}\cdot f(x)$。修改时类似线段树将 $[d,k+d]$ 这段区间拆分为若干 $[p\cdot 2^q,(p+1)\cdot 2^q)$ 的区间打标记；弹出时包含最后一个数的标记只有 $\log V$ 个，将这些标记下传即可。

复杂度 $\mathcal O(Tn\log V)$。

:::info[code]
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
#define memc(x, y) memcpy((x), (y), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
using namespace std;
namespace math { ... }
namespace Milkcat {
	using namespace math::Z;
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5;
	int n, q, mod, x, y; MI c[N][2], d[N]; LL rs;
	vector<int> G[N];
	struct ds {
		int t; MI s[22][N];
		void ins() { s[0][t ++] = 0; }
		void upd(int b, int x, int p, MI w) {
			if (p <= x && x + (1 << b) <= p + t) { s[b][x - p] += w; return; }
			int y = x + (1 << (b - 1));
			if (p < y) upd(b - 1, x, p, w * c[b - 1][0]);
			if (p + t > y) upd(b - 1, y, p, w * c[b - 1][1]);
		}
		MI pop() {
			DEP(i, 21, 1) {
				int x = t - (1 << i);
				s[i - 1][x] += s[i][x] * c[i - 1][0];
				s[i - 1][x + (1 << (i - 1))] += s[i][x] * c[i - 1][1];
				s[i][x] = 0;
			}
			return s[0][-- t];
		}
		void mdf(int p) { upd(21, 0, p, 1); }
		void clr() { while (t > 0) pop(); }
	} A, B;
	void dfs1(int x, int fa) {
		A.ins(), B.ins(), A.mdf(x), B.mdf(x);
		for (int y : G[x])
			if (y != fa) dfs1(y, x);
		d[x] += A.pop() - (fa ? B.pop() : 0);
	}
	void dfs2(int x, int fa) {
		for (int y : G[x])
			if (y != fa) d[y] += d[x], dfs2(y, x);
	}
	int main() {
		cin >> n;
		REP(i, 2, n) cin >> x >> y, G[x].pb(y), G[y].pb(x);
		cin >> q;
		REP(te, 1, q) {
			cin >> x >> mod, MI::setmod(mod);
			REP(i, 0, 20) cin >> c[i][0];
			REP(i, 0, 20) cin >> c[i][1];
			A.t = 1, dfs1(x, 0), dfs2(x, 0), rs = 0;
			REP(i, 1, n) rs ^= 1LL * d[i].val() * i, d[i] = 0;
			cout << rs << '\n', A.clr(), B.clr();
		}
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
