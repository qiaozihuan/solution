## 题意

给定一棵 $n$ 个点的树。定义一种染色方案的权值为：红色极大连通块的大小的平方和，乘上蓝色极大连通块的大小的平方和。$n$ 个点中一些点已经染了颜色，你需要给每个未染色的点染成红色或蓝色，求所有染色方案的权值和，答案对 $998244353$ 取模。$1\leq n\leq 2\times 10^6$。

## 题解

提供一个唐比做法。

考虑树形 DP 硬做。令 $f_{u,0/1}$ 表示把点 $u$ 染成红/蓝色，$sub_u$ 内所有染色方案的权值和，考察如何在遍历 $v\in son_u$ 时合并 $f_u$ 和 $f_v$。我们根据 $u$ 和 $v$ 是否同色进行分类讨论。

### $u$ 和 $v$ 异色

设 $f_{u,0/1}=x_uy_u$，其中 $x_u$ 表示与 $u$ 同色的极大连通块的大小的平方和，$y_u$ 表示与 $u$ 异色的极大连通块的大小的平方和。同理定义 $f_{v,1/0}=x_vy_v$。不难看出合并之后 $f$ 的值变为 $(x_u+y_v)(y_u+x_v)$。我们要求 $\sum(x_u+y_v)(y_u+x_v)$，拆式子：

$$
\sum(x_u+y_v)(y_u+x_v)=\sum x_uy_u+\sum  x_vy_v+\sum x_ux_v+\sum y_uy_v
$$

先看前两项，注意它们**并不是** $f_{u,0/1}$ 和 $f_{v,1/0}$，因为 $u,v$ 方案的组合使得它们前面各自乘上了一个系数，这个系数实际上就是对方的染色方案数。具体地，令 $cnt_{u,0/1}$ 表示把点 $u$ 染成红/蓝色，$sub_u$ 内的染色方案数，那么前两项实际就是 $f_{u,0/1}cnt_{v,1/0}$ 和 $f_{v,1/0}cnt_{u,0/1}$。

再看后两项。我们发现合并 $u,v$ 的过程就是方案的组合，而比如 $x_u$ 和 $x_v$ 是独立的，那么 $\sum x_ux_v$ 实际上就是 $(\sum x_u)(\sum x_v)$，因为注意到 $\sum$ 相乘的**实际意义就是方案的组合**。那么我们令 $sx_{u,0/1}$ 表示 $sub_u$ 内所有染色方案中，与 $u$ 同色的极大连通块的大小的平方和之和，$sy_{u,0/1}$ 表示与 $u$ 异色的极大连通块的大小的平方和之和。那么后两项就是 $sx_{u,0/1}sx_{v,1/0}$ 和 $sy_{u,0/1}sy_{v,1/0}$。

于是这种 case 况下，我们有转移：

$$
f_{u,0/1}\leftarrow f_{u,0/1}cnt_{v,1/0}+f_{v,1/0}cnt_{u,0/1}+sx_{u,0/1}sx_{v,1/0}+sy_{u,0/1}sy_{v,1/0}
$$

### $u$ 和 $v$ 同色

这是较为困难的，因为我们发现这时 $u,v$ 所在的极大同色连通块会合并为一个大连通块。那么不妨把 $u,v$ 所在的极大同色连通块单独拎出来考虑：令 $f_{u,0/1}=(s_u+x_u^2)y_u$，其中 $x_u$ 表示 **$u$ 所在的**极大同色连通块的大小，$y_u$ 表示与 $u$ 异色的极大连通块的大小的平方和，$s_u$ 表示除去 $u$ 所在连通块，与 $u$ 同色的极大连通块的大小的平方和，$f_{v,0/1}$ 同理。那么新的 $f$ 值即为

$$
\begin{align*}
&\left(s_u+s_v+(x_u+x_v)^2\right)(y_u+y_v)\\
=&(s_u+s_v+x_u^2+x_v^2+2x_ux_v)(y_u+y_v)\\
=&(s_u+s_v+x_u^2+x_v^2)(y_u+y_v)+2x_ux_v(y_u+y_v)
\end{align*}
$$

