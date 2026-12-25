#### 题意
定义 $s$ 到 $t$ 必经的边为“桥”，桥的长度就是边的长度。最多可以做两次车，每次坐车最多只能坐 $q$ 个单位长度，可以在点或边的任意位置上下车。定义危险程度为不坐车过桥的总长。
### 如何判定桥
桥是必经边，因此设 $f_u$ 表示从 $s$ 到 $u$ 的路径数量，$g_u$ 表示从 $t$ 到 $u$ 的路径数量。

若 $(u,v,w)$ 为桥，$f_u \times g_v=f_t$。

方案数可能很大，想到哈希，我们可以取模，为了减小错误率，用两种模数。
### 求最小危险程度
很容易想到贪心尽可能缩小桥与桥之间的距离。桥是必经边，所以不用管，也就是说我们需要将非桥的边的边权和最小化，这条路径也就是 $s$ 到 $t$ 的最短路。那么思路进一步被推进，求在这条线段（也就是各条边拼起来的线段）上找两个长度为 $q$ 的连续区间，把这个区间里桥的总和减去。

定义 $ds_u$ 表示从 $s$ 到 $u$ 的线段中，最多坐一次车的最小危险和。$dt_u$ 同理。

可以用双指针扫描区间，然后把走不满的桥的边权减去。本题极其难的地方就是如何处理在边中间上下车以及边的下标问题。

接下来把视角转到从 $s$ 到 $t$ 的最短路上。

定义 $sum_i$ 表示最短路线中前 $i$ 条边的边权和，$sumw_i$ 表示最短路线中前 $i$ 条边中桥的边权和。对于 $ds_i$，我们用双指针扫描出最大的 $j$ 满足 $j \le i$ 且 $sum_i-sum_j \le q$，此时 $ds_i \gets sumw_j$，也就是在 $j$ 前面的桥都要走，$j$ 到 $i$ 之间的桥不用走，不算进去，因为是 $s$ 到 $i$，所以后面的不算进去。若第 $j$ 条边是桥， $ds_i \gets ds_i - (q-(sum_i-sum_j))$。由于 $ds_i$ 是前 $i$ 条边的答案，所以 $ds_i \gets \min(ds_i,ds_{i-1})$。

$dt_i$ 的处理大同小异，但是这个下标细节太多了。为了使计算坐不满的边权，我们使得第 $j$ 条边为坐不满的那条边，我们希望求一个 $j \ge i$ 使得第 $i$ 到第 $j-1$ 条边的的边权和最大且小于等于 $q$。**因为 $sum_i$ 把第 $i$ 条边的边权也计算进去了，所以我们需要找一个最大的 $j$，满足 $sum_{j-1}-sum_{i-1} \le L$。**

$total$ 为最短路长度，$totalw$ 为桥的边权和。此时第 $i$ 到第 $j-1$ 条边坐满了，$dt_{i} \gets totalw-sumw_{j-1}$。此时走了 $sum_{j-1}-sum_{i-1}$，当第 $j$ 条边是桥时，这条边能减少的路程为 $q-(sum_{j-1}-sum_{i-1})$。同样地，$dt_i \gets \min(dt_i,dt_{i+1})$。

然后枚举断点 $i$，求 $ds_i+dt_{i+1}$ 的最小值。

但是如果需要连续乘坐，也就是直接坐 $2q$ 长度单位的车，$ds_i+dt_{i+1}$ 的计算可能会使第 $i$ 条边计算有误。因此我们还需要用同样的方法双指针扫描计算减免长度为 $2q$ 的区间中桥的边权和后，最小危险程度和。

