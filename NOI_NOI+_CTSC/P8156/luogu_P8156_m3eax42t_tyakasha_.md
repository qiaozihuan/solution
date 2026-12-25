诶诶为什么是下位蓝啊喂这很简单吗。这种 trick 完全想不到好吗。

> 题目大意：（请注意这里的变量定义与题面稍有不同，后文以此为准）有一个 $n \times n$ 的矩阵 $A$，有 $m$ 个位置已经被确定，$n$ 个形如「第 $i$ 行的 $A$ 之和为 $a_i$」和「第 $i$ 列的 $A$ 之和为 $b_i$」的约束。求构造一种满足约束条件的 $A$。

$m$ 个预先被填入的地方我们可以通过修改 $a_i,b_i$ 减掉原先 $A$ 位置上的数来转化条件，预先填入的条件就转了该位置不能填数。

在网格图中，两个可以填数的连通块，如果没有一行或一列相同，那么这两个连通块是可以分开构造结果的因为互不影响，这启发我们通过建边来进行图论构造。

如何建图？一个经典（我看未必）的 trick 是对于所有能填入数的位置 $(i, j)$，将行 $i$ 与列 $j$ 之间连上一条边。这又正好符合我们上文的分析。现在我们只需要对于所有建图后的连通块进行构造即可。

显然，原图的边的个数是 $\mathcal{O}(n^2)$ 的，故构造复杂度至少就 $\mathcal{O}(n^2)$。然而，我们并不需要保留所有的边，只需要对所有连通块都保留一棵生成树以保证联通构造即可。

考虑一棵生成树的构造顺序，最优的策略是从叶子结点往上一一构造，否则将需要处理儿子之间的冲突问题，而叶子则不然用完就扔掉不会存在类似的问题。这其实就是拓扑排序（类似吧）。

:::info[code]
```cpp
#include <bits/stdc++.h>
#define fastio
#define int long long
#define bw(x) (1 << x)
#define eb emplace_back
#define pii pair<int, int>
#define inf 0x3f3f3f3f3f3f3f3f
#define F(x, v) for (auto x : (v))
#define ALL(x) (x).begin(), (x).end()
#define L(i, a, b) for (register int i = (a); i <= (b); ++i)
#define R(i, a, b) for (register int i = (a); i >= (b); --i)
#define FRE(i, o) freopen(i, "r", stdin), freopen(o, "w", stdout)
using namespace std; bool bgmem;
#ifdef fastio
struct IO {
	#define ion bw(20)
	char i[ion], o[ion], *icl = i, *icr = i, *oc = o;
	__inline char gc() { return (icl == icr && (icr = (icl = i) + fread(i, 1, ion, stdin), icl == icr)) ? EOF : *icl++; }
	__inline void pc(char c) { if (oc - o == ion) fwrite(o, 1, ion, stdout), oc = o; *oc++ = c; }
	__inline void rd(auto &x) { char c; int f = 1; x = 0; while (c = gc(), c < '0' || c > '9') if (c == '-') f = -1; while ('0' <= c && c <= '9') x = (x << 1) + (x << 3) + (c ^ 48), c = gc(); x *= f; }
	__inline void pr(auto x) { int a[64], p = 0; if (x < 0) x = -x, pc('-'); do a[p++] = x % 10; while (x /= 10); while (p--) pc(a[p] + '0'); }
	IO& operator>>(char &c) { return c = gc(), *this; }
	IO& operator<<(char c) { return pc(c), *this; }
	IO& operator<<(const char *c) { while (*c) pc(*c++); return *this; }
	IO& operator>>(auto &x) { return rd(x), *this; }
	IO& operator<<(auto x) { return pr(x), *this; }
} io;
#define cin io
#define cout io
#endif
const int N = 5005, M = 1e7;
__inline int cmax(int& x, int c) { return x = max(x, c); }
__inline int cmin(int& x, int c) { return x = min(x, c); }
int tes = 1, cas;
namespace zrh {
	int n, m, p, q, a[N], b[N], A[N][N], vis[N], in[N]; bool v[N][N]; vector< pii > g[N], h[N]; vector< int > qed;
    void dfs(int u) {
    	vis[u] = 1, qed.eb(u); 
		for (auto [v, w] : h[u]) if (!vis[v]) g[u].eb(v, w), g[v].eb(u, w), in[u]++, in[v]++, dfs(v); 
	} void topo() {
		queue< int > q;
		F(i, qed) if (vis[i] == 1 && in[i] == 1) q.push(i);
		while (q.size()) {
			int u = q.front(); q.pop(), vis[u] = 2;
			F(p, g[u]) {
				int v = p.first, w = p.second, x = (w - 1) / n + 1, y = (w - 1) % n + 1;
				if (vis[v] == 1) {
					A[x][y] = (u <= n ? a[u] : b[u - n]), a[x] -= A[x][y], b[y] -= A[x][y];
					if ((--in[v]) == 1) q.push(v);
				}
			}
		} 
		qed.clear();
	}
	void init() {}
    void clear() {}
    void solve() {
    	cin >> n >> m; L(i, 1, n) cin >> a[i]; L(i, 1, n) cin >> b[i];
    	L(i, 1, n * 2) L(j, 1, n * 2) v[i][j] = 0, A[i][j] = 0;
    	L(i, 1, n * 2) g[i].clear(), h[i].clear(), in[i] = 0, vis[i] = 0; 
    	L(i, 1, m) { 
    		cin >> p >> q;
    		int x = (p - 1) / n + 1, y = (p - 1) % n + 1;
    		a[x] -= q, b[y] -= q, v[x][y] = 1, A[x][y] = q;
		} 
		L(i, 1, n) L(j, 1, n) if (!v[i][j]) h[i].eb(j + n, (i - 1) * n + j), h[j + n].eb(i, (i - 1) * n + j);
		L(i, 1, 2 * n) if (!vis[i]) dfs(i), topo();
		L(i, 1, n) if (a[i] || b[i]) return cout << "No Solution\n", void();
		cout << "OK\n"; 
		L(i, 1, n) L(j, 1, n) cout << A[i][j] << " "; cout << "\n";
	}
}  // namespace zrh
bool edmem; signed main() {
#ifndef fastio
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#endif
	cin >> tes;
    zrh::init(); while (++cas <= tes) zrh::clear(), zrh::solve();
#ifdef fastio
	fwrite(io.o, 1, io.oc - io.o, stdout);
#endif
    cerr << "time  : " << (double)clock() / CLOCKS_PER_SEC * 1000 << "ms\n";
    cerr << "memory: " << fabs(&edmem - &bgmem) / 1024 / 1024 << "mb\n";
    return 0;
}
// I will never love zrh again. =(


```
:::

本蒟蒻首篇题解，どうぞよろしくお願い致します。
