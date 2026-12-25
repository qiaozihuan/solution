统计路径相关信息考虑点分治。设 $u$ 为当前分治中心，$\text{dep}_x$ 为深度，$\text{maxdep}_x$ 为从 $u$ 到 $x$ 的路径上的点的深度的最大值，$\text{mindep}_x$ 为从 $u$ 到 $x$ 的路径上的点的深度的最小值。

首先考虑在一条链上的归零的情况。设第 $i$ 条边的权值为 $a_i$。明显，第一次归零的位置 $p_1$ 为满足 $\sum_{i = 1}^{p_1}a_i < 0$ 的最小的 $p_1$。第二次归零的位置 $p_2$ 为满足 $\sum_{i = p_1 + 1}^{p_2}a_i < 0$ 的最小的 $p_2$。所以 $\sum_{i = 1}^{p_2} a_i < \sum_{i = 1}^{p_1} a_i < 0$。以此类推，最后一次归零的位置 $p_k$ 为满足 $\sum_{i = 1}^{p_k}a_i$ 最小的最小的 $p_k$，即前缀最小值。最后得到的积分即为后缀最大值。

将链的结论推广到树上。枚举 $u$ 的儿子 $v$，再枚举 $v$ 的后代 $x$。$x \rightarrow u$ 的路径产生的积分就为 $\text{maxdep}_x$。对于不在 $v$ 的子树内的一个点 $y$，若 $\text{mindep}_y + \text{maxdep}_x < 0$，则 $x \rightarrow y$ 的路径的前缀最小值为负，且在 $u \rightarrow y$ 上，积分为 $\text{dep}_y - \text{mindep}_y$。否则在 $u \rightarrow y$ 的路径上不会触发任何归零操作，积分为 $\text{maxdep}_x + \text{dep}_y$。所以我们可以把所有 $u$ 子树的结点扔进 vector 里面，并按照 $\text{mindep}$ 排序。二分查找将两种路径的 $y$ 划分开来，然后分别处理贡献。注意每次还要把 $v$ 的子树的点扔进另一个 vector 里减去 $v$ 子树的贡献。这样就完成了 $S$ 的计算。

