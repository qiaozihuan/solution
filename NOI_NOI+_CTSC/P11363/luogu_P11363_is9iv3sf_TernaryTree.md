鉴定为比 T1 简单。T1 做了 2h，场上没时间了正解没写出来，发怒。

考虑 $k=1$ 咋做，手摸一下，不难发现答案应该是 $\prod_{i=1}^n (deg_i-1)!$。

考虑 $k=2$ 咋做。

首先你可以得到两倍的 $k=1$ 的答案，然后你要减去一些同时可以成为两条边为根的 dfs 树。

你发现实际上你的树是在原树的每个点上面给每条边钦定了一个遍历的顺序。

然后这个顺序告诉你什么，告诉你开头的那个和结尾的那个子树里边，里面必须有一个关键边。并且所有点你钦定完顺序之后，要存在一个关键边满足所有点有上面那个性质。（**关键性质**）

于是 $k=2$ 实际上，找到两条边之间的这条链，里面所有点相邻的边的顺序，一定要有“某一个是开头，某一个是结尾”的限制。所以这条链上点的方案数是 $\prod (deg_i-2)!$。其余的点贡献相同。

然后你就可以考虑 $k=8$ 怎么做；仍然是容斥。如果容斥到的边数 $\ge 3$，我们看看会发生什么：

如果有一个点有三个子树里面都有关键边，答案为 $0$。（**关键性质**）

所以被算到贡献里的边集必须能被一条链覆盖。

继续考虑，设这条链最左边的边与最右边的边中间有 $x$ 条选中的关键边。

那么包含最左边的边与最右边的边的边集总贡献应该是

$$\sum_{i=0}^x \dbinom xi (-1)^i=[x=0]$$

哦，那你就发现只有“相邻”的关键边是需要容斥的，也就是 $|S|\ge 3$ 的贡献都不用算了。

然后贡献的形式可以看做是 $k=1$ 的答案乘了链上所有点的 $\dfrac{1}{deg_i-1}$ 之积。

然后就可以 dp 了。设 $f_u$ 表示考虑了 $u$ 子树和 $u$ 往父亲的一条边，容斥要减掉的那个积的和是多少，记 $g_u$ 表示子树里能直接到 $u$ 的边到 $u$ 的积的总和。

然后就可以转移了，复杂度是线性。

```cpp
#include <bits/stdc++.h>
#define int long long
#define fs first
#define sc second
#define ls (u << 1)
#define rs (u << 1 | 1)
#define mid ((l + r) >> 1)
#define lc ls, l, mid
#define rc rs, mid + 1, r
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define per(i, r, l) for (int i = (r); i >= (l); --i)
#define gc getchar
#define pc putchar

using namespace std;
using pii = pair<int, int>;
using vi = vector<int>;

const int maxn = 1e6 + 10;
const int mod = 1e9 + 7;
const int inv2 = 5e8 + 4;
const bool multidata = 1;

template<typename T = int>
T read() {
	T x = 0, f = 1; char c = gc();
	while (c < '0' || c > '9') { if (c == '-') f = -f; c = gc(); }
	while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc();
	return x * f;
}

template<typename T = int>
void write(T x) {
	if (x < 0) pc('-'), x = -x;
	if (x < 10) return void (pc(x + '0'));
	write<T>(x / 10), pc(x % 10 + '0');
}

int power(int a, int b, int p = mod) {
	int t = 1; a %= p;
	while (b) {
		if (b & 1) t = t * a % p;
		a = a * a % p, b >>= 1;
	}
	return t;
}

int n, k;
vector<pii> tr[maxn];
pii e[maxn];
int id[maxn], bk[maxn];
int fac[maxn], ifac[maxn];
int a[maxn], b[maxn];
int f[maxn], g[maxn];

void dfs(int u, int fa, int fw) {
	int s = 0, t = 0; 
	for (pii i : tr[u]) {
		int v = i.fs, w = i.sc;
		if (v == fa) continue;
		dfs(v, u, w);
		(f[u] += f[v]) %= mod;
		(s += g[v]) %= mod;
		(t += g[v] * g[v] % mod) %= mod;
	}
	(f[u] += (s * s % mod - t + mod) * inv2 % mod * b[u] % mod) %= mod;
	if (bk[fw]) {
		(f[u] += s * b[u] % mod) %= mod;
		g[u] = 1;
	} else {
		g[u] = s * b[u] % mod;
	}
//	cout << u << " " << f[u] << " " << g[u] << endl;
}

void fake_main() {
	n = read(), k = read();
	fac[0] = 1; rep(i, 1, n) fac[i] = fac[i - 1] * i % mod;
	ifac[n] = power(fac[n], mod - 2);
	per(i, n - 1, 0) ifac[i] = ifac[i + 1] * (i + 1) % mod; 
	rep(i, 1, n - 1) {
		int u = read(), v = read();
		tr[u].push_back({v, i});
		tr[v].push_back({u, i});
		e[i] = {u, v};
	}
	rep(i, 1, k) bk[id[i] = read()] = 1;
	int tot = 1;
	rep(i, 1, n) {
		a[i] = fac[tr[i].size() - 1];
		if (tr[i].size() >= 2) b[i] = ifac[tr[i].size() - 1] * fac[tr[i].size() - 2] % mod;
		tot = tot * a[i] % mod;
	}
	dfs(1, 0, 0);
	write((k - f[1] + mod) * tot % mod), pc('\n');
	rep(i, 1, n) tr[i].clear(), id[i] = bk[i] = f[i] = g[i] = 0;
}

signed main() {
//	freopen("traverse.in", "r", stdin);
	int c = read(), T = multidata ? read() : 1;
	while (T--) fake_main();
	return 0;
}

```
