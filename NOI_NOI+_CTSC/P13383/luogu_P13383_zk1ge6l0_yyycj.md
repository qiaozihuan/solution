## 题目简述

有 $H$ 行 $W$ 列的城市，初始第 $i$ 行第 $j$ 列的格点的高度为 $a_{i,j}$，城市外的格点的高度为 $0$。定义一个高度数组为不断下雨，可以向外流出的雨会流出，最终得到的水位高度为 $p_{i,j}$；若没有积水，则 $p_{i,j}=a_{i,j}$。

每天，假如一个格子没有积水，即它本身的高度大于周围格子的高度，其高度会被侵蚀，随后降低为周围四格的最小水位，但是最多减小 $M$，更多的不会减少，所有格子减小高度的操作是同时进行的。第二天的水位会按照减小后的高度重新计算，循环往复。

求最后一个格点的水位变为 $0$ 是第几天（注意：是每天一开始计算的水位变为 $0$ 而不是高度被侵蚀后变为 $0$）。

$1 \le H,W \le 20$  
$0 \le M,a_{i,j} \le 10^{15}$

## 主要思路

设每个格子水位变成 $0$ 需要的天数为 $c_{i,j}$，对于一个格子，我们分两种情况讨论。

- $a_{i,j}=0$：如果它与边界连通，那么它永远不可能积水，即 $c_{i,j}=0$；否则，它会被周围的格子挡住，水流不出去，需要周围一个格子的高度先归零它才能流出去，即 $c_u=c_v$（$v$ 为周围格子中最快水位变为 0 的格子）。

- $a_{i,j}>0$：如果这个格子自己被侵蚀，则至少需要 $\lceil \frac{a_i}{M} \rceil$ 天；如果要依靠周围的格子的高度归零后让积水流出去，则需要在那个格子归零后再过一天才能让水流出去，即 $c_v+1$（定义见上）。最后两种情况取最大值，即 $\max(\lceil \frac{a_i}{M} \rceil,c_v+1)$。

推出来这个递推式后，但实际上我们不能直接递推，因为需要求的两个值可能互相依赖，比如两个相邻的 $0$。

所以我们又发现这个式子很像最短路的松弛操作。我们把每个格子看成图的结点，城市外的格子看成一个超级源点，它的高度为 $0$，连向每个城市边缘的点。然后从这个源点出发，用 Dijkstra 不断松弛相邻格子，如果当前格子高度为 $0$，则 $c_u=\max(c_u,c_v)$；如果当前格子高度 $>0$，则 $c_u=\max(c_u,\max(\lceil \frac{a_i}{M} \rceil,c_v+1))$。

最后不要忘了初始化所有结点的 $c$ 为正无穷，最终答案就是所有 $c$ 的最大值。

时间复杂度：设节点数 $N$ 为 $HW$，来源于 Dijkstra 的 $O(N \log N)$。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
/*=========================*/
using lnt = long long;
using pii = pair<int, int>;
/*=========================*/
const int N = 25;
const int INF = 0x3F3F3F3F;
const lnt LNF = 0x3F3F3F3F3F3F3F3F;
/*=========================*/
struct Node {
	int x, y;
};

struct YYYCJ {
	lnt val;
	int x, y;
	
	friend bool operator <(const YYYCJ a, const YYYCJ b) {
		return a.val > b.val;
	}
};
/*=========================*/
lnt Dijkstra(int n, int m, lnt w, vector<vector<lnt>>& a, vector<vector<vector<Node>>>& edge) {
	priority_queue<YYYCJ> q; q.push({ 0, 0, 0 });
	vector<bitset<N>> vis; vis.resize(n + 1);
	for (int i = 0; i <= n; i++) vis[i].reset();
	vector<vector<lnt>> c(n + 1, vector<lnt>(m + 1, LNF)); c[0][0] = 0;
	
	while (!q.empty()) {
		int x = q.top().x, y = q.top().y; q.pop();
		if (vis[x][y]) continue;
		vis[x][y] = true;
		
		for (Node i : edge[x][y]) {
			lnt newC;
			if (a[i.x][i.y] == 0) newC = c[x][y];
			else newC = max(c[x][y] + 1, 1ll * (a[i.x][i.y] + w - 1) / w);
			if (newC < c[i.x][i.y]) {
				c[i.x][i.y] = newC;
				q.push({ newC, i.x, i.y });
			}
		}
	}
	
	lnt res = 0;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			res = max(res, c[i][j]);
		}
	}
	return res;
}

void Solve(int x) {
	int n, m; lnt w; cin >> n >> m >> w;
	
	vector<vector<lnt>> a(n + 1, vector<lnt>(m + 1));
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++) 
			cin >> a[i][j];
			
	vector<vector<vector<Node>>> edge(n + 1, vector<vector<Node>>(m + 1));
	for (int i = 0; i <= n; i++) edge[i].resize(m + 1);
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			if (i > 1) edge[i][j].push_back({ i - 1, j });
			if (i < n) edge[i][j].push_back({ i + 1, j });
			if (j > 1) edge[i][j].push_back({ i, j - 1 });
			if (j < m) edge[i][j].push_back({ i, j + 1 });
		}
	}
	for (int i = 1; i <= n; i++) {
		edge[0][0].push_back({ i, 1 });
		edge[0][0].push_back({ i, m });
	}
	for (int i = 2; i < m; i++) {
		edge[0][0].push_back({ 1, i });
		edge[0][0].push_back({ n, i });
	}
	
	cout << "Case #" << x << ": " << Dijkstra(n, m, w, a, edge) << '\n';
}
/*=========================*/
int main() {
#ifndef ONLINE_JUDGE
	freopen("IN.txt", "r", stdin);
#endif
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	int T = 1; cin >> T;
	for (int i = 1; i <= T; i++) Solve(i);
	return 0;
} 
```
::::
