~~应该没有比这个做法难写的了。~~

赛时做法，没调出来所以没 WC 了。/ll

记 $R_i$ 为从 $i$ 向右跳一步能到达的最远点，并连边 $i\to R_i$。连成的森林由若干棵如图的树组成。容易发现，从每个点出发，能到达的点包括它右侧的所有点、它的父亲，以及父亲左侧的所有点。

![](https://cdn.luogu.com.cn/upload/image_hosting/pm5r8bff.png)

下文中，称同一层中编号比该点大的点为它“右边”的点，“左上方”等方向性说法同理理解。

分以下 3 种情况计数。

- 两点存在祖先关系。记祖先为 $u$，另一个点为 $v$。枚举所有 $u$，统计有多少个合法的 $v$。  
   一个点满足从 $u$ 到它恰有两条最短路径，当且仅当它左上方的点只有一个。左上方的点一定在 $u$ 子树内最左边的链上。对每个左上方的点，考虑有多少个点的第二条路径需要经过它：
   - 若该点为叶子，贡献为它父亲的第二个儿子的第一条链上所有点的儿子个数之和；
   - 否则，贡献为它父亲的第二个儿子的儿子个数。

- 两点不存在祖先关系，且从左下跳到右上。记左下点为 $u$，右上点为 $v$。最短路径为：
   $$
   u\to f_u\to f_{f_u}\to\cdots\to x\to v
   $$
   其中 $x$ 是 $u$ 的祖先链上与 $v$ 同深度的点。另一条最短路径存在以下 2 种情况：
   - $u\to f_u\to\cdots\to y\to z\to v$，其中 $y$ 是 $x\to u$ 路径上 $x$ 的儿子，$z$ 是 $y$ 右边的一个点，限制为合法的 $z$ 只有一个。
   - $u\to f_u\to\cdots\to y\to z\to v$，其中 $y$ 同上，$z$ 是 $y$ 左上方的一个点，限制为合法的 $z$ 只有一个。

   两种最短路径不能同时存在。  
   记第 $dep_v$ 层最左边的点为 $x$，对每个点 $v$ 计数：
   - 第一种情况的限制是 $v$ 右边的点只有一个是非叶子结点。若 $v$ 的右下方也只有一个点，则合法 $u$ 的个数为 $x$ 的第一条链的儿子个数之和，否则为 $x$ 的儿子数。
   - 第二种情况的限制是 $v$ 的右下方不存在点。合法 $u$ 的个数类似祖先关系的计数，若 $x$ 是叶子，则答案为第 $dep_v$ 层左边第二个点的第一条链的儿子个数之和，否则答案为该点的儿子数。
   - 同时还要加上 $x$ 子树内到 $x$ 的最短路径数为 $2$ 的点的个数。

- 两点不存在祖先关系，且从右下跳到左上，枚举 $u$：
  - 若 $u$ 的儿子个数 $\ge 2$，不存在合法 $v$。
  - 若 $u$ 的儿子个数为 $1$，且该儿子不是叶子，贡献为该儿子右边的第一个点的儿子个数。
  - 若 $u$ 的儿子个数为 $1$，且该儿子是叶子，贡献为该儿子右边第一个点的第一条链上所有点的儿子个数之和。
  - 若 $u$ 是叶子，记 $u$ 下一层右边的第一个点为 $x$，第二个点为 $y$：
    - 若 $x$ 是叶子，贡献为 $y$ 的第一条链的儿子个数之和。
    - 否则贡献为 $x$ 子树内到 $x$ 的最短路径数为 $2$ 的点的个数，加上 $y$ 的儿子数。

精细实现时间复杂度为 $\mathcal O(n)$，偷懒写了个单 log。

```cpp

#include <bits/stdc++.h>
#define ll long long
#define rd read()
#define vector basic_string
using namespace std;
inline ll read() {
	ll x = 0, f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar();}
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return x * f;
}
const int N = 2e6 + 5, inf = 1e9;
int n, f[N], vis[N], fr[N], dep[N], rt, bs[N], h[N], mx[N], sc[N], L[N], sL[N];
ll ans, d, a[N], s[N];
vector<int> g[N], mp[N];
inline void dfs1(int u) {
	vis[u] = 1; int k = bs[rt] + dep[u]; mp[k].push_back(u);
	if (mx[k] < u) sc[k] = mx[k], mx[k] = u;
	else if (sc[k] < u) sc[k] = u;
	if (u < L[k]) sL[k] = L[k], L[k] = u;
	else if (u < sL[k]) sL[k] = u;
	for (int v : g[u]) dep[v] = dep[u] + 1, dfs1(v);
	if (g[u].size()) fr[u] = fr[g[u][0]] + g[u].size();
}
inline void dfs2(int u) {
	vis[u] = 1;
	for (int v : g[u]) dfs2(v);
	if (g[u].size()) {
		s[u] = s[g[u][0]];
		if (g[f[u]].size() > 1) s[u] += g[g[f[u]][1]].size();
		ans += s[g[u][0]];
	} else if (g[f[u]].size() > 1) s[u] = fr[g[f[u]][1]];
}
inline void dfs3(int u) {
	vis[u] = 1;
	for (int v : g[u]) dfs3(v);	
	int k = bs[rt] + dep[u];
	if (f[sc[k + 1]] < u) {
		int x = L[k];
		if (u != x) {
			if (f[mx[k + 1]] >= u) {
				if (dep[u] + 2 > h[rt] || f[f[mx[k + 2]]] < u) ans += fr[x];
				else ans += g[x].size();
			} else {
				if (sL[k] < inf && sL[k] != u) {
					if (!g[x].size()) ans += fr[sL[k]];
					else ans += g[sL[k]].size();
				}
				if (g[x].size()) ans += s[g[x][0]];
			}
		}
	}
	if (g[u].size() >= 2) return;
	if (g[u].size() == 1) {
		if (g[u][0] == mx[k + 1]) return;
		int pos = upper_bound(mp[k + 1].begin(), mp[k + 1].end(), g[u][0]) - mp[k + 1].begin();
		if (pos >= (int)mp[k + 1].size()) return;		
		int x = mp[k + 1][pos];
		if (g[g[u][0]].size()) ans += g[x].size();
		else ans += fr[x];
	} else {
		if (dep[u] + 1 > h[rt] || f[mx[k + 1]] <= u) return;
		int l = 0, r = mp[k + 1].size() - 1, res = -1;
		while (l <= r) {
			int mid = l + r >> 1;
			if (f[mp[k + 1][mid]] > u) r = mid - 1, res = mid;
			else l = mid + 1;
		}
		if (res < 0 || res + 1 > (int)mp[k + 1].size()) return;
		if (res + 1 == mp[k + 1].size()) {
			int x = mp[k + 1][res];
			if (g[x].size()) ans += s[g[x][0]];
		} else {
			int x = mp[k + 1][res], y = mp[k + 1][res + 1];
			if (g[x].size()) ans += s[g[x][0]] + g[y].size();
			else ans += fr[y];
		}
	}
}
inline void solve() {
	n = rd, d = rd; ans = 0; mp[0].clear();
	for (int i = 1; i <= n; ++i)
		a[i] = rd, g[i].clear(), mp[i].clear(),
		vis[i] = f[i] = s[i] = fr[i] = dep[i] = 0, bs[i] = h[i] = 0;
	for (int i = 1, j = 1; i <= n; ++i) {
		while (j < n && a[j + 1] - a[i] <= d) ++j;
		if (i == j) continue; f[i] = j, g[j].push_back(i);
	}
	for (int i = n; i >= 1; --i) {
		if (f[i]) dep[i] = dep[f[i]] + 1, vis[i] = vis[f[i]];
		else vis[i] = i;
		h[vis[i]] = max(h[vis[i]], dep[i]);
	}
	int tot = 0;
	for (int i = 1; i <= n; ++i) if (!f[i]) bs[i] = tot, tot += h[i] + 1;
	for (int i = 0; i < tot; ++i) mx[i] = sc[i] = 0, L[i] = sL[i] = inf;
	for (int i = 1; i <= n; ++i) if (f[i]) vis[i] = vis[f[i]];
	for (int i = n; i >= 1; --i) if (!vis[i] || vis[i] == i) if (!f[i]) vis[i] = i;
	for (int i = n; i >= 1; --i) if (!f[i]) rt = i, dep[i] = 0, dfs1(i);
	for (int i = 1; i <= n; ++i) vis[i] = 0;
	for (int i = n; i >= 1; --i) if (!vis[i]) rt = i, dfs2(i);
	for (int i = 1; i <= n; ++i) vis[i] = 0;
	for (int i = n; i >= 1; --i) if (!vis[i]) rt = i, dfs3(i);
	cout << ans << '\n';
}
signed main() {
	int c = rd, T = rd; while (T--) solve();
	return 0;
}
```
