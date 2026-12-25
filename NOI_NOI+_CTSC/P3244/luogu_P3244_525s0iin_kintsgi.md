令 $in_i$ 表示节点 $i$ 的入度，则对于不加边的的方案数为 $\prod\limits_{i=2}^nin_i$，即对于除了根节点 $1$ 的所有节点钦定一个父亲。

如果加了一条边，我们要去除包含环的方案数，令环上的点集为 $S$，则含环方案数为 $\dfrac{\prod\limits_{i=2}^nin_i}{\prod\limits_{u\in S}in_u}$，即环上的点的父亲已经唯一确定，只要计算不在环上的点的入度乘积。

现在考虑如何求出含环方案，因为加了一条边 $(s,t)$ 可能一次性产生很多环，令在 $dp_u$ 表示在原图上，$t$ 到 $u$ 的所有路径都为环上点集的方案数，初始 $dp_t=\prod\limits_{i=2}^nin_i$。因为在 DAG 上，可以采用拓扑排序转移：$dp_v=\sum\limits_{(u,v)\in E}\dfrac{dp_u}{in_v}$，最后总方案数减去 $dp_s$ 即是答案，因为 $t$ 到 $s$ 的所有路径加上 $(s,t)$ 必定都是环。

注意的点是，因为不加边的方案数对于任何 $(s,1)$ 的边没有任何影响，也就是没有计算含环方案，我们不用拓扑，便直接输出答案即可。

以下代码片段：


```cpp
void topo() {
	for (int i = 1; i <= n; i ++) if (!in[i]) q.push(i);
	while (!q.empty()) {
		int u = q.front(); q.pop();
		dp[u] = dp[u] * inv[calc[u]] % P;
		for (int i = h[u]; i > 0; i = e[i].nxt) {
			int v = e[i].v; dp[v] = (dp[v] + dp[u]) % P;
			if (-- in[v] == 0) q.push(v);
		}
	}
	
	cout << (all - dp[s] + P) % P << endl;
}

signed main() {
	
	n = read(), m = read(), s = read(), t = read();
	
	inv[0] = inv[1] = 1, calc[t] ++;
	for (int i = 2; i <= n; i ++) inv[i] = inv[P % i] * (P - P / i) % P;
	for (int i = 1; i <= m; i ++) {
		int u = read(), v = read();
		addEdge(u, v), in[v] ++, calc[v] ++;
	}
	
	for (int i = 2; i <= n; i ++) all = all * calc[i] % P;
	
	if (t == 1) cout << all << endl;
	else dp[t] = all, topo();
	
	return 0;
}

```