我们发现前面一部分和上一种 case 是一样的形式，可以用一样的方法转移，难点在于后面的部分。考虑把同一个对象的项放在一起，那就写成了 $2x_uy_u\cdot x_v+2x_vy_v\cdot y_u$**（需要注意这里的 $x_u,x_v$ 意义和上一种 case 不同）**。以前一项为例，和前面一样，我们只需分别维护出 $2\sum x_uy_u$ 和 $\sum x_v$ 乘在一起即可。于是我们再令 $ss_{u,0/1}$ 表示 $sub_u$ 内所有染色方案中，$u$ 所在的极大同色连通块大小，乘以与 $u$ 异色的极大连通块的大小的平方和的乘积之和，令 $sz_{u,0/1}$ 表示所有染色方案中，$u$ 所在的极大同色连通块大小之和。

于是这一种 case 有转移：

$$
\begin{align*}
f_{u,0/1}&\leftarrow f_{u,0/1}cnt_{v,0/1}+f_{v,0/1}cnt_{u,0/1}+sx_{u,0/1}sx_{v,0/1}+sy_{u,0/1}sy_{v,0/1}\\
&+2(ss_{u,0/1}sz_{v,0/1}+ss_{v,0/1}sz_{u,0/1})
\end{align*}
$$

---

至此我们维护了 $f,sx,sy,cnt,ss,sz$ 共 $6$ 个值，$f$ 以外的值的转移不在这里展开叙述，读者可以结合代码自行推导。

时间复杂度 $\mathcal{O}(n)$。

由于我们维护了太多数组，这样做直接交大抵会爆栈 MLE。手写栈递归预处理出 DFS 序，在 DFS 序上倒序 DP 即可避免递归，跑得还快了不少。

## 代码