于是你就得到了一个十分复杂、难写的算法。
### 警示后人
如果你样例输出 $0$，请观察一下题目的数据范围，点的编号为 $[0,n-1]$。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
#define int long long
#define ios ios::sync_with_stdio(false), in.tie(nullptr), out.tie(nullptr)
const int N = 1e5 + 5;
const pair <int, int> Mod = {1e9 + 7, 998244353};
pair <int, int> f[N], g[N]; //类似双哈希，直接用pair存，然后重载运算符写代码的时候方便一些
pair <int, int> operator + (pair <int, int> x, pair <int, int> y) { return {x.first + y.first, x.second + y.second}; }
pair <int, int> operator * (pair <int, int> x, pair <int, int> y) { return {x.first * y.first, x.second * y.second}; }
pair <int, int> operator % (pair <int, int> x, pair <int, int> y) { return {x.first % y.first, x.second % y.second}; }
int sumw[N], sum[N], n, m, In[N], s, t, L, Out[N], deg[N], ds[N], dt[N], dis[N], dis2[N];
priority_queue <pair <int, int>, vector <pair <int, int>>, greater <pair <int, int>> > pq;
queue <int> q;
vector <pair <int, int>> e[N], G[N], path;
bool vis[N];
void dijkstra() {
	memset(vis, 0, sizeof(vis)), pq.push({0, s}), memset(dis, 0x3f, sizeof(dis)), dis[s] = 0;
	while (!pq.empty()) {
		int u = pq.top().second; pq.pop();
		if (vis[u]) continue;
		vis[u] = true;
		for (auto [v, w] : e[u]) if (dis[u] + w < dis[v]) dis[v] = dis[u] + w, pq.push({dis[v], v});
	}
	memset(vis, 0, sizeof(vis)), memset(dis2, 0x3f, sizeof(dis2)), dis2[t] = 0, pq.push({0, t});
	while (!pq.empty()) {
		int u = pq.top().second; pq.pop();
		if (vis[u]) continue;
		vis[u] = true;
		for (auto [v, w] : G[u]) if (dis2[u] + w < dis2[v]) dis2[v] = dis2[u] + w, pq.push({dis2[v], v});
	}
	int u = s;
	while (u != t) for (auto [v, w] : e[u]) if (dis[u] + w + dis2[v] == dis[t]) { u = v, path.push_back({v, w}); break; }
}
void solve() {
	in >> n >> m >> s >> t >> L;
	s++, t++;
	for (int i = 1; i <= n; i++) e[i].clear(), deg[i] = In[i] = Out[i] = 0, f[i] = g[i] = {0, 0}, G[i].clear();
	while (m--) {
		int u, v, w; in >> u >> v >> w;
		u++, v++, e[u].push_back({v, w}), In[v]++, Out[u]++, G[v].push_back({u, w}), deg[v]++;
	}
	f[s] = {1, 1};
	for (int i = 1; i <= n; i++) if (In[i] == 0) q.push(i);
	while (!q.empty()) {
		int u = q.front(); q.pop();
		for (auto [v, w] : e[u]) {
			f[v] = (f[v] + f[u]) % Mod;
			if (--In[v] == 0) q.push(v);
		}
	}
	if (f[t].first == 0 && f[t].second == 0) { out << "-1\n"; return; }
	g[t] = {1, 1};
	for (int i = 1; i <= n; i++) if (Out[i] == 0) q.push(i);
	while (!q.empty()) {
		int u = q.front(); q.pop();
		for (auto [v, w] : G[u]) {
			g[v] = (g[v] + g[u]) % Mod;
			if (--Out[v] == 0) q.push(v);
		}
	}
	path = {{s, 0}}, dijkstra();
	for (int i = 1; i < path.size(); i++) {
		auto [u, w] = path[i];
		sum[i] = sum[i - 1] + w, sumw[i] = sumw[i - 1];
		if (f[path[i - 1].first] * g[u] % Mod == f[t]) sumw[i] += w;
	}
	memset(ds, 0, sizeof(ds)), memset(dt, 0, sizeof(dt));
	for (int i = 1, j = 0; i < path.size(); i++) {
		auto [u, w] = path[i];
		while (sum[i] - sum[j] > L) j++;
		ds[i] = ds[i - 1];
		if (f[path[i - 1].first] * g[u] % Mod == f[t]) ds[i] += w; //由于当前的ds[i]是i-1的答案，第i条边是桥时需要直接坐满
		int res = sumw[j];
		if (j && f[path[j - 1].first] * g[path[j].first] % Mod == f[t]) res -= L - (sum[i] - sum[j]);
		ds[i] = min(ds[i], res);
	}
	for (int i = (int)path.size() - 1, j = path.size(); i; i--) {
		auto [u, w] = path[i];
		while (sum[j - 1] - sum[i - 1] > L) j--;
		dt[i] = dt[i + 1];
		if (f[path[i - 1].first] * g[u] % Mod == f[t]) dt[i] += w; //同ds[i]计算
		int res = sumw[(int)path.size() - 1] - sumw[j - 1];
		if (j != path.size() && f[path[j - 1].first] * g[path[j].first] % Mod == f[t]) res -= L - (sum[j - 1] - sum[i - 1]);
		dt[i] = min(dt[i], res);
	}
	int ans = 1e18;
	for (int i = 1; i < path.size(); i++) ans = min(ans, ds[i] + dt[i + 1]);
	for (int i = 1, j = 0; i < path.size(); i++) {
		auto [u, w] = path[i];
		while (sum[i] - sum[j] > L * 2) j++;
		int res = sumw[(int)path.size() - 1] - (sumw[i] - sumw[j]);
		if (j && f[path[j - 1].first] * g[path[j].first] % Mod == f[t]) res -= 2 * L - (sum[i] - sum[j]);
		ans = min(ans, res);
	}
	out << ans << '\n';
}
signed main() {
	ios;
	int T; in >> T;
	while (T--) solve();
	return 0;
}
```
