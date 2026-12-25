宝宝题。对全局询问长度 $\in [L,R]$ 的路径条数发现是点分治板子，套 BIT 简单维护。同样考虑点分治，统计当前子树内经过当前分治中心的合法路径条数，先考虑统计以每个点 $u$ 为端点经过当前分支中心的合法路径条数 $c_u$，那么经过某一点的总数就是这个点的子树 $c$ 值之和。然后做完了，时间复杂度 $O(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 1e6 + 10;
int n, L, R; vector<int> G[N]; LL Ans[N], res[N];


bool vis[N]; int sz[N], mn, mnx, _sz;
void DFS1(int u, int f) {
	sz[u] = 1; int mx = 0;
	for (int v : G[u]) if (v != f && !vis[v]) 
		DFS1(v, u), mx = max(mx, sz[v]), sz[u] += sz[v];
	mx = max(mx, _sz - sz[u]); if (mx < mn) mn = mx, mnx = u;
}
int Getrt(int u) { mn = 1e9; _sz = sz[u]; DFS1(u, 0); return mnx; }
int depth[N], cur[N], ptot, fa[N];
void DFS2(int u, int f) {
	depth[u] = depth[f] + 1; cur[++ ptot] = u; fa[u] = f;
	for (int v : G[u]) if (v != f && !vis[v]) DFS2(v, u);
}

int tr[N];
void add(int u, int k) { for (int i = u; i <= n; i += i & -i) tr[i] += k; }
int query(int u) { 
	int r = 0; for (int i = u; i; i ^= i & -i) { r += tr[i]; } return r; 
}
#define qry(l, r) ((l) > (r) ? 0 : query(max((r), 0)) - query(max((l) - 1, 0)))

void Solve(int u) {
	vis[u] = 1; add(1, 1); int cnt = 0; depth[u] = 0;
	for (int v : G[u]) if (!vis[v]) {
		ptot = 0; DFS2(v, u);
		for (int i = 1; i <= ptot; i ++) 
			res[cur[i]] += qry(L - depth[cur[i]] + 1, R - depth[cur[i]] + 1),
			cnt += (depth[cur[i]] >= L && depth[cur[i]] <= R);
		for (int i = 1; i <= ptot; i ++) add(depth[cur[i]] + 1, 1);
	}
	res[u] = 0; add(1, -1);
	for (int v : G[u]) if (!vis[v]) {
		ptot = 0; DFS2(v, u);
		for (int i = 1; i <= ptot; i ++) add(depth[cur[i]] + 1, -1);
		for (int i = 1; i <= ptot; i ++)
			res[cur[i]] += qry(L - depth[cur[i]] + 1, R - depth[cur[i]] + 1);
		for (int i = ptot; i >= 1; i --)
			res[fa[cur[i]]] += res[cur[i]], 
			Ans[cur[i]] += res[cur[i]], 
			res[cur[i]] = 0;
		for (int i = 1; i <= ptot; i ++) res[cur[i]] = 0;
	} 
	Ans[u] += (res[u] + cnt) / 2; 
	for (int v : G[u]) if (!vis[v]) Solve(Getrt(v));
}

int main() {
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> L >> R;
	for (int i = 2, u; i <= n; i ++) 
		cin >> u, G[u].push_back(i), G[i].push_back(u);
	sz[1] = n, Solve(Getrt(1));
	for (int i = 1; i <= n; i ++) cout << Ans[i] << "\n";
	return 0;
}
```
