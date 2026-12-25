记 $dis_{a, b}$ 表示城市 $a$ 与城市 $b$ 之间的路径长度。

先考虑一个简化问题：把城市 $b$ 是城市 $a$ 可达的定义为 $dis_{a, b} \le c_b$，求可达城市 $X$ 与可达城市 $Y$ 的城市的数量和。

此时对于一个城市 $u$ 有：

- 在 $c_u < \min(dis_{X, u}, dis_{Y, u})$ 时，对答案没有贡献。
- 在 $\min(dis_{X, u}, dis_{Y, u}) \le c_u < \max(dis_{X, u}, dis_{Y, u})$ 时，对答案有 $1$ 的贡献。
- 在 $\max(dis_{X, u}, dis_{Y, u}) \le c_u$ 时，对答案有 $2$ 的贡献。

也就是城市 $u$ 可以花费 $0$ 的代价，对答案没有贡献；可以花费 $\min(dis_{X, u}, dis_{Y, u})$ 的代价，对答案有 $1$ 的贡献；然后可以再花费 $\max(dis_{X, u}, dis_{Y, u}) - \min(dis_{X, u}, dis_{Y, u})$ 的代价，对答案再有 $1$ 的贡献。要在花费不超过 $K$ 的前提下使答案最大。

这个看着就很能做，假设已经会了这个的做法，先把原问题中路径上每个点都要满足条件的限制加上。

看下面这个图（$0$ 号节点是 $X$，$4$ 号节点是 $Y$）。

