# 题目性质分析

首先我们一定会贪心地让深度更小的节点存活。考虑一个节点 $u$ 在什么情况会存活，记 $S_i=\sum_{j=1}^{i} v_j$，$b_{min}=\min_{i=1}^{t} S_i$，那么如果 $a_x+b_{min} \ge 0$ 时 $u$ 存活，所以如果 $b_{min} \ge 0$，序列权值为 $n$，否则我们每次只让当前点保留 $-b_{min}$ 的能量，其余能量下穿给后代。

这道题还有一个时间的限制，如果某时刻 $S_i<0$，那么所有没有能量的节点直接全部死亡。记 $dep_u$ 为 $u$ 的深度（$dep_1=0$），$id$ 为第一个 $S_i<0$ 的 $i$，那么如果 $i<dep_u$ 则 $u$ 一定会死亡。

所以一个序列的权值只与 $id$ 和 $b_{min}$ 相关，于是我们将题目转化为了一个序列计数题。

# 计数

考虑把序列分为 $1 \sim id$ 和 $id+1 \sim len$ 两段计数。

## 第一段

设 $f_{i,j}$ 表示 $\forall p \in [1,i),S_p \ge 0 \land S_i<0$ 的序列数量。由于只有 $S_i<0$，所以我们设 $dp_{i,j}$ 表示 $\forall p \in [1,i],S_i \ge 0$，容易由 $dp$ 推得 $f$。

对 $dp$ 前缀和优化，时间复杂度 $O(mt^2)$。

## 第二段

由于两段互不影响，所以下文没有考虑 $1 \sim id$。

::::info[一个可能错误但也许有价值的想法]

记 $x$ 为最小的 $i$ 满足 $S_i=b_{min}$，考虑再将序列分为 $1 \sim x$ 和 $x+1 \sim len$ 两段。

第一段即求有多少个序列满足 $\forall p \in [1,len),S_p>S_{len}$。很明显直接求不好做，但是有个作者认为十分巧妙的转化：将序列整体加 $-S_{len}$（第 $0$ 位也一起加），那么此时有 $\forall p \in[0,len),S_p>0 \land S_{len}=0 \land S_{0}=-S_{len}$。所以统计原序列个数即统计满足 $\forall p \in [1,len),0<S_i<S_{len}$，与上文的 $dp$ 十分相似，就是把 `>=0` 改为了 `>0`，可用同种方法求解。记在 $g$ 数组里。

第二段易用 $dp$ 直接求出，记在 $h$ 数组里。

但是这样我们还需要多一个卷积的形式合并 $g$ 和 $h$，所以直接暴力时间复杂度是 $O(m^2t^3)$，可以获得 60 分，作者想了好几天还是不会优化。整除分块后不知道为什么反而更慢（应该是常数更大了）。

::::info[直接暴力代码]

```cpp
#include <bits/stdc++.h>
#define ll long long
#define eb emplace_back
using namespace std;

const int maxn = 2e5 + 5, maxt = 505;
const int maxm = 55, maxv = 5e4 + 5;
const ll mod = 998244353;

int n, m, t, k, buc[maxn];
vector <int> e[maxn];
ll dp[maxv], f[maxt][maxm], g[maxt][maxv], h[maxt];
ll ps[maxv];

/*

在长度为 i 的序列中： 
dp[j] : 每个前缀和都 >= 0 且 sum = j
f[i][j] : 每个真前缀和都 >= 0 且 sum = -j
g[i][j] : 每个真前缀和都 > sum = -j，即每个前缀都 > 0 且 sum = j
h[i] : 每个前缀和都 >= 0

*/

void dfs(int x, int fa, int dep) {
	buc[dep]++;
	for(int y : e[x]) if(y != fa) dfs(y, x, dep + 1);
}

inline void add(ll &res, ll a, ll b) {
	res = a + b;
	if(res > mod) res -= mod;
}

inline void del(ll &res, ll a, ll b) {
	res = a - b;
	if(res < 0) res += mod;
}

int main() {
	scanf("%d%d%d%d", &n, &m, &t, &k);
	int u, v;
	for(int i = 1; i < n; i++) {
		scanf("%d%d", &u, &v);
		e[u].eb(v), e[v].eb(u);
	}
	dfs(1, 0, 0);
	for(int i = 1; i <= n; i++) buc[i] += buc[i - 1];
	int v0 = m * t, v1 = 2 * m * t;
	dp[v0] = h[0] = 1;
	for(int i = v0; i <= v1; i++) ps[i] = 1;
	for(int i = 1; i <= t; i++) {
		for(int j = v0 - m; j < v0; j++) f[i][v0 - j] = ps[min(j + m, v1)];
		for(int j = v0; j <= v1; j++) del(dp[j], ps[min(j + m, v1)], ps[max(j - m, v0) - 1]);
		for(int j = v0; j <= v1; j++) add(ps[j], ps[j - 1], dp[j]);
		h[i] = ps[v1];
	}
	ps[v0] = 0;
	for(int i = v0 + 1; i <= v1; i++) {
		if(i <= v0 + m) g[1][i] = 1;
		ps[i] = ps[i - 1] + g[1][i];
	}
	for(int i = 2; i <= t; i++) {
		for(int j = v0 + 1; j <= v1; j++) del(g[i][j], ps[min(j + m, v1)], ps[max(j - m - 1, v0)]);
		for(int j = v0 + 1; j <= v1; j++) add(ps[j], ps[j - 1], g[i][j]);
	}
	ll ans = h[t] * n % mod;
	for(int i = 1; i <= t; i++) {
		for(int j = 1; j <= m; j++) {
			ll res = h[t - i] * min(buc[i], k / j) % mod;
			for(int l = i + 1; l <= t; l++) {
				int lim = (l - i) * m;
				for(int p = 1; p <= lim; p++)
					res = (res + g[l - i][v0 + p] * h[t - l] % mod * min(buc[i], k / (j + p))) % mod;
			}
			ans = (ans + res * f[i][j]) % mod;
		}
	}
	printf("%lld\n", ans);
	return 0;
}
```

