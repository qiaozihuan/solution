容易发现猫猫从 $k$ 节点跳到子树里就不能跳回 $k$ 了。

对于 $k$ 往哪里跳进行决策。不难得知在 $k$ 的一个儿子的子树内放大于一个障碍是不优的。所以可以钦定一个儿子，堵上其他的儿子，然后跳到这个子树中的最大值所在的位置。

记 $dp_k$ 表示当前在 $k$，将来能跳出的最大价值。你获得了一个 $O(n^2)$ 的暴力点分治。

发现从 $k$ 能跳到的位置（或者说 $k$ 为分治中心的点分树）是确定好的：仅保留权值 $\leq k$ 且的点后，与 $k$ 连通的点构成的子图（树）。

于是可以考虑时间倒流，用并查集维护每个点的点分树。在合并子树的过程中更新 $dp$ 即可。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <cmath>
#include <ctype.h> 
#include <vector>
#include <numeric>

char _ST_;

//#define ll long long
//#define inf 0x3f3f3f3f
#define int long long
#define inf 0x3f3f3f3f3f3f3f3f
#define pii std::pair <int, int>
#define mkp std::make_pair
#define fi first
#define se second
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define gline debug("now is #%d\n", __LINE__)

int read()
{
	int x = 0, f = 1;
	char c = getchar();
	for(; !isdigit(c); c = getchar()) if(c == '-') f = -1;
	for(;  isdigit(c); c = getchar()) x = (x << 3) + (x << 1) + (c ^ 48);
	return x * f;
}

void ckmax(int &x, int y) { x = x > y ? x : y; }
void ckmin(int &x, int y) { x = x < y ? x : y; }

//#define mod 998244353
#define mod 1000000007
void plus_(int &x, int y) { x = x + y >= mod ? x + y - mod : x + y; }
void mul_(int &x, int y) { x = 1ll * x * y % mod; }
int pls(int x, int y) { return x + y >= mod ? x + y - mod : x + y; }
int ml(int x, int y) { return 1ll * x * y % mod; }
int ksm(int a, int b) { int res = 1; for(; b; b >>= 1, mul_(a, a)) if(b & 1) mul_(res, a); return res; }

#define N 200010
int n;
int p[N];
int h[N], e[N << 1], ne[N << 1], idx = -1;
void add_edge(int x, int y) { ne[++idx] = h[x]; h[x] = idx; e[idx] = y; }
void add(int x, int y) { add_edge(x, y); add_edge(y, x); }
namespace LCA
{
	int top[N], dep[N], sz[N], hson[N], fa[N];
	void dfs1(int k, int f, int deep)
	{
		fa[k] = f, dep[k] = deep, sz[k] = 1;
		for(int i = h[k]; ~i; i = ne[i])
		{
			int nx = e[i]; if(nx == f) continue;
			dfs1(nx, k, deep + 1); sz[k] += sz[nx];
			if(sz[nx] > sz[hson[k]]) hson[k] = nx;
		}
	}
	void dfs2(int k, int tp)
	{
		top[k] = tp;
		if(hson[k]) dfs2(hson[k], tp);
		for(int i = h[k]; ~i; i = ne[i])
		{
			int nx = e[i]; if(nx == fa[k] || nx == hson[k]) continue;
			dfs2(nx, nx); 
		} 
	}
	int lca(int x, int y)
	{
		for(; top[x] != top[y]; x = fa[top[x]]) if(dep[top[x]] < dep[top[y]]) x ^= y ^= x ^= y;
		return dep[x] < dep[y] ? x : y;
	}
	int dis(int x, int y) { return dep[x] + dep[y] - 2 * dep[lca(x, y)]; }
}
int dp[N], fa[N];
int Find(int x) { return x == fa[x] ? x : fa[x] = Find(fa[x]); }

char _ED_;
signed main()
{
	memset(h, idx = -1, sizeof(h));
	n = read();
	for(int i = 1; i <= n; i++) p[i] = read();
	for(int i = 1, x, y; i < n; i++) x = read(), y = read(), add(p[x], p[y]);
	LCA::dfs1(1, 0, 1);
	LCA::dfs2(1, 1);
	std::iota(fa + 1, fa + 1 + n, 1);
	for(int k = 1; k <= n; k++)
	{
		for(int i = h[k]; ~i; i = ne[i])
		{
			int nx = e[i];
			if(nx > k) continue;
			nx = Find(nx);
			ckmax(dp[k], dp[nx] + LCA::dis(k, nx));
			fa[nx] = k;
		}
	}
	printf("%lld\n", dp[n]);
	return 0;
}
```
