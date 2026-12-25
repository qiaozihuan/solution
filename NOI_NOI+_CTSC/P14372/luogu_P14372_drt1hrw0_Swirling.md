美丽根分。

> 题目大意：给一个 DAG，求每次给定顶点集 $S$ 与顶点 $T$，求起点 $s \notin S$ 且终点 $t = T$ 的路径中长度最长的长度为？

注意到 $\sum|S| \le 10^5$，考虑根分。

- 若 $|S| \ge B$，这样的询问不会超过 $\frac{n}{B}$ 个，直接暴力计算，时间复杂度 $\mathcal{O}\left(\frac{n}{B}\right)$。
- 若 $|S| \lt B$，被禁用的点很少，也就是说我们可以对于每一个点预处理出能到达它的前 $B$ 长的路径，询问中直接调用即可。预处理时间复杂度 $\mathcal{O}(nB)$，询问复杂度 $\mathcal{O}(B)$。

貌似 $B$ 取 $\sqrt{n}$ 的 $\mathcal{O}(n ^ {3 / 2})$ 复杂度最优？反正实现好看一点不用带 $\log$。

:::info[code]
时间复杂度 $\mathcal{O}(n^{3 / 2})$。

考虑到空间问题，可稍稍下调块长。

```cpp
#include <bits/stdc++.h>
#define fastio
#define int long long
#define bw(x) (1 << x)
#define eb emplace_back
#define pii pair<int, int>
#define inf (0x3f3f3f3f3f3f3f3f)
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
	char gc() { return (icl == icr && (icr = (icl = i) + fread(i, 1, ion, stdin), icl == icr)) ? EOF : *icl++; }
	void pc(char c) { if (oc - o == ion) fwrite(o, 1, ion, stdout), oc = o; *oc++ = c; }
	void rd(auto &x) { char c; int f = 1; x = 0; while (c = gc(), c < '0' || c > '9') if (c == '-') f = -1; while ('0' <= c && c <= '9') x = (x << 1) + (x << 3) + (c ^ 48), c = gc(); x *= f; } 
	void pr(auto x) { int a[64], p = 0; if (x < 0) x = -x, pc('-'); do a[p++] = x % 10; while (x /= 10); while (p--) pc(a[p] + '0'); } 
	IO& operator>>(char &c) { return c = gc(), *this; }
	IO& operator<<(char c) { return pc(c), *this; }
	IO& operator<<(const char *c) { while (*c) pc(*c++); return *this; }
	IO& operator>>(auto &x) { return rd(x), *this; }
	IO& operator<<(auto x) { return pr(x), *this; }
} io;
#define cin io
#define cout io
#endif
const int N = 1e5 + 5, B = 316;
__inline int cmax(int& x, int c) { return x = max(x, c); }
__inline int cmin(int& x, int c) { return x = min(x, c); }
int tes = 1, cas;
namespace qwq {
    int n, m, q, u, v, out[N], p[N], in[N], c[N], dp[N]; vector< int > g[N], h[N]; queue< int > qu; pii bd[N][B + 5]; bitset< N > vd;
    __inline pii operator+(pii x, int y) { return pii(x.first + y, x.second); }
    void init() {}
    void clear() {}
    void solve() {
        cin >> n >> m >> q;
        L(i, 1, m) cin >> u >> v, g[u].eb(v), h[v].eb(u), ++in[v], ++out[u];
        L(i, 1, n) if (!in[i]) qu.push(i);
        L(i, 1, n) bd[i][c[i] = 1] = {0, i}, p[i] = out[i];
        L(i, 1, n) {
            u = i;
            F(v, g[u]) {
                vd = bitset< N >(0);
                int l = 1, r = 1, cn = 0;
                while (l <= c[u] && r <= c[v] && cn <= B) {
                    if (vd[bd[u][l].second]) { ++l; continue; }
                    if (vd[bd[v][r].second]) { ++r; continue; }
                    if (bd[u][l] + 1 > bd[v][r]) vd[bd[u][l].second] = 1, bd[0][++cn] = bd[u][l++] + 1;
                    else vd[bd[v][r].second] = 1, bd[0][++cn] = bd[v][r++];
                }
                while (l <= c[u] && cn <= B) bd[0][++cn] = bd[u][l++] + 1;
                while (r <= c[v] && cn <= B) bd[0][++cn] = bd[v][r++];
                L(i, 1, c[v] = cn) bd[v][i] = bd[0][i], bd[0][i] = {0, 0};
                if (!(--in[v])) qu.push(v);
            }
        } L(_, 1, q) {
            int bg, x, y;
            cin >> bg >> y;
            vd = bitset< N >(0);
            L(i, 1, y) cin >> x, vd[x] = 1;
            if (y < B) {
                int fl = 0;
                L(i, 1, c[bg]) if (!vd[bd[bg][i].second]) {
                    cout << bd[bg][i].first << "\n";
                    fl = 1;
                    break;
                }
                if (!fl) cout << "-1\n";
            } else { int ans = -1;
                L(i, 1, bg - 1) dp[i] = -inf; dp[bg] = 0;
				R(i, bg, 1) F(j, h[i]) cmax(dp[j], dp[i] + 1);
				L(i, 1, bg) if (!vd[i]) cmax(ans, dp[i]);
				cout << ans << "\n";
            }
        }
    }
} bool edmem; signed main() {
//    FRE("P14372_36.in", "");
#ifndef fastio
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#endif
	// cin >> tes;
    qwq::init(); while (++cas <= tes) qwq::clear(), qwq::solve();
#ifdef fastio
	fwrite(io.o, 1, io.oc - io.o, stdout);
#endif
    cerr << "time  : " << (double)clock() / CLOCKS_PER_SEC * 1000 << "ms\n";
    cerr << "memory: " << fabs(&edmem - &bgmem) / 1024 / 1024 << "mb\n";
    return 0;
}
// I will never love qwq again. =(
```
:::