::::

正确的想法应该直接统计第二段，记 $g_{i,j}$ 表示长度为 $i$ 满足 $b_{min}=j$ 的序列个数。

~~根据题解~~ 有个神秘的 trick：求前缀和的最大值或最小值应倒着枚举。

~~然后我就会了~~ 然后就用求 $f$ 的类似方法做，加上前缀和优化可做到 $O(mt^2)$。

# 优化

记 $buc_i$ 表示有多少个点的深度小于等于 $i$。先将答案式子列出来：

$$g_{t,0} \times n+\sum_{i=1}^{t} \sum_{j=1}^{m} \sum_{l=1}^{\min(mt,k)} f_{i,j} \times g_{t-i,l} \times \min(buc_i,\lfloor \frac{k}{j+l} \rfloor)$$

直接暴力是 $O(m^2t^2)$，像我这种超级常数怪是过不去的，但是我们发现式子里有 $\lfloor \frac{k}{j+l} \rfloor$，于是直接整除分块，时间复杂度变为 $O(mt \sqrt{mt})$。

::::success[代码]

```cpp
#include <bits/stdc++.h>
#define ll long long
#define eb emplace_back
using namespace std;

const int maxn = 2e5 + 5, maxm = 55, maxt = 505, maxv = 25e3 + 5;
const ll mod = 998244353;

int n, m, t, k, buc[maxn];
vector <int> e[maxn];
ll dp[maxv], ps[maxv], f[maxt][maxm];
ll g[maxt][maxv], psg[maxt][maxv];

void dfs(int x, int fa, int dep) {
	buc[dep]++;
	for(int y : e[x]) if(y != fa) dfs(y, x, dep + 1);
}

inline void getadd(ll &res, ll a, ll b) {
	res = a + b;
	if(res > mod) res -= mod;
}

inline void getdel(ll &res, ll a, ll b) {
	res = a - b;
	if(res < 0) res += mod;
}

int main() {
	scanf("%d%d%d%d", &n, &m, &t, &k);
	int u, v;
	for(int i = 1; i < n; i++) {
		scanf("%d%d", &u, &v);
		e[u].eb(v), e[v].eb(u);
	}
	dfs(1, 0, 0);
	for(int i = 1; i <= n; i++) buc[i] += buc[i - 1];
	int lim = t * m;
	for(int i = 0; i <= lim; i++) ps[i] = 1;
	for(int i = 1; i <= t; i++) {
		for(int j = 1; j <= m; j++) f[i][j] = ps[m - j];
		for(int j = 0; j <= lim; j++) {
			int r = min(j + m, lim), l = j - m - 1;
			if(l < 0) dp[j] = ps[r];
			else getdel(dp[j], ps[r], ps[l]);
		}
		ps[0] = dp[0];
		for(int j = 1; j <= lim; j++) getadd(ps[j], ps[j - 1], dp[j]);
	}
	g[0][0] = 1;
	for(int i = 0; i <= lim; i++) psg[0][i] = 1;
	for(int i = 1; i <= t; i++) {
		for(int j = 0; j <= m; j++) getadd(g[i][0], g[i][0], g[i - 1][j] * (m - j + 1) % mod);
		for(int j = 1; j <= lim; j++) {
			int r = min(j + m, lim), l = j - m - 1;
			if(l < 0) g[i][j] = psg[i - 1][r];
			else getdel(g[i][j], psg[i - 1][r], psg[i - 1][l]);
		}
		psg[i][0] = g[i][0];
		for(int j = 1; j <= lim; j++) getadd(psg[i][j], psg[i][j - 1], g[i][j]);
	}
	ll ans = g[t][0] * n % mod;
	lim = min(lim, k);
	for(int i = 1; i <= t; i++) {
		for(int j = 1; j <= m; j++) {
			ll res = g[t - i][0] * min(buc[i], k / j) % mod;
			for(int l = j + 1, r; l <= lim; l = r + 1) {
				r = min(k / (k / l), lim);
				ll sumg; getdel(sumg, psg[t - i][r - j], psg[t - i][l - j - 1]);
				getadd(res, res, sumg * min(buc[i], k / l) % mod);
			}
			getadd(ans, ans, res * f[i][j] % mod);
		}
	}
	printf("%lld\n", ans);
	return 0;
}
```

::::
