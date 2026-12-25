说 dp 没有前途的都是 dp 黑子，dp 要勇夺最短解和最优解了怎么说。

我们发现，这个路径的形态形如：先走一圈，然后把 $k$ 条点不相交的祖先-儿子链跳过。我们解决后者的最大值即可。

直接 dp。设 $dp_{u,i}$ 表示 $u$ 子树内选了 $i$ 条链的最大值。对 $u$ 的儿子 $v$ 逐个合并时，我们按照 $u\to v$ 的边权 $w$ 从大到小合并。有两种转移：

- 放弃前面选的所有东西，在当前子树选链。
- 或者在前面的基础上在当前子树选链。

也就是说，当 $dp_u$ 要合并上 $dp_v$ 时，会做这样两个转移：

- $dp_u$ 与 $dp_v$ 做 $(\max,+)$ 卷积，转移到 $dp_u$。
- $dp_v+w$ 转移到 $dp_u$。

两个操作都不会影响凸性，因此每个点的 $dp$ 值都是上凸的。套路地用堆维护 $dp$ 的差分数组，做 $(\max,+)$ 卷积时直接把两个堆并起来就好了。棘手的是第二个转移，不过可以发现：如果假设 $dp_{u,0}=w$，那么这一步会在卷积时直接解决。于是我们可以这样：

- 将 $dp_{u,0}$ 加上 $w$。
- 将 $dp_u,dp_v$ 合并。
- 再将 $dp_{u,0}$ 减去 $w$。

由于合并过程中 $w$ 是单调不增的，因此任何时刻 $dp$ 也是凸的。至此问题解决，用任意可并堆维护即可。时间复杂度 $\mathcal{O}(n\log n)$。

:::info[Code?]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 5e5 + 10;

struct node { int l, r; ll x; } t[MAXN]; int rt[MAXN], tot;

int merge(int u, int v) {
	if (!u || !v) return u | v;
	if (t[u].x < t[v].x) swap(u, v);
	t[u].r = merge(t[u].r, v), swap(t[u].l, t[u].r);
	return u;
}

vector<pair<int, int>> g[MAXN];

void dfs(int u, int f = 0) {
	sort(g[u].begin(), g[u].end(),
		[](const auto &x, const auto &y) { return x.second > y.second; });
	for (auto _ : g[u]) {
		int v = _.first, w = _.second;
		if (v == f) continue; dfs(v, u);
		if (rt[u]) t[rt[u]].x -= w;
		rt[u] = merge(rt[u], rt[v]);
		if (rt[u]) t[rt[u]].x += w;
	}
	if (!rt[u]) rt[u] = ++tot;
}

int n, m; ll sum;

int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, u, v, w; i < n; i++) {
		scanf("%d%d%d", &u, &v, &w), sum += w;
		g[u].emplace_back(v, w), g[v].emplace_back(u, w);
	}
	sum <<= 1, dfs(1);
	for (int u = rt[1]; m--; ) printf("%lld\n", sum -= t[u].x), u = merge(t[u].l, t[u].r);
}
```
:::

不不不，这样你就满足了吗？我们重温一下 dp 式子后，可以发现：我们竟然从始至终都只关心最大的斜率！其他斜率只是朴素地参与排序罢了。于是，我们甚至只需要记录每个位置的斜率最大值，其它斜率扔进一个数组排序即可。这样就做到排序外线性了！而且非常短！

:::info[Code!]{open}
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 5e5 + 10;

vector<pair<int, int>> g[MAXN]; ll dp[MAXN], f[MAXN]; int tp;

void dfs(int u, int fa = 0) {
	sort(g[u].begin(), g[u].end(),
		[](const auto &x, const auto &y) { return x.second > y.second; });
	for (auto _ : g[u]) {
		int v = _.first, w = _.second;
		if (v == fa) continue; dfs(v, u);
		if (dp[u] <= 0) { dp[u] = dp[v] + w; continue; }
		if ((dp[u] -= w) < dp[v]) swap(dp[u], dp[v]);
		dp[u] += w, f[++tp] = dp[v];
	}
}

int n, m; ll sum;

int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, u, v, w; i < n; i++) {
		scanf("%d%d%d", &u, &v, &w), sum += w;
		g[u].emplace_back(v, w), g[v].emplace_back(u, w);
	}
	sum <<= 1, dfs(1), f[++tp] = dp[1];
	sort(f + 1, f + tp + 1, greater<ll>());
	for (int i = 1; i <= m; i++) printf("%lld\n", sum -= f[i]);
}
```
:::

