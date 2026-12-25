模拟赛遇到了，场上只写了三次方做法，没发现换根有点不太像人。

回到题目，由于限制每次操作的颜色相差为 $1$，可以发现最终的合并方案一定可以描述成这样：存在某一个 $1 \leq k \leq n$，对于 $1 \cdots k$ 正序合并颜色（即依次进行颜色为 $(1, 2), (2, 3), \cdots, (k - 1, k)$ 的合并），对于 $k + 1 \cdots n$ 逆序合并。我们发现同一种填颜色方案可能存在**多个**不同的 $k$，我们不妨钦定**合法**的方案为**最大**的 $k$，此时每一种合法填颜色方案与合法的合并方案构成双射，这样就可以枚举 $k$ 计数了。

考虑合并操作的本质，发现其等价于每次**合并**两个相邻颜色的点，于是我们发现 $1 \cdots k, k + 1 \cdots n$ 将原树划分成**两个连通块**（也就是断掉树上的一条边）且需保证块内点可合并，并且对于一个**合法**的方案，我们需要断边的一侧**不能**是 $k + 1$。如何去掉该情况？不妨令断边为 $(u,v)$ 且钦定颜色 $1$ 在 $u$ 一侧，显然 $v$ 为叶子时必定不合法，对于其他情况，我们发现只有 $v$ **为 $2$ 度点**时存在需要容斥掉的方案（否则 $v$ 一侧无法完成合并），此时 $v$ 颜色为 $k + 1$ 的合并方案数即为与 $v$ 一侧**去掉** $v$ 剩余子树的方案数，计算时将 $v$ 一侧的方案数减去即可。

（其实 $k=n$ 时只有一个连通块，但我们可以认为是颜色 $1$ 的部分占领整个树，也是一样的）

于是我们需要计算的是原树的某一个子树（子图？）中的合并方案数（不妨认为是合并 $1 \cdots k$），令根为颜色 $1$ 所在的点，那么每个点都必须是其子树中**最先**向上合并的，令 $f_u$ 表示 $u$ 子树合并方案数，根据组合意义有转移：

$$f_u = (siz_u - 1)! \prod_{v \in son_u} \dfrac {f_v}{siz_v!}$$

（看起来有点怪其实只是把多重组合数拆了）

场上的做法就是直接枚举断边、对于每一侧枚举根、再遍历计算，也就是 $\mathcal {O} (n ^ 3)$。不过我们发现枚举根再遍历子树计算这一步可以换根做，具体的：记以 $u$ 为根的转移方案数为 $f_u$，对于以点 $u$ 为根得到的 $siz$，可以直接将转移展开写出：

$$f_u = \prod \binom{siz_u - 1}{siz_{v_1},siz_{v_2},\cdots,siz_{v_k}}$$

那么对于换根 $u \rightarrow v$，我们有：

$$f_v = f_u \times \dfrac {(S - siz_v - 1)! siz_v!} {(siz_v - 1)! (S - siz_v)!}$$

其中 $S$ 为当前子树大小。于是优化为 $\mathcal {O} (n ^ 2)$。

```cpp
%:include <bits/stdc++.h>
using namespace std;

# define il inline
# define IL static __attribute__((always_il)) inline
# define be __builtin_expect
# ifdef ONLINE_JUDGE
namespace FastIO { /* 快读快写省略 */ }
using namespace FastIO;
# define cin fin
# define cout fout
# endif

# define eb emplace_back
# define MADD(x, y) (((x) += (y)) >= Mod) && ((x) -= Mod)
# define MMUL(x, y) (1LL * (x) * (y) % Mod)
const int N = 2005;
const int Mod = 998244353;
int n, eu [N], ev [N], deg [N], ans;
int fac [N], ifc [N]; vector <int> edg [N];

il int qpow (int base, int p) {
	int tmp = 1; for (; p; p >>= 1) {
		if (p & 1) tmp = 1LL * tmp * base % Mod;
		base = 1LL * base * base % Mod;
	} return tmp;
}
il int inv (int x) { return qpow (x, Mod - 2); }
il int com (int n, int m) { return MMUL (fac [n], ifc [m]) * ifc [n - m] % Mod; }

vector <int> ve;
int exi [N], siz [N], sz;
int dfs1 (int u, int fa) {
	int res = (siz [u] = 1);
	for (const int& v : edg [u]) {
		if (v == fa || !exi [v]) continue ;
		int tmp = dfs1 (v, u); siz [u] += siz [v];
		res = MMUL (res, tmp) * com (siz [u] - 1, siz [v]) % Mod;
	}
	return res;
}
int dfs2 (int u, int fa, int now) {
	int res = now;
	for (const int& v : edg [u]) {
		if (v == fa || !exi [v]) continue ;
		int tmp = MMUL (now, ifc [sz - 1]) * fac [sz - siz [v] - 1] % Mod * fac [siz [v]] % Mod;
		tmp = MMUL (tmp, fac [sz - 1]) * ifc [siz [v] - 1] % Mod * ifc [sz - siz [v]] % Mod;
		MADD (res, dfs2 (v, u, tmp));
	}
	return res;
}
int solve () {
	memset (exi + 1, 0, n << 2);
	for_each (ve.begin (), ve.end (), [] (int p) { exi [p] = 1; });
	int rt = *ve.begin (), val = dfs1 (rt, 0);
	return sz = siz [rt], dfs2 (rt, 0, val);
}
void dfs (int u, int fa) { ve.eb (u); for (const int& v : edg [u]) if (v ^ fa) dfs (v, u); }

int main ( /* QAQ */ ) {
	freopen ("tmp.in", "r", stdin);
	cin >> n, fac [0] = ifc [0] = 1;
	for (int i = 1; i <= n; i++) fac [i] = MMUL (fac [i - 1], i), ifc [i] = inv (fac [i]);
	for (int i = 1; i < n; i++) {
		cin >> eu [i] >> ev [i];
		edg [eu [i]].eb (ev [i]);
		edg [ev [i]].eb (eu [i]);
		++deg [eu [i]], ++deg [ev [i]];
	}
	for (int i = 1; i < n; i++) {
		int val_u = 0, val_v = 0, res_u = 0, res_v = 0;
		ve.clear (), dfs (eu [i], ev [i]), val_u = solve ();
		ve.clear (), dfs (ev [i], eu [i]), val_v = solve ();
		if (deg [eu [i]] == 1) res_u = val_u;
		if (deg [eu [i]] == 2) {
			int nxt_u = 0;
			for (const int& p : edg [eu [i]]) if (p ^ ev [i]) { nxt_u = p; break ; }
			ve.clear (), dfs (nxt_u, eu [i]), res_u = solve ();
		}
		if (deg [ev [i]] == 1) res_v = val_v;
		if (deg [ev [i]] == 2) {
			int nxt_v = 0;
			for (const int& p : edg [ev [i]]) if (p ^ eu [i]) { nxt_v = p; break ; }
			ve.clear (), dfs (nxt_v, ev [i]), res_v = solve ();
		}
		int tmp_u = val_u - res_u; if (tmp_u < 0) tmp_u += Mod;
		int tmp_v = val_v - res_v; if (tmp_v < 0) tmp_v += Mod;
		MADD (ans, MMUL (val_u, tmp_v)), MADD (ans, MMUL (tmp_u, val_v));
	}
	ve.clear (), dfs (1, 0), MADD (ans, solve ());
	cout << ans << '\n';
	return 0;
}
```
