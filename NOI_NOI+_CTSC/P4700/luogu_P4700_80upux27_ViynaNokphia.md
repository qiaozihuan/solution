暴力做，直接 $O(n^2)$ 一个深搜。

如果我们需要一个线性的做法的话，那么肯定是不能考虑从西向东深搜的。如果要优化的话，咱可以观察到一个性质，对于所有可以到达点 $v$ 的点，这些点都可以到达点 $v$ 可以到达的点。

这个时候想到什么，拓扑。我们只需要从东侧点（出口）进行拓扑排序就行了啊！环的话，跑一遍 Tarjan 缩个点就可以啦。

很容易想到拿 bitset 维护点集，但是实现不好的话无疑会 RTE/TLE/MLE。怎么办呢？

题目不是一个矩形嘛，里面的边**都不相交**。感性思考一下，你可以发现，如果抛去无法被任何西点到达的东点，那么对于每一个西点，它可以到达的东点必然是一个连续的区间（按照坐标排序）。

那么这个时候只用维护可以到达的区间的东点区间端点，这道题就做完了。

```cpp
inline void cond()
{
	for (int i = 1; i <= n; i++)
		if (!dfn[i] && west_flag[i])
			tarjan(i);
	for (int u = 1; u <= n; u++) {
		for (int v : G[u]) {
			if (sccid[u] != sccid[v]) {
				ng[sccid[v]].push_back(sccid[u]);
				indeg[sccid[u]]++;
			}
		}
	}
	for (int i = 1; i <= n; i++) {
		if (nodes[i].x == a && sccid[i])
			east.push_back(nodes[i]);
	}
	sort(east.begin(), east.end(), [&](const Node& lhs, const Node& rhs) { return lhs.y < rhs.y; });
	for (int i = 0; i < east.size(); i++) {
		east_min[sccid[east[i].id]] = min(i + 1, east_min[sccid[east[i].id]]);
		east_max[sccid[east[i].id]] = i + 1;
	}
}

inline void topo()
{
	queue<int> q;
	for (int i = 1; i <= scccnt; i++)
		if (!indeg[i])
			q.push(i);
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (const int v : ng[u]) {
            // 更新端点
			east_min[v] = min(east_min[v], east_min[u]);
			east_max[v] = max(east_max[v], east_max[u]);
			if (!--indeg[v])
				q.push(v);
		}
	}
}

int main()
{
	cin >> n >> m >> a >> b;
	for (int i = 1; i <= n; i++) {
		nodes[i].id = i;
		cin >> nodes[i].x >> nodes[i].y;
		if (nodes[i].x == 0) {
			west.push_back(nodes[i]);
			west_flag[i] = 1;
		} else if (nodes[i].x == a) {
			east_flag[i] = 1;
		}
	}
	for (int i = 1; i <= m; i++) {
		cin >> u >> v >> k;
		G[u].push_back(v);
		if (k == 2)
			G[v].push_back(u);
	}
	memset(east_min, 0x3f, sizeof east_min);
	cond();
	topo();

	sort(west.begin(), west.end(), [&](const Node& lhs, const Node& rhs) { return lhs.y > rhs.y; });
	for (const Node x : west) {
		if (east_min[sccid[x.id]] > n)
			cout << 0 << '\n';
		else
			cout << east_max[sccid[x.id]] - east_min[sccid[x.id]] + 1 << '\n';
	}
}
```
