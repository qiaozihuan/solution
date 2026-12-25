### [JOIST 2025] 比太郎之旅 2 / Bitaro's Travel 2

感谢 @[gan_ge](luogu://user/1000384) 和 @[Needna](luogu://user/1040658) 耐心地对蒟蒻的指导。

显然对于不同的 $L$ 答案满足单调性，我们便想到求起点到终点的路，使得路上的最高峰最低，看这个表述就知道应该用**重构树**求解问题。

对每一个点，向四联通的点连边，跑一个重构树，现在在起点到终点之间的 $\operatorname{LCA}$ 即为最高山峰，但是我们要求的是最短路。

考虑重构树上一个自然的性质，两点之间的所求路径即为重构树上的路径。

但这并不是最短路，比如当前点为 $u$ 我们可以跳到最高的满足 $h_v \ge h_u + L$ 的祖先，直到跳到 $\operatorname{LCA}$ 才可以停（因为到了最高点就可以直接到终点了）。

每次向上跳最高能跳到的祖先，先用 set 求得，然后使用倍增维护。

$\Large \mathscr{Code}$

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5 + 100;
int n, m, H, h[N], root, q;
int dx[4] = { 0,1,0,-1 }, dy[4] = { 1,0,-1,0 };
vector<int> g[N], reg[N];
inline int I(int i, int j) {
	return (i - 1) * m + j;
}
int idx[N], vis[N];
bool cmp(int a, int b) {
	return h[a] < h[b];
}
class DSU {
public:
	int fa[N];
	void init(int n) {
		for (int i = 1; i <= n; i++) fa[i] = i;
	}
	inline int find(int x) {
		if (fa[x] == x) return x;
		return fa[x] = find(fa[x]);
	}
}D;
// 对四联通图建一棵重构树，因为在点权上，并不需要额外点
void Kruskal() {
	for (int i = 1; i <= n * m; i++) idx[i] = i;
	sort(idx + 1, idx + n * m + 1, cmp);
	D.init(n * m);
	for (int i = 1; i <= n * m; i++) {
		vis[idx[i]] = 1;
		pair<int, int> T = { (idx[i] - 1) / m + 1,(idx[i] - 1) % m + 1 };
		for (int k = 0; k < 4; k++) {
			int kx = T.first + dx[k], ky = T.second + dy[k];
			if (!vis[I(kx, ky)]) continue;
			if (kx<1 or kx>n or ky<1 or ky>m) continue;
			int fx = I(T.first, T.second), fy = D.find(I(kx, ky));
			if (fx == fy) continue;
			reg[fx].push_back(fy);
			D.fa[fy] = fx;
		}
	}
	root = idx[n * m];
}
// nxt数组表示当前点跳2^i能跳到的最高祖先
int fa[N][25], dep[N], nxt[N][25];
set<pair<int, int>> S;
void dfs(int u, int fath) {
	dep[u] = dep[fath] + 1;
	S.insert({ h[u],u });
	auto it = S.upper_bound({ h[u] + H,1e9 });
	it--;
	fa[u][0] = fath, nxt[u][0] = it->second;
	for (int i = 1; i <= 20; i++) {
		fa[u][i] = fa[fa[u][i - 1]][i - 1];
		nxt[u][i] = nxt[nxt[u][i - 1]][i - 1];
	}
	for (int e : reg[u]) dfs(e, u);
	S.erase({ h[u],u });
}
int LCA(int x, int y) {
	if (dep[x] < dep[y]) swap(x, y);
	int dt = dep[x] - dep[y];
	for (int i = 20; ~i; i--) {
		if (dep[fa[x][i]] >= dep[y]) x = fa[x][i];
	}
	if (x == y) return x;
	for (int i = 20; ~i; i--) {
		if (fa[x][i] != fa[y][i]) x = fa[x][i], y = fa[y][i];
	}
	return fa[x][0];
}
int ask(int s, int t) {
	int lim = h[LCA(s, t)], ans = 0;
	for (int i = 20; ~i; i--) {
		if (h[nxt[s][i]] < lim) {
			s = nxt[s][i];
			ans += (1 << i);
		}
	}
	if (h[nxt[s][0]] >= lim) return ans + 1;
	return -1;
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> H;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			cin >> h[I(i, j)];
		}
	}
	Kruskal();
	dfs(root, 0);
	cin >> q;
	while (q--) {
		int a, b, c, d;
		cin >> a >> b >> c >> d;
		cout << ask(I(a, b), I(c, d)) << '\n';
	}
	return 0;
}
```
