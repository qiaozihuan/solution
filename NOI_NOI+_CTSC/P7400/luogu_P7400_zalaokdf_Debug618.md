学校模拟赛的题，看到竟然可以交题解，~~于是想着写篇题解涨点咕值~~。

## 正文

注：先手代指题目中的 Paula，后手代指题目中的 Marin。

### 30 pts

首先尝试从一些简化版的问题开始思考，例如 subtask 2 的性质，所有边都是洋红色，这时手算一些数据可以发现，如果两人一开始距离为奇数，那么后手必胜，否则先手必胜。

为什么呢？因为两人分别走一次后，两人距离的奇偶不变，于是考虑最简单的两人相邻的情况，这时距离为 1，而先手会被后手一步步逼到角落，即一开始距离是奇数的情况。如果一开始距离是偶数，那么先手走一步后又变成奇数的情况，和刚才同理。这时因为所有边两人都能走，所以不存在平局的情况。

### 110 pts?

接着考虑加入边的其他颜色。根据刚才的分析，当两人初始距离是奇数时先手不可能获胜，所以这时先手会尽量平局。

如何平局呢？首先先手肯定能够无限走下去，即存在至少一对两个相邻、先手都能到达并且后手到达不了的点。

同时，在先手走向这两个点的途中不能被后手堵住路，即先手和这个点的距离不大于后手（如果等于肯定是先手先到）。如果初始距离是偶数同理，把两个人反过来处理一下即可，但是要注意这时是后手想要找能无限走下去的点，所以距离相等就不行了。

于是可以先跑两遍 dfs 或 bfs，求出两人初始点到每个点的距离和是否能到每个点，然后枚举每条边判断即可，时间复杂度 $O(n)$。

那么现在就能 AC 这道题了吗？

### 110 pts！

并不行，还有一些特殊情况。

如果先手一开始就没有路走，而两人初始距离是偶数，那么后手就要找能无限走下去的点，这时即使满足了上述条件也并不是平局，因为第一步先手就走不了了。对于后手同理。

现在就能 AC 了。

不过注意，判断先手一开始能不能走的时候不能只判断有没有连接蓝色的边，如果唯一连接的蓝色边另一端的点刚好是后手的起始位置，同样是不能走的。而判断后手能不能走时，就不用只需要判边即可。

实现说明见注释。

## Code

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std; 

int main () {
	
	// freopen("std.in", "r", stdin); 
	// freopen("std.out", "w", stdout); 
	
    ios::sync_with_stdio(false); 
    cin.tie(nullptr); 
	
	int n, m, s, t, x, y; 
	string str; 
	cin >> n >> s >> t; 
	vector<vector<pair<int, int>>> g(n + 1); 
	for (int i = 1; i < n; i++) {
		cin >> x >> y >> str; 
		int z = str[0] == 'c' ? 1 : str[0] == 'p' ? 2 : 0;
    // 0 代表洋红色，1 代表红色，2 代表蓝色
		g[x].emplace_back(y, z); 
		g[y].emplace_back(x, z); 
	}
	bool flag = false; 
	for (auto [v, w] : g[s]) if (w != 1 && v != t) { flag = true; break; }
	if (!flag) return cout << "Marin", 0; // 特判先后手一开始走不了的情况
	for (auto [v, w] : g[t]) if (w != 2) { flag = false; break; }
	if (flag) return cout << "Paula", 0; 
	vector<int> disx(n + 1, -1), disy(n + 1, -1); // 分别存储先手和后手与每个点间的距离
	vector<bool> visx(n + 1), visy(n + 1); // 分别存储先手和后手是否能到达每个点
	queue<int> q; q.emplace(s); disx[s] = 0; visx[s] = true; 
	while (!q.empty()) {
		int u = q.front(); q.pop(); 
		for (auto [v, w] : g[u]) if (!~disx[v]) {
			disx[v] = disx[u] + 1; 
			visx[v] = visx[u] && w != 1; 
			q.emplace(v); 
		}
	}
	q.emplace(t); disy[t] = 0; visy[t] = true; 
	while (!q.empty()) {
		int u = q.front(); q.pop(); 
		for (auto [v, w] : g[u]) if (!~disy[v]) {
			disy[v] = disy[u] + 1; 
			visy[v] = visy[u] && w != 2; 
			q.emplace(v); 
		}
	}
	if (disx[t] & 1) swap(s, t), swap(disx, disy), swap(visx, visy), flag = true;
  // 将 t 作为要找能无限走下去的点的人，这样可以方便一点
	// flag 如果是 true 表示现在 t 是先手，否则 s 是先手
	for (int u = 1; u <= n; u++) if (!visx[u] && visy[u]) {
		for (auto [v, w] : g[u]) if (!visx[v] && visy[v]) { // 找两个相邻的能让 t 无限走下去的点
			if (disx[u] > disy[u] || disx[u] == disy[u] && flag) { // 如果不会被 s 堵住就平局
				cout << "Magenta"; 
				return 0; 
			}
		}
	}
	cout << (flag ? "Marin" : "Paula"); // 否则 t 输
	return 0; 
}

```
::::

*完结撒花！*
