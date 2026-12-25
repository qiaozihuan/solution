[题目传送门](https://www.luogu.com.cn/problem/P10232)

观察数据范围发现本题 $n,m\le 10^6$，明显不能暴力建图。于是自然地想到对转向点建图。

容易发现，对于每个转向点 u 和离开它的方向 d，总是能二分找到唯一的后继转向点。这样建出来的图有 $4k$ 个点和 $4k$ 条边，且每个点的入度和出度都为 $1$。因此可以判断，该图是由若干个环构成的。

对于一次询问，我们可以分别找到起点和终点在四个方向上最近的转向点，分别对这 $16$ 种组合求两个转向点在环上的距离，取最小值即可。

上述做法时间复杂度为 $O(k \log k + q \log k)$。实现上有很多小细节，详细请见代码。

```cpp line-numbers
#include <bits/stdc++.h>
#define ll long long
#define pii pair<int, int>
using namespace std;

const int N = 1e6 + 10, INF = 0x3f3f3f3f;
const int dx[] = {-1, 0, 1, 0}, dy[] = {0, 1, 0, -1};
int rcnt, x[N], y[N], siz[4 * N], r[N][4], step[N][4];
char c[N];
bool vis[N][4];
pii nxt[N][4];
vector<pii> vrow[N], vcol[N];

int getNext(int x, int y, int d) {
	if (d == 0) {
		if (vcol[y].empty()) return -1;
		int pos = lower_bound(vcol[y].begin(), vcol[y].end(), make_pair(x, -INF)) - vcol[y].begin();
		if (pos == 0) pos = vcol[y].size();
		return vcol[y][--pos].second;
	} else if (d == 1) {
		if (vrow[x].empty()) return -1;
		int pos = upper_bound(vrow[x].begin(), vrow[x].end(), make_pair(y, INF)) - vrow[x].begin();
		if (pos == vrow[x].size()) pos = 0;
		return vrow[x][pos].second;
	} else if (d == 2) {
		if (vcol[y].empty()) return -1;
		int pos = upper_bound(vcol[y].begin(), vcol[y].end(), make_pair(x, INF)) - vcol[y].begin();
		if (pos == vcol[y].size()) pos = 0;
		return vcol[y][pos].second;
	} else {
		if (vrow[x].empty()) return -1;
		int pos = lower_bound(vrow[x].begin(), vrow[x].end(), make_pair(y, -INF)) - vrow[x].begin();
		if (pos == 0) pos = vrow[x].size();
		return vrow[x][--pos].second;
	}
}

void dfs(int u, int d) {
	vis[u][d] = true, r[u][d] = rcnt, ++siz[rcnt];
	auto [v, nd] = nxt[u][d];
	if (v != -1 && !vis[v][nd]) {
		step[v][nd] = step[u][d] + 1;
		dfs(v, nd);
	}
}

int dis(pii a, pii b) {
	if (r[a.first][a.second] != r[b.first][b.second]) return INF;
	int d = (step[b.first][b.second] - step[a.first][a.second]) % siz[r[a.first][a.second]];
	if (d < 0) d += siz[r[a.first][a.second]];
	return d;
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	int n, m, k, q;
	cin >> n >> m >> k;
	for (int i = 1; i <= k; i++) {
		cin >> x[i] >> y[i] >> c[i];
		vrow[x[i]].push_back({y[i], i});
		vcol[y[i]].push_back({x[i], i});
	}
	for (int i = 1; i <= n; i++) sort(vrow[i].begin(), vrow[i].end());
	for (int i = 1; i <= m; i++) sort(vcol[i].begin(), vcol[i].end());
	for (int i = 1; i <= k; i++) {
		for (int d = 0; d < 4; d++) {
			int nd;
			if (c[i] == 'L') nd = (d + 3) % 4;
			else nd = (d + 1) % 4;
			nxt[i][d] = {getNext(x[i], y[i], nd), nd};
		}
	}
	for (int i = 1; i <= k; i++) {
		for (int d = 0; d < 4; d++) {
			if (vis[i][d]) continue;
			++rcnt;
			dfs(i, d);
		}
	}
	cin >> q;
	while (q--) {
		int sx, sy, ex, ey, ans = INF;
		cin >> sx >> sy >> ex >> ey;
		if (sx == ex && vrow[sx].empty() || sy == ey && vcol[sy].empty() || sx == ex && sy == ey) {
			cout << "0\n";
			continue;
		}
		for (int ds = 0; ds < 4; ds++) {
			int ps = getNext(sx, sy, ds);
			if (ps == -1) continue;
			for (int de = 0; de < 4; de++) {
				int pe = getNext(ex - dx[de], ey - dy[de], de);
				if (pe == -1) continue;
				ans = min(ans, dis({ps, ds}, {pe, de}));
			}
		}
		cout << (ans == INF ? -1 : ans) << '\n';
	}
	return 0;
}
```
