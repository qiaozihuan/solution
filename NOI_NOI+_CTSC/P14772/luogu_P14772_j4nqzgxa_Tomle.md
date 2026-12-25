把危险点在树上显式的建出来，相当于求树上长度 $\le w$ 的路径危险点个数最大值。

有朴素 dp：$f_{u,i}$ 为在选一条 $u$ 往下的包含 $i$ 个危险点的链，其尾端深度最小值。路径在 $\operatorname{lca}$ 处计算贡献，当 $f_{u,*}$ 与其儿子某个状态 $f_{v,i}$ 合并时，一直尝试使答案增加一，即判断 $f_{u,\max(0,ans+1-i)}+f_{v,i}-2d_u\le w$ 是否成立。

注意到状态的第二维显然不超过子树高度，于是可以使用长剖优化。每次继承长儿子的 dp 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

 const int N = 2250005;
// const int V = ;
// const int mod = ;
typedef unsigned us;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef pair <int, int> pii;
typedef vector <int> vi;
typedef vector <pii> vpi;
typedef vector <ll> vl;
template <class T> using pq = priority_queue <T>;
template <class T> using pqg = priority_queue <T, vector <T>, greater <T> >;

#define rep(i, a, b) for (int i = (a); i <= (b); ++i)
#define repr(i, a, b) for (int i = (a); i < (b); ++i)
#define per(i, a, b) for (int i = (a); i >= (b); --i)
#define perr(i, a, b) for (int i = (a); i > (b); --i)

#define fi first
#define se second
#define lb lower_bound
#define ub upper_bound
#define pb push_back

template <class T1, class T2> inline void ckmn(T1 &a, T2 b) { (a > b) && (a = b, 0); }
template <class T1, class T2> inline void ckmx(T1 &a, T2 b) { (a < b) && (a = b, 0); }

#define LB(k) ((k) & -(k))
#define ppc __builtin_popcount
#define ppcl __builtin_popcountll
#define clz __builtin_clz
#define clzl __builtin_clzll
#define ctz __builtin_ctz
#define ctzl __builtin_ctzll
#define ffs __builtin_ffs
#define ffsl __builtin_ffsll
#define prty __builtin_parity
#define prtyl __builtin_parityll
#define all(x) x.begin(), x.end()
#define All(x, n) x + 1, x + n + 1
#define rall(x) x.rbegin(), x.rend()
#define GSM accumulate
#define PSM partial_sum
#define DIF adjacent_difference
#define ilv inline void
#define ili inline int

namespace IO {
	 char buf[1 << 23], *p1 = buf, *p2 = buf;
	 #define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
	template <class T> void rd(T &a, unsigned c = 0) {
		while (c = getchar(), c < 48 || c > 57);
		for (a = 0; c >= 48 && c <= 57; c = getchar()) a = (a << 3) + (a << 1) + (c ^ 48);
	}
	template <class T> void wrt(T x) { if (x > 9) wrt(x / 10); putchar(x % 10 ^ 48); }
} using IO::rd; using IO::wrt;

int Mbe;

namespace Mem {
	ll O[N * 4], *Oc = O + N;
	ll* Z(int n) { auto R = Oc; Oc += n; return R; }
	ll* Z(int l, int r) { return Z(r - l + 1) - l; }
} using Mem::Z;

int n, tot;
ll w;
struct ed { int v, nxt; ll w; } e[N * 2];
int et, H[N];
//vector <pair <int, ll> > T[N];
int ans;
int mdp[N], ls[N];
ll dep[N];
ll *f[N];

ilv add(int u, int v, ll w) {
	e[++et] = {v, H[u], w}, H[u] = et;
	e[++et] = {u, H[v], w}, H[v] = et;
}
void dfs1(int u, int fa) {
	mdp[u] = 1, ls[u] = 0;
	for (int i = H[u]; i; i = e[i].nxt) {
		int v = e[i].v; ll w = e[i].w;
		if (v == fa) continue;
		dep[v] = dep[u] + w;
		dfs1(v, u);
		ckmx(mdp[u], mdp[v] + 1);
		if (mdp[v] > mdp[ls[u]]) ls[u] = v;
	}
}
void dfs2(int u, int fa) {
	if (ls[u]) {
		if (u > n) f[ls[u]] = f[u] + 1;
		else f[ls[u]] = f[u];
		dfs2(ls[u], u);
	}
	f[u][0] = dep[u];
	if (u > n) f[u][1] = dep[u];
	while (ans + 1 <= mdp[u] && f[u][ans + 1] - dep[u] <= w) ans++;
	for (int i = H[u]; i; i = e[i].nxt) {
		int v = e[i].v;
		if (v == fa || v == ls[u]) continue;
		f[v] = Z(0, mdp[v]); rep(i, 0, mdp[v]) f[v][i] = 2e18;
		dfs2(v, u);
		rep(i, 0, mdp[v]) {
			while (1) {
				int x = max(0, ans + 1 - i);
				if (x > mdp[u] || f[v][i] + f[u][x] - 2 * dep[u] > w) break;
				else ans++;
			}
		}
		rep(i, 0, mdp[v]) ckmn(f[u][i + (u > n)], f[v][i]);
	}
}
void solve() {
	rd(n), rd(w);
	tot = n, et = 0; rep(i, 1, n) H[i] = 0;
	ans = 0;
	rep(i, 2, n) {
		int lst; ll w, pos = 0; int k;
		rd(lst), rd(w), rd(k);
		if (k) ans = 1;
		rep(i, 1, k) {
			ll w2; rd(w2);
			H[++tot] = 0;
			add(tot, lst, w2 - pos);
			lst = tot, pos = w2;
		}
		add(i, lst, w - pos);
	}
	dfs1(1, 0);
	f[1] = Z(0, mdp[1]); rep(i, 0, mdp[1]) f[1][i] = 2e18;
	dfs2(1, 0);
	wrt(ans), putchar(10);
}
int Med;
int main() {
//	int _ = clock();
	int T = 1;
	if (0) rd(T);
	while (T--) solve();
//	cerr << clock() - _;
}
/*
2
3 8
1 10 2 2 5
1 10 2 3 8
2 1
1 10000 2 5000 5001
*/
```