```cpp
#include <iostream>

using namespace std;

#define lowbit(x) ((x) & -(x))
#define chk_min(x, v) (x) = min((x), (v))
#define chk_max(x, v) (x) = max((x), (v))
typedef long long ll;
typedef pair<int, int> pii;
const int N = 2e6 + 5, MOD = 998244353;

namespace IO {
	const int S = 1 << 24, lm = 1 << 23;
	char bi[S + 5], bo[S + 5], *p1 = bi, *p2 = bi, *p3 = bo, ch;
	int s, szo;
	inline char gc() {
		if (p1 == p2) p2 = (p1 = bi) + fread(bi, 1, S, stdin);
		return p1 == p2 ? EOF : *p1++;
	}
	inline ll rd() {
		s = 1;
		for (ch = gc(); ch < '0' || ch > '9'; ch = gc()) if (ch == '-') s = -1;
		ll x = 0;
		for (; ch >= '0' && ch <= '9'; ch = gc()) x = x * 10 + (ch ^ 48);
		return s * x;
	}
	inline void pc(char ch) { *p3++ = ch, ++szo; }
	inline void ot() { fwrite(bo, 1, szo, stdout), szo = 0, p3 = bo; }
	inline void fl() { if (szo > lm) ot(); }
	inline void wt(ll x, char sep = '\n') {
		static char tmp[30], *pt; s = 1, pt = tmp;
		if (x < 0) s = -1, x = -x;
		while (*pt++ = (x % 10) ^ 48, x /= 10);
		if (s == -1) *pt++ = '-';
		while (pt-- != tmp) pc(*pt);
		pc(sep), fl();
	}
}
using IO::rd; using IO::wt; using IO::ot; using IO::gc;

inline int add(int x, int y) { return x += y, x >= MOD ? x - MOD : x; }
inline int sub(int x, int y) { return x -= y, x < 0 ? x + MOD : x; }
inline void cadd(int &x, int y) { x += y, x < MOD || (x -= MOD); }
inline void csub(int &x, int y) { x -= y, x < 0 && (x += MOD); }

int n, ans, c[N], fa[N];
int tot, pdfn[N];
int top, stk[N];
int f[N][2], ss[N][2], sz[N][2], sx[N][2], sy[N][2], cnt[N][2];

struct AdjList {
	int tot, head[N], nxt[N << 1], to[N << 1];
	inline void init() {
		tot = 0;
		for (int i = 1; i <= n; ++i) head[i] = -1;
	}
	inline void ins(int x, int y) { to[++tot] = y, nxt[tot] = head[x], head[x] = tot; }
} t;

inline void solve(int x, int y) {
	for (int p = 0; p <= 1; ++p) {
		if (c[x] == (p ^ 1)) continue;
		int tmp = f[x][p];
		f[x][p] = add((ll)tmp * cnt[y][p ^ 1] % MOD, (ll)f[y][p ^ 1] * cnt[x][p] % MOD);
		cadd(f[x][p], add((ll)sx[x][p] * sx[y][p ^ 1] % MOD, (ll)sy[x][p] * sy[y][p ^ 1] % MOD));
		cadd(f[x][p], add((ll)tmp * cnt[y][p] % MOD, (ll)f[y][p] * cnt[x][p] % MOD));
		cadd(f[x][p], add((ll)sy[x][p] * sx[y][p] % MOD, (ll)sx[x][p] * sy[y][p] % MOD));
		cadd(f[x][p], 2ll * add((ll)ss[x][p] * sz[y][p] % MOD, (ll)ss[y][p] * sz[x][p] % MOD) % MOD);
		tmp = ss[x][p];
		ss[x][p] = add((ll)tmp * cnt[y][p ^ 1] % MOD, (ll)sz[x][p] * sx[y][p ^ 1] % MOD);
		cadd(ss[x][p], add((ll)tmp * cnt[y][p] % MOD, (ll)ss[y][p] * cnt[x][p] % MOD));
		cadd(ss[x][p], add((ll)sz[x][p] * sy[y][p] % MOD, (ll)sy[x][p] * sz[y][p] % MOD));
		tmp = sx[x][p];
		sx[x][p] = add((ll)tmp * cnt[y][p ^ 1] % MOD, (ll)sy[y][p ^ 1] * cnt[x][p] % MOD);
		cadd(sx[x][p], add((ll)tmp * cnt[y][p] % MOD, (ll)sx[y][p] * cnt[x][p] % MOD));
		cadd(sx[x][p], 2ll * sz[x][p] % MOD * sz[y][p] % MOD);
		tmp = sz[x][p];
		sz[x][p] = (ll)tmp * cnt[y][p ^ 1] % MOD;
		cadd(sz[x][p], add((ll)tmp * cnt[y][p] % MOD, (ll)sz[y][p] * cnt[x][p] % MOD));
		tmp = sy[x][p];
		sy[x][p] = add((ll)tmp * cnt[y][p] % MOD, (ll)sy[y][p] * cnt[x][p] % MOD);
		cadd(sy[x][p], add((ll)tmp * cnt[y][p ^ 1] % MOD, (ll)sx[y][p ^ 1] * cnt[x][p] % MOD));
		cnt[x][p] = (ll)cnt[x][p] * add(cnt[y][p], cnt[y][p ^ 1]) % MOD;
	}
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    n = rd(), t.init();
    for (int i = 1, u, v; i < n; ++i) u = rd(), v = rd(), t.ins(u, v), t.ins(v, u);
    char ch = gc();
    while (ch != 'r' && ch != 'b' && ch != 'w') ch = gc();
    for (int i = 1; i <= n; ++i, ch = gc()) {
		if (ch == 'b') c[i] = 1;
		else if (ch == 'w') c[i] = -1;
	}
	stk[++top] = 1;
	while (top) {
		int x = stk[top--];
		pdfn[++tot] = x;
		for (int i = t.head[x]; ~i; i = t.nxt[i]) {
			int y = t.to[i];
			if (y == fa[x]) continue;
			fa[stk[++top] = y] = x;
		}
	}
	for (int i = 1; i <= n; ++i)
		for (int p = 0; p <= 1; ++p) if (c[i] != (p ^ 1)) sz[i][p] = sx[i][p] = cnt[i][p] = 1;
	for (int i = n; i > 1; --i) solve(fa[pdfn[i]], pdfn[i]);
	wt(add(f[1][0], f[1][1]));
    return ot(), 0;
}
```
