~~第一眼被紫色难度吓到，第二眼“智慧”题。~~  
首先思考题目本质，发现其实就是大量状态让你求两个状态之间的最短路，然后进一步发现除空白格与目标棋外其他棋一点用没有，于是我们可以枚举空白格与目标棋的位置，共有 $n^2m^2$ 种状态，显然可以 $O(1)$ 处理出单个状态的转移，然后直接 bfs 跑最短路即可，大概在 $4 \times 10^8$ 的级别，而且跑不满。  
时间复杂度 $O(qn^2m^2)$。
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, q;
int zt[31][31][31][31];
pair<int, int> rzt[1000001];
bool a[32][32];
int cnt;
vector<int> mp[1000001];

int gett(int qx, int qy, int kx, int ky) {
	if (zt[qx][qy][kx][ky])
		return zt[qx][qy][kx][ky];
	zt[qx][qy][kx][ky] = ++cnt;
	rzt[cnt] = {qx, qy};
	return zt[qx][qy][kx][ky];
}

void init() {
	for (int qx = 1; qx <= n; qx++) {
		for (int qy = 1; qy <= m; qy++) {
			for (int kx = 1; kx <= n; kx++) {
				for (int ky = 1; ky <= m; ky++) {
					if (qx == kx && qy == ky)
						continue;
					if (!a[qx][qy] || !a[kx][ky])
						continue;
					int now = gett(qx, qy, kx, ky);
					if (a[kx + 1][ky]) {
						if (!(kx + 1 == qx && ky == qy))
							mp[now].push_back(gett(qx, qy, kx + 1, ky));
						else
							mp[now].push_back(gett(kx, ky, qx, qy));
					}
					if (a[kx - 1][ky]) {
						if (!(kx - 1 == qx && ky == qy))
							mp[now].push_back(gett(qx, qy, kx - 1, ky));
						else
							mp[now].push_back(gett(kx, ky, qx, qy));
					}
					if (a[kx][ky + 1]) {
						if (!(kx == qx && ky + 1 == qy))
							mp[now].push_back(gett(qx, qy, kx, ky + 1));
						else
							mp[now].push_back(gett(kx, ky, qx, qy));
					}
					if (a[kx][ky - 1]) {
						if (!(kx == qx && ky - 1 == qy))
							mp[now].push_back(gett(qx, qy, kx, ky - 1));
						else
							mp[now].push_back(gett(kx, ky, qx, qy));
					}
				}
			}
		}
	}
}
bool vis[1000001];

int bfs(int ex, int ey, int sx, int sy, int tx, int ty) {
	memset(vis, 0, sizeof vis);
	queue<pair<int, int>> qu;
	qu.push({gett(sx, sy, ex, ey), 0});
	vis[gett(sx, sy, ex, ey)] = 1;
	while (qu.size()) {
		int now = qu.front().first;
		int s = qu.front().second;
		qu.pop();
		if (rzt[now].first == tx && rzt[now].second == ty) {
			return s;
		}
		for (int i : mp[now]) {
			if (vis[i])
				continue;
			vis[i] = 1;
			qu.push({i, s + 1});
		}
	}
	return -1;
}

signed main() {
	cin >> n >> m >> q;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++)
			cin >> a[i][j];
	}
	init();
	for (int i = 1; i <= q; i++) {
		int ex, ey, sx, sy, tx, ty;
		cin >> ex >> ey >> sx >> sy >> tx >> ty;
		cout << bfs(ex, ey, sx, sy, tx, ty) << endl;
	}
	return 0;
}
```
