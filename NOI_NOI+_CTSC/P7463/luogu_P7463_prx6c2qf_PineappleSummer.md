[P7463 [CERC2018] The Lord of the Kings](https://www.luogu.com.cn/problem/P7463)

前置知识：[最小斯坦纳树](https://www.luogu.com.cn/article/oy261ksx)。在此不做赘述。

题意看似复杂，其实就是建完图后跑一个最小斯坦纳树，答案即为 $\min\limits _{1}^{n\times m}f_{i,2^k-1}$。

难点在于建图，这里给出一个 $O(n^4)$ 的建图方法。

```cpp
// 将二维转一维，方便状态转移
int get (int x, int y) { return (x - 1) * m + y; }
void add (int x, int y) {
	G[x].emplace_back (y);
}
const int Kingdx[8] = {-1, -1, -1, 0, 0, 1, 1, 1};
const int Kingdy[8] = {-1, 0, 1, -1, 1, -1, 0, 1};
const int Knightdx[8] = {1, 2, 2, 1, -1, -2, -2, -1};
const int Knightdy[8] = {-2, -1, 1, 2, 2, 1, -1, -2};
```
```cpp
for (int i = 1; i <= n; i++)
	for (int j = 1; j <= m; j++) {
		if (type == 'R') { // 车
			for (int x = 1; x <= n; x++)
				for (int y = 1; y <= m; y++)
					if ((x == i && y != j) || (x != i && y == j)) // 同一列或同一行
						add (get (i, j), get (x, y));
		}
		else if (type == 'Q') { // 后
			for (int x = 1; x <= n; x++)
				for (int y = 1; y <= m; y++)
					if ((x != i || y != j) && (x == i || y == j || x + y == i + j || x - y == i - j))
						add (get (i, j), get (x, y));
		}
		else if (type == 'B') { // 象
			for (int x = 1; x <= n; x++)
				for (int y = 1; y <= m; y++)
					if ((x != i || y != j) && (x + y == i + j || x - y == i - j))
						add (get (i, j), get (x, y));
		}
		else if (type == 'K') { // 王
			for (int p = 0; p < 8; p++) {
				int x = i + Kingdx[p];
				int y = j + Kingdy[p];
				if (x >= 1 && x <= n && y >= 1 && y <= m)
					add (get (i, j), get (x, y));
			}
		}
		else if (type == 'N') { // 马
			for (int p = 0; p < 8; p++) {
				int x = i + Knightdx[p];
				int y = j + Knightdy[p];
				if (x >= 1 && x <= n && y >= 1 && y <= m)
					add (get (i, j), get (x, y));
			}
		}
	}
```

最后正常的跑一遍最小斯坦纳树，再统计答案就行了。
```cpp
for (int i = 1; i <= k; i++) f[1 << (i - 1)][a[i]] = 1;
for (int mask = 1; mask < (1 << k); mask ++) {
	for (int i = 1; i <= n * m; i++) {
		for (int j = mask & (mask - 1); j; j = (j - 1) & mask)
			f[mask][i] = min (f[mask][i], f[j][i] + f[mask ^ j][i] - 1);
		if (f[mask][i] < INF) q.push ({f[mask][i], i});
	}
	Dijkstra (mask);
}
for (int i = 1; i <= n * m; i++) ans = min (ans, f[(1 << k) - 1][i]);
cout << (ans == INF ? -1 : ans - 1); // 记得判断无解
```