![我是一张图](https://cdn.luogu.com.cn/upload/image_hosting/rcrtg894.png)

分 $A$、$B$、$C$ 三个部分考虑。

先看左侧的 $A$ 部分。若一个点 $u$ 的 $c_u$ 满足条件，则在 $u$ 到 $X$ 的路径上的每个点 $v$ 的 $c_v$ 一定是满足条件的。

因为 $v$ 在 $u$ 到 $X$ 的路径上，所以 $dis_{X, v} < dis_{X, u}$，$dis_{Y, v} < dis_{Y, u}$，如果 $c_u$ 满足条件而 $c_v$ 不满足条件的话，就不如让 $c_v$ 满足条件而 $c_u$ 不满足条件，这样花费的代价不会更大，答案不会更劣。

这时如果直接做上面那个简化的问题，那么如果一个点 $u$ 的 $c_u$ 满足条件，则它到 $X$ 路径上的每个点都满足条件，所以和原问题等价的。

对于右侧的 $A$ 部分也是同理。

再看 $B$ 部分。若一个点 $u$ 的 $c_u$ 满足条件，则在 $u$ 到 $X$、$Y$ 之间的链的路径上的每个点 $v$ 的 $c_v$ 一定是满足条件的。这部分的原因和 $A$ 部分差不多。直接做简化的问题也是和原问题等价的。

最后看 $C$ 部分。这部分就不能直接做简化的问题了。因为有可能出现满足 $c_u \le dis_{X, u}$ 的点是 $X$ 开始的较长的一段连续的点，满足 $c_u \le dis_{Y, u}$ 的点是 $Y$ 开始较短的一段后缀和满足 $c_u \le dis_{X, u}$ 的几个点，然后就寄了。就比如下面这张图（$0$ 号节点是 $X$，$4$ 号节点是 $Y$，每个点 $u$ 上方的值是 $dis_{X, u}$，下方的是 $dis_{Y, u}$）：

![我是下面这张图](https://cdn.luogu.com.cn/upload/image_hosting/yzwugg5v.png)

当 $K = 13$ 时，如果直接做简化的问题，每个点的 $c$ 依次为：$[0, 2, 11, 0, 0]$，答案为 $5$。而真正的 $c$ 是：$[0, 2, 9, 0, 0]$，答案为 $4$。问题出在简化的问题认为 $c_2 = 11$ 时 $2$ 号节点对答案有 $2$ 的贡献，而事实上只有 $1$ 的贡献，因为虽然 $dis_{Y, 2} \le c_2 = 11$，但是 $3$ 号节点 $c_3 = 0 < dis_{Y, 3} = 10$，不满足条件。

为了解决出现的问题，我们可以找到一个 $mid$ 使得 $mid$ 左边的每个点 $u$ 都有 $dis_{X, u} \le dis_{Y, u}$，$mid$ 右边的每个点 $v$ 都有 $dis_{X, v} \ge dis_{Y, v}$。

因为满足 $dis_{X, u} \le c_u$ 的点一定是一段连续的点，满足 $dis_{Y, u} \le c_u$ 的点也是一段连续的。这时可以发现，所以有，满足 $dis_{X, u} \le c_u$ 的点和满足 $dis_{Y, u} \le c_u$ 的点，要么都跨过 $mid$，要么都不跨过 $mid$。

这个因为你不妨设满足 $dis_{X, u} \le c_u$ 的点跨过了 $mid$ 但满足 $dis_{Y, u} \le c_u$ 的点没跨过 $mid$，那么你一定可以让每个跨过 $mid$ 的点 $u$ 不满足 $dis_{X, u} \le c_u$，对应的让一个 $mid$ 的 $Y$ 侧的点 $v$ 满足 $dis_{Y, v} \le c_v$ 使得答案不会更劣。

然后分类讨论一下：

- 若都不跨过 $mid$，所以每个点 $u$ 只会在 $c_u \ge \min(dis_{X, u},dis_{Y, u})$ 时有 $1$ 的贡献，不会产生 $2$ 的贡献。这部分直接按 $\min(dis_{X, u},dis_{Y, u})$ 排序然后贪心选就行。
- 若都跨过 $mid$，先强制链上每个点的 $c_u = \min(dis_{X, u},dis_{Y, u})$，然后做简化问题就行。

最后就转化成了这样的问题：有两类物品，第一类会花费 $x$ 的代价，产生 $1$ 的贡献，称之为物品 $x$；第二类会先花费 $x$ 的代价，产生 $1$ 的贡献，可以再花费 $y - x$ 的代价，再产生 $1$ 的贡献，称之为物品 $(x, y - x)$。要求在代价小于等于 $K$ 的情况下最大的贡献。

可以对第二类物品下手：若 $y - x \ge x$，则这个物品 $(x, y - x)$ 可以拆成两个第一类物品：物品 $x$ 和物品 $y - x$。然后所有的第二类物品就都有 $x < y - x$ 了。

对于第一类物品来说，选的一定是排序后的一段前缀。这个是显然的。

对于第二类物品来说，选的一定是按 $y$ 排序后的一段前缀，和至多 $1$ 个物品的 $x$。

因为假设有物品 $(x_1, y_1 - x_1)$ 和物品 $(x_2, y_2 - x_2)$，你选了 $x_1$ 和 $x_2$。不妨设 $x_1 \le x_2$，那么有 $y_1 - x_1 \le x_1 \le x_2$，所以换成只选物品 $(x_1, y_1 - x_1)$ 一定不会更劣，一直换就能至多只选一个物品的 $x$。

所以这部分可以双指针做：枚举选的第一类物品的长度，然后求出最大的选第二类物品的长度，每次取个 $\max$ 就行。

$dis_{X, u}$ 和 $dis_{Y, u}$ 可以 dfs 或 bfs 求。

时间复杂度 $O(n \log n)$。

代码：

```cpp
#define fir first
#define sec second

typedef long long ll;
typedef pair<int, int> pii;
typedef pair<ll, ll> pll;
typedef vector<pii> vpii;
typedef vector<ll> vll;
typedef vector<pll> vpll;

template<typename T> T cmax(T &a, T b) { return a = max(a, b); }
template<typename T> T cmin(T &a, T b) { return a = min(a, b); }

const int MAXN = 2e5 + 9;
const ll INF = 2e18;
int n, x, y; ll k;
vpii G[MAXN];
ll disx[MAXN], disy[MAXN];
vll c1; vpll c2, c;

void Bfs(int s, ll dis[]) {
	queue<int> q;
	q.emplace(s), dis[s] = 0;
	while (q.size()) {
		int u = q.front(); q.pop();
		for (auto _ : G[u]) {
			int v = _.fir, w = _.sec; if (dis[v] || v == s) continue;
			dis[v] = dis[u] + w, q.emplace(v);
		}
	}
	return;
}

int calc1(vll c) {
	sort(c.begin(), c.end());
	ll sum = 0; int ans = 0;
	for (auto i : c) if ((sum += i) <= k) ans ++;
	return ans;
}

int calc2(vll c1, vpll c2) {
	if (c2.empty()) return calc1(c1);
	vll mn; int ans = 0, ret = 0; ll sum1 = 0, sum2 = 0;
	sort(c1.begin(), c1.end()), sort(c2.begin(), c2.end(), [&](pll a, pll b) { return a.fir + a.sec < b.fir + b.sec; });
	for (auto _ : c2) mn.emplace_back(_.fir); mn.emplace_back(INF);
	for (int i = 0; i + 1 < mn.size(); i ++) cmin(mn[i], mn[i + 1]);
	int i = 0, j = -1; 
	while (j + 1 < c2.size() && sum2 + c2[j + 1].fir + c2[j + 1].sec <= k) sum2 += c2[++ j].fir + c2[j].sec, ret += 2;
	cmax(ans, (sum2 + mn[j + 1] > k ? ret : ret + 1));
	while (i < c1.size()) {
		sum1 += c1[i ++], ret ++; if (sum1 > k) break;
		while (j >= 0 && sum1 + sum2 > k) sum2 -= c2[j].fir + c2[j --].sec, ret -= 2;
		cmax(ans, (sum1 + sum2 + mn[j + 1] > k ? ret : ret + 1));
	}
	return ans;
} 

int max_score(int N, int X, int Y, long long K, std::vector<int> U, std::vector<int> V, std::vector<int> W) {
	n = N, x = X, y = Y, k = K;
	for (int i = 0; i < n; i ++) vpii().swap(G[i]), disx[i] = disy[i] = 0;
	vll().swap(c1), vpll().swap(c), vpll().swap(c2);
	int ans1 = 0, ans2 = 0; ll dis;
	for (int i = 0; i < U.size(); i ++) {
		int u = U[i], v = V[i], w = W[i];
		G[u].emplace_back(v, w), G[v].emplace_back(u, w);
	}
	Bfs(x, disx), Bfs(y, disy); dis = disx[y];
	for (int i = 0; i < n; i ++) if (disx[i] > disy[i]) swap(disx[i], disy[i]);
	for (int i = 0; i < n; i ++) c1.emplace_back(disx[i]);
	ans1 = calc1(c1); c1.clear();
	for (int i = 0; i < n; i ++) {
		if (disx[i] + disy[i] == dis) ans2 ++, k -= disx[i], c1.emplace_back(disy[i] - disx[i]);
		else if (disx[i] <= disy[i] - disx[i]) c1.emplace_back(disx[i]), c1.emplace_back(disy[i] - disx[i]);
		else c2.emplace_back(disx[i], disy[i] - disx[i]);
		if (k < 0) return ans1;
	}
	ans2 += calc2(c1, c2); 
	return max(ans1, ans2);
}
```
