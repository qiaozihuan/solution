倍增享受者。

感觉这个海洋联通多少有点阴了。

模拟赛搬了这个题，然后我场上硬胡出来了这个雷霆做法。其实感觉要比大众做法更好想一点？

## Subtask #3
发现由于外围是海洋并且海洋是连通的，如果把相邻的陆地建图的话是不会存在环的，原因是如果有环，它必然包围了一块海洋。因此图实际上是棵树，直接求路径长度即可。

## Subtask #4
此时可以将地图理解为每行有一个区间，起点和终点各在某个区间之内。这里不妨假设起点在下方，终点在上方。首先此时显然不会先向下走，绕路再上去，因此移动可以视作先横向走若干步，然后向上走一步。一个关键的结论是，如果当前可以直接向上走，那么直接向上显然是不劣的，因为如果在这一行横向移动的话，先向上以后再横向移动是完全相同的。而如果必须横向移动，那么移动到下一步的区间的两个端点中较近的一个一定是更优的，原因类似。

因此直接一步一步向上跳即可，复杂度 $O(nq)$ 是能过的。

## 正解
感觉正解就相当于是把这两个部分分的做法拼起来。仍然考虑每一行，如果将一行内的每个陆地区间视作一个点，将相邻两行的有交的陆地区间连边，容易和 sub3 类似地分析得到这样图是一棵树。对于某一次询问，和 sub4 类似地分析容易发现一定是在两个点所在区间对应的树上的路径上行走。这里有个细节，就是这条链并不总是往同一个方向走的，事实上可以一直上下波动，但是这并不影响结论。

想到这开开心心把刚才的暴力改一下，发现 T 飞了。

再研究一下，发现此时不能直接跳，因为可以把图构造成蛇形，这样链长可以达到 $O(n^2)$ 量级，直接跳显然会爆炸。

考虑优化这个向上跳的过程，容易发现这个是可以倍增的，那么记 $\operatorname{to}(i,j,k)$ 表示从 $(i, j)$ 开始，向父亲跳 $2^k$ 步以后所在的位置以及 $\operatorname{ans}(i,j,k)$ 表示跳了 $2^k$ 步以后的最优的步数。最终让两边都跳到 LCA 位置，把路上的步数加起来，最后再加上跳上去以后横坐标的距离即可。时间复杂度 $O(n^2 \log n + q\log n)$。

:::info[code]
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <cmath>
#include <utility>
#include <cassert>
using namespace std;
using pii = pair<int, int>;
const int N = 1100;
struct seg {
	int h, l, r;
} res[N * N];
bool mp[N][N];
int bel[N][N], fa[N * N][25], dep[N * N], vis[N * N];
vector<int> e[N * N], t[N];
inline void dfs(int u, int pa) {
	fa[u][0] = pa;
	dep[u] = dep[pa] + 1;
	for (auto v : e[u]) {
		if (v == pa) continue;
		dfs(v, u);
	}
}
inline void Init(int n) {
	int H = __lg(n);
	for (int j = 1; j <= H; j++) {
		for (int i = 1; i <= n; i++) {
			fa[i][j] = fa[fa[i][j - 1]][j - 1];
		}
	}
}
inline int LCA(int x, int y) {
	if (dep[x] < dep[y]) swap(x, y);
	int H = __lg(dep[x]);
	for (int i = H; i >= 0; i--) if (dep[fa[x][i]] >= dep[y]) x = fa[x][i];
	if (x == y) return x;
	for (int i = H; i >= 0; i--) if (fa[x][i] != fa[y][i]) x = fa[x][i], y = fa[y][i];
	return fa[x][0];
}
namespace Calc_Ans {
int tx[N][N][25], ty[N][N][25], ans[N][N][25];
inline void Init(int n) {
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) {
			if (!mp[i][j]) continue;
			ans[i][j][0] = 1;
			int u = bel[i][j];
			int tl = res[fa[u][0]].l, tr = res[fa[u][0]].r, th = res[fa[u][0]].h;
			tx[i][j][0] = th, ty[i][j][0] = j;
			if (tl > j) ans[i][j][0] += tl - j, ty[i][j][0] = tl;
			if (tr < j) ans[i][j][0] += j - tr, ty[i][j][0] = tr;
		}
	}
	int H = __lg(n * n);
	for (int k = 1; k <= H; k++) {
		for (int i = 1; i <= n; i++) {
			for (int j = 1; j <= n; j++) {
				int rx = tx[i][j][k - 1], ry = ty[i][j][k - 1];
				ans[i][j][k] = ans[i][j][k - 1] + ans[rx][ry][k - 1];
				tx[i][j][k] = tx[rx][ry][k - 1];
				ty[i][j][k] = ty[rx][ry][k - 1];
			}
		}
	}
}
inline pii jump(int x, int y, int t) {
	int H = __lg(t), ret = 0;
	for (int i = H; i >= 0; i--) if ((t >> i) & 1) {
		ret += ans[x][y][i];
		int rx = tx[x][y][i], ry = ty[x][y][i];
		x = rx, y = ry;
	}
	return {ret, y};
}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int n, q;
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		string s;
		cin >> s;
		for (int j = 1; j <= n; j++) mp[i][j] = s[j - 1] == '#';
	}
	int tot = 0;
	for (int i = 1; i <= n; i++) {
		int l = 1;
		while (l <= n) {
			while (l < n && !mp[i][l]) l++;
			if (!mp[i][l]) break;
			int r = l;
			while (mp[i][r + 1]) r++;
			res[++tot] = {i, l, r};
			for (int j = l; j <= r; j++) bel[i][j] = tot;
			t[i].push_back(tot);
			l = r + 1;
		}
	}
	for (int i = 1; i < n; i++) {
		if (t[i].empty()) continue;
		if (t[i + 1].empty()) break;
		int l = 0, r = 0;
		for (auto u : t[i]) {
			while (l < t[i + 1].size() && res[t[i + 1][l]].r < res[u].l) l++;
			if (l >= t[i + 1].size()) continue;
			while (r + 1 < t[i + 1].size() && res[t[i + 1][r + 1]].l <= res[u].r) r++;
			if (res[t[i + 1][r]].l > res[u].r) continue;
			if (l > r) continue;
			assert(t[i + 1][l] > u);
			for (int j = l; j <= r; j++) e[u].push_back(t[i + 1][j]), e[t[i + 1][j]].push_back(u);
		}
	}
	dfs(1, 0);
	Init(tot);
	Calc_Ans::Init(n);
	while (q--) {
		int x1, y1, x2, y2;
		cin >> x1 >> y1 >> x2 >> y2;
		int u = bel[x1][y1], v = bel[x2][y2], l = LCA(u, v), ans = 0;
		using Calc_Ans::jump;
		pii ru = jump(x1, y1, dep[u] - dep[l]);
		pii rv = jump(x2, y2, dep[v] - dep[l]);
		ans += abs(ru.second - rv.second) + ru.first + rv.first;
		cout << ans << "\n";
	}
}
```
:::
