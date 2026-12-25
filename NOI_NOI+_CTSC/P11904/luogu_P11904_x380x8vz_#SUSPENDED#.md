马上要 CSP-S 2025 了，听说赛前写题解可以涨 rp。

---

Solution：

看到这个题面，其实我的脑子是空白的。所以考虑从部分分启发至正解。

---

考虑图是一个 DAG 的时候怎么做：

由于图是一个 DAG，那么存在明显的按反拓扑序 dp 的做法：设 $f_u$ 表示从 $u$ 出发到终点所需的最小代币的数量。所以对于除了终点以外的每个点 $u$，都有如下两种转移：

- 随机前往下一个点，最坏情况下需要花费 $\max\limits_{(u,v)\in E} f_v$ 个币。
- 支付一个币，选择前往花费最小的点，花费 $\min\limits_{(u,v)\in E} f_v+1$ 个币。

转移直接在这两个花费中取一个较小值即可：

$$f_u=\min(\max\limits_{(u,v)\in E} f_v,\min\limits_{(u,v)\in E} f_v+1)$$

---

存在环了之后，我们似乎找不到一个固定的 dp 顺序。不妨借鉴求解最短路问题时，我们仿照距离从小到大依次确定的思路，按 $f_u$ 从小到大转移。一个点 $u$ 仍然是只有两种决策：要么随机走，转移到某个使得 $f_u=f_v$ 的点 $v$；要么付一个币选点走，即 $f_u=f_v+1$。

既然如此，我们需要考虑转移顺序：首先假设我们已经计算出了所有满足 $f_u<x$ 的点 $u$，那么剩下来的点至少要花 $x$ 个币。此时我们要确定所有满足 $f_u=x$ 的点。而且易得最重要的是，在这些点中，仅最优策略为随机走的点可以由最优策略为付币的点转移过来。

所以我们只能先确定最优策略为付币的点，再确定最优策略为随机走的点。

- 对于最优策略为付币的点，我们只需要遍历所有未确定 $f$ 值的点 $u$，如果点 $u$ 的后继中存在点 $v$ 满足 $f_u<x$，那么其最优策略就是付币，而且得到 $f_u=x$。
- 对于最优策略为随机走的点，因为我们只要求从 $u$ 开始随机走，在遇到某个答案已经确定的点 $v$，不会走到某个不可达 $t$ 的点。这等价于我们只在 $u \rightarrow v$ 路径中随机走，因此途中不能到达不可达 $t$ 的点，但在到达 $v$ 之后是可以花币的。因此只需要删去图中所有已经确定答案的点，遍历剩下的 $u$，从 $u$ 开始 dfs。如果 $u$ 可以到达某个不能到达 $t$ 的点，就说明 $f_u>x$。由于此时图中最大的 $f$ 值为 $x$，所以 $f_u=x$。
---


但是很明显，$f_u<n$，上述 dp 一共会进行 $n$ 轮。每轮中，确定最优策略为付币的点是 $O(n)$ 的，确定最优策略为随机走的点是 $O(n^2(n+m))$ 的，所以总时间复杂度是 $O(n^2m)$ 的，无法通过。

考虑优化，因为我们的复杂度瓶颈是确定随机走的点时大量的 dfs，所以我们考虑记所有不可达 $t$ 的点集为 $T$，在反图上以 $T$ 为起点进行 dfs，那么 $T$ 可达的点就对应不能随机游走的点，更新剩下的点的 $f$ 值即可。

时间复杂度是 $O(n(n+m))$ 的，可以通过。

---

Main code：

```cpp
const int N = 3005, inf = 0x3f3f3f3f;
int n, m, s, t, vis[N], rch[N], f[N];
vector <vector<int> > G, RG;
void dfs(int u) {
	vis[u] = 1;
	for(int v : G[u]) if(!vis[v]) dfs(v);
}
void dfs2(int u) {
	vis[u] = 1;
	for(int v : RG[u]) if(!vis[v] && f[v] == inf) dfs2(v);
}
int main() {
	n = read(), m = read();
	G.resize(n + 1), RG.resize(n + 1);
	for(int i = 1; i <= m; i++) {
		int u = read(), v = read();
		G[u].pb(v), RG[v].pb(u);
	}
	s = read(), t = read();
	for(int i = 1; i <= n; i++) {
		memset(vis, 0, sizeof(vis));
		dfs(i);
		if(vis[t]) rch[i] = 1;
	}
	memset(f, inf, sizeof(f));
	f[t] = 0;
	for(int x = 0; x <= n; x++) {
		if(x > 0) {
			for(int i = 1; i <= n; i++) {
				if(f[i] != inf) continue;
				for(int u : G[i]) if(f[u] < x) { f[i] = x; break; }
			}
		}
		memset(vis, 0, sizeof(vis));
		for(int i = 1; i <= n; i++) if(!rch[i]) dfs2(i);
		for(int i = 1; i <= n; i++) if(f[i] == inf && !vis[i]) f[i] = x;
	}
	printf("%d\n", (f[s] == inf ? -1 : f[s]));
	return 0;
}
```
