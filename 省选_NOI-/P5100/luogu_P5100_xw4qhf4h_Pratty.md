今天我们模拟赛的题目，场上是一点思路都没有。订正完了，现在我们来详细的讨论一下。

首先，我们可以根据图论建模的思路来图论建模（废话一句）。

**为什么会想到图论建模呢？**

我们发现每种操作都会产生一定的代价，这个代价会直接影响到我们的答案。

而每种操作的代价都是不同的，所以就很像一个最短路，每条边有一个边权，而每条边的边权都是不同的。

因此图论建模可以很好的解决这个问题。

定义状态：

- $dp_{i,j,0}$：$(i,j)$ 球在位置有人控球。
- $dp_{i,j,1}$：$(i,j)$ 球在位置无人控球。
- $dp_{i,j,2}$：$(i,j)$ 球在位置上下传递。
- $dp_{i,j,3}$：$(i,j)$ 球在位置左右传递。

显然可以连边：

```c++
e[id[i][j][1]].push_back(make_pair(id[i][j][0], 0));//一个球员来接球
e[id[i][j][1]].push_back(make_pair(id[i][j][2], b));//开始上下传球
e[id[i][j][1]].push_back(make_pair(id[i][j][3], b));//开始左右传球
e[id[i][j][2]].push_back(make_pair(id[i][j][0], 0));//上下被人接住
e[id[i][j][3]].push_back(make_pair(id[i][j][0], 0));//左右被人接住
```

其中 $e$ 是边数组。

接下来可以连一个球上下传送的边，由于 $h,w$ 并不是很大，所以可以直接枚举。

```c++
for (int i = 0; i < n; i++) {
  for (int j = 0; j <= m; j++) {//上下传送
    e[id[i][j][0]].push_back(make_pair(id[i + 1][j][0], c));//运球
    e[id[i + 1][j][0]].push_back(make_pair(id[i][j][0], c));
    e[id[i][j][2]].push_back(make_pair(id[i + 1][j][2], a));//传球
    e[id[i + 1][j][2]].push_back(make_pair(id[i][j][2], a));
  }
}
```

左右同理：

```c++
for (int i = 0; i <= n; i++) {
  for (int j = 0; j < m; j++) {//左右传送
    e[id[i][j][0]].push_back(make_pair(id[i][j + 1][0], c));//运球
    e[id[i][j + 1][0]].push_back(make_pair(id[i][j][0], c));
    e[id[i][j][3]].push_back(make_pair(id[i][j + 1][3], a));//传球
  e[id[i][j + 1][3]].push_back(make_pair(id[i][j][3], a));
  }
}
```

接下来，我们跑多源最短路记录每个位置让最快的球手到达需要的疲劳值。

即使用 dij 快速计算，不需要优先队列。

最后我们为每个位置让球员过来捡球的操作加一条边。

```c++
e[id[i][j][0]].push_back(make_pair(id[i][j][1], c * dis[i][j]));
```

好了，万事俱备，我们可以进行最后的最短路求解了。

显然，起点是 $1$ 号球手，终点是 $N$ 号球手。

注意建图的时候要把二维坐标换成一维，代码里有详细注释。

```c++
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 510, M = 1100000;
const int dxy[4][4] = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};
int n, m, t;
int a, b, c;
int x[M], y[M], dis[N][N];
int id[N][N][4], cnt, dis2[M];
vector<pair<int, int> > e[M];
queue<pair<int, int> > q;
priority_queue<pair<int, int>, vector<pair<int, int> >, greater<pair<int, int> > > p;
signed main() {
	scanf("%lld%lld", &n, &m);
	scanf("%lld%lld%lld", &a, &b, &c);
	scanf("%lld", &t);
	if (c <= a) a = c, b = 0;//盘带永远优于传球
	for (int i = 1; i <= t; i++) {
		scanf("%lld%lld", &x[i], &y[i]);
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= m; j++) {//实际是 (n+1)*(m+1) 的格子
			for (int k = 0; k <= 3; k++) {
				id[i][j][k] = ++cnt;//设定唯一编号
			}
		}
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= m; j++) {
			e[id[i][j][1]].push_back(make_pair(id[i][j][0], 0));//一个球员来接球
			e[id[i][j][1]].push_back(make_pair(id[i][j][2], b));//开始上下传球
			e[id[i][j][1]].push_back(make_pair(id[i][j][3], b));//开始左右传球
			e[id[i][j][2]].push_back(make_pair(id[i][j][0], 0));//上下被人接住
			e[id[i][j][3]].push_back(make_pair(id[i][j][0], 0));//左右被人接住
		}
	}
	for (int i = 0; i < n; i++) {
		for (int j = 0; j <= m; j++) {//上下传送
			e[id[i][j][0]].push_back(make_pair(id[i + 1][j][0], c));//运球
			e[id[i + 1][j][0]].push_back(make_pair(id[i][j][0], c));
			e[id[i][j][2]].push_back(make_pair(id[i + 1][j][2], a));//传球
			e[id[i + 1][j][2]].push_back(make_pair(id[i][j][2], a));
		}
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j < m; j++) {//左右传送
			e[id[i][j][0]].push_back(make_pair(id[i][j + 1][0], c));//运球
			e[id[i][j + 1][0]].push_back(make_pair(id[i][j][0], c));
			e[id[i][j][3]].push_back(make_pair(id[i][j + 1][3], a));//传球
			e[id[i][j + 1][3]].push_back(make_pair(id[i][j][3], a));
		}
	}
	memset(dis, -1, sizeof(dis));
	for (int i = 1; i <= t; i++) {
		dis[x[i]][y[i]] = 0;
		q.push(make_pair(x[i], y[i]));
	}
	while (!q.empty()) {
		pair<int, int> f = q.front();
		q.pop();
		for (int i = 0; i < 4; i++) {
			int dx = dxy[i][0] + f.first, dy = dxy[i][1] + f.second;
			if (dx >= 0 && dx <= n && dy >= 0 && dy <= m) {
				if (dis[dx][dy] == -1) {
					dis[dx][dy] = dis[f.first][f.second] + 1;
					q.push(make_pair(dx, dy));
				}
			}
		}
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= m; j++) {//当球到i,j位置的时候最近的球员来接球的疲劳度
			e[id[i][j][0]].push_back(make_pair(id[i][j][1], c * dis[i][j]));
		}
	}
	memset(dis2, 0x3f, sizeof(dis2));
	dis2[id[x[1]][y[1]][0]] = 0;
	p.push(make_pair(0, id[x[1]][y[1]][0]));//疲劳度、图中的位置
	while (!p.empty()) {
		pair<int, int> f = p.top();
		p.pop();
		if (f.first > dis2[f.second]) {
			continue;
		}
		for (pair<int, int> v : e[f.second]) {
			if (dis2[v.first] > dis2[f.second] + v.second) {
				dis2[v.first] = dis2[f.second] + v.second;
				p.push(make_pair(dis2[f.second] + v.second, v.first));
			}
		}
	}
	printf("%lld", dis2[id[x[t]][y[t]][1]]);
	return 0;
}
/*
dp[i][j][0] (i,j)位置有人控
dp[i][j][1] (i,j)位置无人控
dp[i][j][2] (i,j)位置上下传
dp[i][j][3] (i,j)位置左右传
*/
```
