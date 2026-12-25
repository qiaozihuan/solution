### Sol

考虑在图里建边。

- 对于图中的一个点 $(x, y)$，若要到达它的一个相邻点，必定要先往相邻点的方向一直走到一个冰块前停下，此时刚刚的起点产生了一个冰块。再掉头回去到起点，停在这个冰块前，这就是我们想走到的相邻点，需要耗费的代价为 $2$。将其看作点 $(x, y)$ 与这个相邻点的边权，然后建边即可。

- 对于图中的一个点 $(x, y)$，停在其上、下、左、右方向的第一个冰块前的代价都为 $1$，同样建边即可。

容易发现，如果要通过其它方式来到达这两种点，代价大于 $2$，所以按照上面规则连边一定是最优的。

所以，跑一遍 $(r_1, c_1)$ 到 $(r_2, c_2)$ 的最短路即可。

:::success[Code]
```
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 1005;

int n, m, r1, c1, r2, c2, ans = 1e9, a[N][N];
int up[N][N], down[N][N], lt[N][N], rt[N][N];
int vis[N][N], dis[N][N];
char c[N][N];
int dx[] = {-1, 0, 1, 0}, dy[] = {0, -1, 0, 1}; 

struct Node {
	int x, y, w;
	bool operator < (const Node &nxt) const {
		return w > nxt.w;
	}
};

bool check(int x, int y) {
	return (x >= 1 && x <= n && y >= 1 && y <= m && !a[x][y]);
}

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {	
		for (int j = 1; j <= m; j++) {
			cin >> c[i][j];
			if (c[i][j] == '#')
				a[i][j] = 1;
		}
	}
	cin >> r1 >> c1 >> r2 >> c2;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			lt[i][j] = lt[i][j - 1] + 1;
			if (a[i][j])
				lt[i][j] = -1;
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int j = m; j >= 1; j--) {
			rt[i][j] = rt[i][j + 1] + 1;
			if (a[i][j])
				rt[i][j] = -1;
		}
	}
	for (int j = 1; j <= m; j++) {
		for (int i = 1; i <= n; i++) {
			up[i][j] = up[i - 1][j] + 1;
			if (a[i][j])
				up[i][j] = -1;
		}
	}
	for (int j = 1; j <= m; j++) {
		for (int i = n; i >= 1; i--) {
			down[i][j] = down[i + 1][j] + 1;
			if (a[i][j])
				down[i][j] = -1;
		}
	}
	for (int i = 1; i <= n; i++) {
		fill (dis[i] + 1, dis[i] + 1 + m, 1e18);
	}
	priority_queue<Node> q;
	q.push({r1, c1, 0});
	dis[r1][c1] = 0;
	while (!q.empty()) {
		auto u = q.top();
		q.pop();
		if (vis[u.x][u.y])
			continue;
		vis[u.x][u.y] = 1;
		for (int i = 0; i < 4; i++) {
			int xx = u.x + dx[i], yy = u.y + dy[i];
			if (check(xx, yy) && dis[xx][yy] > dis[u.x][u.y] + 2) {
				dis[xx][yy] = dis[u.x][u.y] + 2;
				q.push({xx, yy, dis[xx][yy]});
			}
		}
		for (int i = 0; i < 4; i++) {
			int xx = u.x, yy = u.y;
			if (i == 0)
				xx -= up[u.x][u.y];
			if (i == 1)
				yy -= lt[u.x][u.y];
			if (i == 2)
				xx += down[u.x][u.y];
			if (i == 3)
				yy += rt[u.x][u.y];
			if (check(xx, yy) && dis[xx][yy] > dis[u.x][u.y] + 1) {
				dis[xx][yy] = dis[u.x][u.y] + 1;
				q.push({xx, yy, dis[xx][yy]});
			}
		}
	}
	cout << (dis[r2][c2] == 1e18 ? -1 : dis[r2][c2]);
	return 0;
}
```
:::