接下来考虑 $C$ 的计算。$x \rightarrow u$ 的路径上的第一次归零的位置是满足 $\text{dep}_z > \text{dep}_x$ 的深度最深的 $z$。可以倍增找出 $z$ 然后树形 dp 算出 $x \rightarrow u$ 的归零次数。对于 $z \rightarrow y$ 的路径，$y$ 处会归零的必要条件是 $\text{mindep}_y = dep_y$ 且不存在 $y$ 的祖先 $p$ 满足 $\text{mindep}_p = \text{dep}_p$，即在 $u \rightarrow y$ 的路径上是最小前缀。可以把满足条件的所有点 $p$ 扔进 vector 里。但 $y$ 还需满足 $\text{mindep}_y + \text{maxdep}_x < 0$。所以我们还是把这些点按照 $\text{mindep}$ 排序。二分出所有满足要求的点。一个点 $y$ 的贡献为 $\text{siz}_y$，即子树大小，因为子树内的点都需经过 $y$ 然后归零。还是要注意减去 $v$ 子树的贡献。然后 $x \rightarrow u$ 的归零次数需乘上 $\text{siz}_u - \text{siz}_v$，因为 $v$ 子树以外的点都需经过这条路径。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 3e5 + 7;
int n, head[N], ver[N << 1], nxt[N << 1], tot = 1, siz[N], f[N][25];
ll dep[N], maxdep[N], mindep[N], edge[N << 1], s[N], c[N];
ll S[2][N], S1[2][N], mx[N][25], S2[2][N], d[N], h[N];
bool vis[N];
void add(int u, int v, ll w) {
	ver[++ tot] = v, edge[tot] = w, nxt[tot] = head[u], head[u] = tot;
	ver[++ tot] = u, edge[tot] = w, nxt[tot] = head[v], head[v] = tot;
}
vector<int> tmp[2], tmp1[2];
void getsiz(int u, int fa, int k) {
	if(!k) d[u] = d[fa] + 1;
	siz[u] = 1; tmp[k].push_back(u);
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(v != fa && !vis[v]) getsiz(v, u, k), siz[u] += siz[v];
	}
}
int getrt(int u) {
	tmp[0].clear();
	getsiz(u, 0, 0);
	int r = u;
	for(auto v : tmp[0]) if(siz[v] > siz[u] / 2 && siz[v] < siz[r]) r = v;
	return r;
}
void getdep(int u, int fa) {
	f[u][0] = fa, mx[u][0] = dep[u];
	for(int i = 1; i <= 20; i ++) {
		f[u][i] = f[f[u][i - 1]][i - 1];
		mx[u][i] = max(mx[u][i - 1], mx[f[u][i - 1]][i - 1]);
	}
	int x = u;
	for(int i = 20; ~i; i --) if(mx[x][i] <= dep[u]) x = f[x][i];
	h[u] = (x ? h[x] + 1 : 0);
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(v == fa || vis[v]) continue;
		dep[v] = dep[u] + edge[i];
		maxdep[v] = max(maxdep[u], dep[v]);
		mindep[v] = min(mindep[u], dep[v]);
		getdep(v, u);
	}
}
bool cmp(int a, int b) {
	return mindep[a] < mindep[b];
}
void calc(int u, int k) {
	sort(tmp[k].begin(), tmp[k].end(), cmp);
	int m = tmp[k].size() - 1;
	S[k][0] = dep[tmp[k][0]] - mindep[tmp[k][0]];
	for(int i = 1; i <= m; i ++)
		S[k][i] = S[k][i - 1] + dep[tmp[k][i]] - mindep[tmp[k][i]];
	S1[k][m + 1] = 0, S1[k][m] = dep[tmp[k].back()];
	for(int i = m - 1; ~i; i --) S1[k][i] = S1[k][i + 1] + dep[tmp[k][i]];
}
ll clc(ll x, int k) {
	int m = tmp[k].size() - 1;
	if(mindep[tmp[k][0]] >= -x) return S1[k][0] + 1ll * (m + 1) * x;
	int l = 0, r = m;
	while(l < r) {
		int mid = l + r + 1 >> 1;
		if(mindep[tmp[k][mid]] < -x) l = mid;
		else r = mid - 1;
	}
	return S[k][l] + S1[k][l + 1] + 1ll * (m - l) * x;
}
ll clc1(ll x, int k) {
	if(tmp1[k].empty() || mindep[tmp1[k][0]] >= -x) return 0;
	int m = tmp1[k].size() - 1, l = 0, r = m;
	while(l < r) {
		int mid = l + r + 1 >> 1;
		if(mindep[tmp1[k][mid]] < -x) l = mid;
		else r = mid - 1;
	}
	return S2[k][l];
}
vector<int> del(int k) {
	vector<int> ret;
	for(auto x : tmp[k]) 
		if(mindep[x] == dep[x] && mindep[f[x][0]] != dep[x])
			ret.push_back(x);
	if(ret.empty()) return ret;
	S2[k][0] = siz[ret[0]];
	for(int i = 1; i < ret.size(); i ++) S2[k][i] = S2[k][i - 1] + siz[ret[i]];
	return ret;
}
void dfs(int u) {
	u = getrt(u);
	tmp[0].clear(); getsiz(u, 0, 0);
	dep[u] = maxdep[u] = mindep[u] = 0;
	getdep(u, 0), calc(u, 0), vis[u] = 1;
	tmp1[0] = del(0);
	for(int i = head[u]; i; i = nxt[i]) {
		int v = ver[i];
		if(vis[v]) continue;
		tmp[1].clear();
		getsiz(v, 0, 1), calc(v, 1);
		tmp1[1] = del(1);
		for(auto x : tmp[1]) {
			s[x] += clc(maxdep[x], 0) - clc(maxdep[x], 1);
			c[x] += clc1(maxdep[x], 0) - clc1(maxdep[x], 1) + h[x] * (siz[u] - siz[v]);
		}
	}
	s[u] += clc(0, 0), c[u] += clc1(0, 0);
	for(int i = head[u]; i; i = nxt[i]) if(!vis[ver[i]]) dfs(ver[i]);
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i < n; i ++) {
		int u, v; ll w; cin >> u >> v >> w;
		add(u, v, w);
	}
	dfs(1);
	cout << 1 << '\n';
	for(int i = 1; i <= n; i ++) cout << s[i] << ' ';
	cout << '\n';
	for(int i = 1; i <= n; i ++) cout << c[i] << ' ';
	return 0;
}
```
::::
