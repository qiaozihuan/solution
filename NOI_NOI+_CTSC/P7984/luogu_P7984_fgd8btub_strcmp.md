发现是联合省选 2023 火车站，但是带权，而且 $c_i$ 还不一定在 $[a_i,\,b_i]$ 内。显然贪不了心了。于是只能考虑线段树建图优化跑最短路。

显然的连接 $[a_i,\,b_i] \to c_i$，边权为 $p_i$，依次从 $1$ 开始和从 $n$ 开始求出最短路序列 $d,\,d'$。同时设 $f$ 是我们的答案。

发现 $i$ 的最小代价不一定是 $d_i + d_i'$，因为 $i$ 走出去的过程中，$i \to 1$ 和 $i \to n$ 的部分可能有重复，导致我们算重贡献。

考虑算重的部分，发现它一定存在一种最优方案：先走到某个共同的一个结点打开局面，然后两条最短路分道扬镳。那么代价就是到达共同结点所需要的代价，加上共同结点到 $1$ 和 $n$ 的代价。

因此 $f_i \le f_j + w_{i \leadsto j}$，$w$ 是 $i \leadsto j$ 的代价，发现也是最短路，把 $d_{i} + d_{i}'$ 压进优先队列里面再跑一次 dijkstra 即可。

时间复杂度 $\Theta(n \log^2 n)$，可以通过。

注意线段树上结点也需要跟超级源点连边，且每次区间连边应该是取出来的线段树结点连向一个新建的结点，新建结点连 $c_i$。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
#define mp make_pair
using namespace std;
typedef long long int ll;
using pli = pair<ll, int>;
using ld = double;
constexpr int maxn = 2e5 + 10, mx = 1e5, mod = 998244353;
priority_queue<pli, vector<pli>, greater<pli>> q; 
int t[maxn << 3], cnt = 0, n, k; vector<pli> g[maxn << 3];
int a[maxn], b[maxn], c[maxn]; ll p[maxn];
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
#define mid (l + r >> 1)
void bd(int l, int r, int x) {
	if (!t[x]) t[x] = ++cnt;
	if (l == r) return g[l].pb({ 0, t[x]});
	bd(l, mid, ls(x)), bd(mid + 1, r, rs(x));
	g[t[ls(x)]].pb({0, t[x]}), g[t[rs(x)]].pb({0, t[x]});
}
void add(int l, int r, int ml, int mr, int u, int x) {
	if (ml <= l && r <= mr) return g[t[x]].pb({ 0, u });
	ml <= mid && (add(l, mid, ml, mr, u, ls(x)), 1), mr > mid && (add(mid + 1, r, ml, mr, u, rs(x)), 1);
}
void dij(int s, ll* d) {
	memset(d, 0x3f, (cnt + 1) * sizeof(ll)); d[s] = 0; q.push({ 0LL, s });
	while (q.size()) {
		int u = q.top().Y; ll k = q.top().X; q.pop();
		if (k > d[u]) continue;
		for (pli v : g[u]) if (d[v.Y] > d[u] + v.X) d[v.Y] = d[u] + v.X, q.push({ d[v.Y], v.Y });
	}
}
ll d[3][maxn << 3];
int main() {
	scanf("%d%d", &n, &k); cnt = n; bd(1, n, 1);
	rep(i, 1, k) scanf("%d%lld%d%d", &c[i], &p[i], &a[i], &b[i]), g[++cnt].pb({ p[i], c[i] }), add(1, n, a[i], b[i], cnt, 1);
	dij(1, d[0]), dij(n, d[1]);
	rep(i, 1, cnt) g[cnt + 1].pb({ d[0][i] + d[1][i], i}); dij(cnt + 1, d[2]);
	rep(i, 1, n) printf("%lld\n", d[2][i] > 1e15 ? -1LL : d[2][i]);
	return 0;
}
```
