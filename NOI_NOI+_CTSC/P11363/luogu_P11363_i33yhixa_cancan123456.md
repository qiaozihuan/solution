为什么又是赛后想出来的正解？？？

首先考虑 $k=1$。设 $e_1=(u,v)$，首先你得选个子树选条边走进去吧，比如我们选 $u$ 子树内的 $(u,w)$，然后有两种操作：

1. 深入 $w$ 的子树。
2. 看一看 $u$ 其余的邻边。

我们发现，因为我们只关心树的形态，而这两种操作其实没啥区别，先 1 操作能生成的树先 2 操作也行，反之亦然。

所以我们规定先把子树探索完再看相邻的边，然后设 $f_u$ 表示当前遍历到 $u$ 连向（未确定的）$u$ 子节点的一条边，将 $u$ 子树遍历完有多少种方案，不难得到转移：

$$f_u=|\operatorname{son}(u)|!\prod_{v\in\operatorname{son}(u)}f_v$$

注意第一步先选 $u$ 子树和先选 $v$ 子树是一样的，没啥区别，所以直接算 $f_uf_v$ 就对了。

好考察一下我们刚刚建出来的树长什么样，对于 $u$ 不包含 $v$ 的所有子树中的子节点都是：

1. 有一条链串起来 $u$ 向所有子节点的边对应的节点。
2. $u$ 向父节点的边对应的节点连接到链的一个端点（不妨钦定是起点）。

所以我们考虑 $k=2$，不妨设 $v_{e_1},v_{e_2}$ 均不在从 $u_{e_1}$ 到 $u_{e_2}$ 的路径 $P$ 上。

那么我们考虑不在 $P$ 上的点，以 $e_1$ 和 $e_2$ 为起点的贡献一样，而每个在 $P$ 上的点 $u$，如果其度数为 $d_u$，画个图就发现贡献是 $(d_u-2)!$（可以理解为从在 $P$ 上的一条出边开始到另一条出边结束）。

> 考场上推出了这个做法写挂了，考后一遍过样例 4。

现在我们考虑容斥，设 $f(S)$ 为能被每一个 $S$ 中的边生成的树的数量，答案变为：

$$\sum_{\varnothing\ne S\subseteq[1,k]}(-1)^{|S|+1}f(S)$$

现在考虑怎么算 $f(S)$，首先如果 $S$ 不在一条路径上，$f(S)=0$：取 $S$ 的虚树，一定存在一个度数 $\ge3$ 的点，则这个点的邻边的顺序无论怎么安排都会出现矛盾。

现在，如果 $|S|\ge3$，那么这个 $f(S)$ 的贡献会被容斥成 $0$，所以我们只需要考虑 $|S|=1$ 和 $|S|=2$。

$|S|=1$ 的贡献就是 $k\cdot\prod_{u=1}^n(d_u-1)!$，好算。

考虑 $|S|=2$，设树上完全包含两条 $|S|$ 中的边的路径去掉端点构成路径 $P$（可能为空，此时 $S$ 中两条边共用端点），则 $f(S)=\prod_{u\notin P}(d_u-1)!\prod_{u\in P}(d_u-2)!$。

由于我们只想关注 $P$ 上的顶点，我们将 $f(S)$ 写成 $\prod_{u=1}^n(d_u-1)!\cdot\prod_{u\in P}\dfrac1{d_u-1}$，然后写个换根 DP 就做完了。

```cpp
#include <cstdio>
#include <vector>
using namespace std;
typedef long long ll;
const int N = 100005;
const ll mod = 1000000007, inv2 = 500000004;
ll fac[N], inv[N], cnt[N];
vector < pair < int, int > > G[N];
int u[N], v[N], d[N];
bool vis[N];
ll f[N], cur[N];
void dfs1(int u, int fa) {
	f[u] = 0;
	for (pair < int, int > edge : G[u]) {
		int v = edge.first, id = edge.second;
		if (v != fa) {
			dfs1(v, u);
			if (vis[id]) {
				f[u]++;
			} else {
				f[u] += f[v];
				cur[u] = (cur[u] + cnt[u] * f[v]) % mod;
			}
		}
	}
	f[u] = f[u] % mod * inv[d[u] - 1] % mod;
}
void dfs2(int u, int fa, int fa_id, ll g_fa) {
	ll g_u;
	if (vis[fa_id]) {
		g_u = (f[u] + inv[d[u] - 1]) % mod;
	} else {
		g_u = (f[u] + g_fa * inv[d[u] - 1]) % mod;
	}
	for (pair < int, int > edge : G[u]) {
		int v = edge.first, id = edge.second;
		if (v != fa) {
			ll g_v;
			if (vis[id]) {
				g_v = (g_u - inv[d[u] - 1] + mod) % mod;
			} else {
				g_v = (g_u - f[v] * inv[d[u] - 1] % mod + mod) % mod;
			}
			if (!vis[id]) {
				cur[v] = (cur[v] + cnt[v] * g_v) % mod;
			}
			dfs2(v, u, id, g_v);
		}
	}
}
int main() {
	fac[0] = fac[1] = inv[1] = 1;
	for (int i = 2; i < N; i++) {
		fac[i] = fac[i - 1] * i % mod;
		inv[i] = inv[mod % i] * (mod - mod / i) % mod;
	}
	int T;
	scanf("%*d %d", &T);
	for (int n, k; T != 0; T--) {
		scanf("%d %d", &n, &k);
		for (int i = 1; i < n; i++) {
			scanf("%d %d", &u[i], &v[i]);
			G[u[i]].push_back(make_pair(v[i], i));
			G[v[i]].push_back(make_pair(u[i], i));
			vis[i] = false;
		}
		for (int u = 1; u <= n; u++) {
			d[u] = G[u].size();
			cnt[u] = 0;
		}
		for (int e, i = 1; i <= k; i++) {
			scanf("%d", &e);
			vis[e] = true;
		}
		for (int u = 1; u <= n; u++) {
			for (pair < int, int > edge : G[u]) {
				if (vis[edge.second]) {
					cnt[u]++;
				}
			}
		}
		ll val = 1;
		for (int u = 1; u <= n; u++) {
			val = val * fac[d[u] - 1] % mod;
		}
		ll part1 = val * k % mod;
		ll sum = 0;
		for (int u = 1; u <= n; u++) {
			sum += cnt[u] * (cnt[u] - 1) % mod * inv[d[u] - 1] % mod;
			cur[u] = 0;
		}
		sum %= mod;
		dfs1(1, 0);
		dfs2(1, 0, 0, 0);
		for (int u = 1; u <= n; u++) {
			sum = (sum + cur[u] * inv[d[u] - 1]) % mod;
		}
		ll part2 = sum * val % mod * inv2 % mod;
		printf("%lld\n", (part1 - part2 + mod) % mod);
		for (int u = 1; u <= n; u++) {
			G[u].clear();
		}
	}
	return 0;
}
```

诸位，省选再见。