还能再给力一点吗？可以！观察到我们只需要给每个点的出边进行排序，那么为啥不直接先对所有边排序再加进去呢？这样排序可以直接全部换为基数排序，那么时间复杂度可以视为 $\mathcal{O}(n)$。轻松拿下最优解！目前主播卡到 [468ms](https://www.luogu.com.cn/record/295675840)。

:::info[Code.]{open}
```cpp
#include <bits/stdc++.h>

using namespace std;

// using ikaleio fast IO

typedef unsigned uint;
typedef unsigned long long ull;

const int MAXN = 5e5;

struct node {
	uint v, w, nxt;
	node(uint v = 0, uint w = 0, uint nxt = 0) : v(v), w(w), nxt(nxt) {}
} e[MAXN << 1]; uint head[MAXN], tot;

inline 
void add(uint u, uint v, uint w) {
	e[++tot] = node(v, w, head[u]), head[u] = tot;
	e[++tot] = node(u, w, head[v]), head[v] = tot;
}

ull dp[MAXN + 1], f[MAXN]; uint tp;

void dfs(uint u, uint fa = 0) {
	for (uint _ = head[u]; _; _ = e[_].nxt) {
		uint v = e[_].v, w = e[_].w;
		if (v == fa) continue; dfs(v, u);
		if (!dp[u]) { dp[u] = dp[v] + w; continue; }
		if ((dp[u] -= w) < dp[v]) swap(dp[u], dp[v]);
		dp[u] += w, f[tp++] = dp[v];
	}
}

uint n, m, U[MAXN], V[MAXN], W[MAXN]; ull sum;

uint id[MAXN], cnt0[65536], cnt16[65536];

inline 
void sort_32(uint* a, uint n) {
	memset(cnt0, 0, sizeof cnt0);
	memset(cnt16, 0, sizeof cnt16);
	static uint b[MAXN];
	for (uint i = 0; i < n; i++) {
		uint x = W[i];
		++cnt0[x & 65535];
		++cnt16[x >> 16 & 65535];
	}
	for (uint i = 1; i < 65536; i++) {
		cnt0[i] += cnt0[i - 1];
		cnt16[i] += cnt16[i - 1];
	}
#define RADIX_SCATTER_U32(A, B, C, D, E) \
	{ \
		uint p = n >> 3, *k = (A) + n - 1; \
		while (p--) { \
			(B)[--(C)[W[k[0]] >> D & E]] = k[0]; \
			(B)[--(C)[W[k[-1]] >> D & E]] = k[-1]; \
			(B)[--(C)[W[k[-2]] >> D & E]] = k[-2]; \
			(B)[--(C)[W[k[-3]] >> D & E]] = k[-3]; \
			(B)[--(C)[W[k[-4]] >> D & E]] = k[-4]; \
			(B)[--(C)[W[k[-5]] >> D & E]] = k[-5]; \
			(B)[--(C)[W[k[-6]] >> D & E]] = k[-6]; \
			(B)[--(C)[W[k[-7]] >> D & E]] = k[-7]; \
			k -= 8; \
		} \
		switch (n & 7) { \
		case 7: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		case 6: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		case 5: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		case 4: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		case 3: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		case 2: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		case 1: (B)[--(C)[W[*k] >> D & E]] = *k, --k; \
		} \
	}
	RADIX_SCATTER_U32(a, b, cnt0, 0, 65535);
	RADIX_SCATTER_U32(b, a, cnt16, 16, 65535);
#undef RADIX_SCATTER_U32
}

uint cnt32[65536], cnt48[65536];

inline
void sort_64(ull* a, uint n) {
	memset(cnt0, 0, sizeof cnt0);
	memset(cnt16, 0, sizeof cnt16);
	memset(cnt32, 0, sizeof cnt32);
	memset(cnt48, 0, sizeof cnt48);
	static ull b[MAXN];
	for (uint i = 0; i < n; i++) {
		ull x = a[i];
		++cnt0[x & 65535];
		++cnt16[x >> 16 & 65535];
		++cnt32[x >> 32 & 65535];
		++cnt48[x >> 48 & 65535];
	}
	for (uint i = 65535; i; i--) {
		cnt0[i - 1] += cnt0[i];
		cnt16[i - 1] += cnt16[i];
		cnt32[i - 1] += cnt32[i];
		cnt48[i - 1] += cnt48[i];
	}
#define RADIX_SCATTER_U64(A, B, C, D, E) \
	{ \
		uint p = n >> 3; ull *k = (A) + n - 1; \
		while (p--) { \
			(B)[--(C)[k[0] >> D & E]] = k[0]; \
			(B)[--(C)[k[-1] >> D & E]] = k[-1]; \
			(B)[--(C)[k[-2] >> D & E]] = k[-2]; \
			(B)[--(C)[k[-3] >> D & E]] = k[-3]; \
			(B)[--(C)[k[-4] >> D & E]] = k[-4]; \
			(B)[--(C)[k[-5] >> D & E]] = k[-5]; \
			(B)[--(C)[k[-6] >> D & E]] = k[-6]; \
			(B)[--(C)[k[-7] >> D & E]] = k[-7]; \
			k -= 8; \
		} \
		switch (n & 7) { \
		case 7: (B)[--(C)[*k >> D & E]] = *k, --k; \
		case 6: (B)[--(C)[*k >> D & E]] = *k, --k; \
		case 5: (B)[--(C)[*k >> D & E]] = *k, --k; \
		case 4: (B)[--(C)[*k >> D & E]] = *k, --k; \
		case 3: (B)[--(C)[*k >> D & E]] = *k, --k; \
		case 2: (B)[--(C)[*k >> D & E]] = *k, --k; \
		case 1: (B)[--(C)[*k >> D & E]] = *k, --k; \
		} \
	}
	RADIX_SCATTER_U64(a, b, cnt0, 0, 65535);
	RADIX_SCATTER_U64(b, a, cnt16, 16, 65535);
	RADIX_SCATTER_U64(a, b, cnt32, 32, 65535);
	RADIX_SCATTER_U64(b, a, cnt48, 48, 65535);
#undef RADIX_SCATTER_U64
}

int main() {
	io.read(n, m);
	for (uint i = 0; i < n - 1; i++) io.read(U[i], V[i], W[i]), sum += W[i];
	for (uint i = 0; i < n - 1; i++) id[i] = i; sort_32(id, n - 1);
	for (uint i = 0; i < n - 1; i++) add(U[id[i]], V[id[i]], W[id[i]]);
	sum <<= 1, dfs(1), f[tp++] = dp[1], sort_64(f, tp);
	for (uint i = 0; i < m; i++) io.writeln(sum -= f[i]);
}
```
:::
