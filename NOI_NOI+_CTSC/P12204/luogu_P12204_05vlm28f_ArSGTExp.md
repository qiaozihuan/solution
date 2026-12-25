堆料题。

给定 $N$ 个人和 $M$ 个有向关系，每个关系形如 $(a, b)$，表示 **$b$ 会使 $a$ 生气**。要求选出一个委员会满足以下条件：

- 委员会中任意两人之间没有直接生气关系；
- 对于不在委员会中的每个人，至少存在一个委员会成员使其生气。

特别地，题目保证图中**不存在奇数长度的生气环**。

一个**生气环**定义为序列 $x_1 \to x_2 \to \cdots \to x_k \to x_1$，其中 $x_{i+1}$ 使 $x_i$ 生气（$x_{k+1} = x_1$）。

请构造一个符合条件的委员会，或判断其不存在。

对于所有数据，满足：  $1 \leq N \leq 5 \times 10^5, \ 0 \leq M \leq 5 \times 10^5$。

给出 $(a, b)$，建造反图，此时 $0$ 入度点无人使他生气，这些人必须在委员会内部。

错误想法：缩 SCC，由于每个 SCC 均为二分图，按照拓扑序处理 SCC，黑白染色即可。不能存在同色点连接情况，但该方式无法保证。

正确做法仍然缩 SCC，按照拓扑序处理 SCC，SCC 内标记内部 $0$ 入度点做拓扑，剩余部分还是 SCC，随意取一组黑白染色。SCC 内部拓扑只在队列里保留所有染黑的点，对染白的点在染黑点处处理。做完这些步骤后对于所有染黑的点，标记其连向的未处理点染白，删除这些点并撤销其对其他点的入度贡献。

```cpp
using namespace std;
vector<int> G[500010], GG[500010], vs[500010];
int n, m;
int tim, dfn[500010], low[500010], st[500010], bel[500010], hd, cntb;
bool vis[500010];
void Tarjan(int p) {}
int ind[500010], sccind[500010]; bool col[500010];
void dfs(int p) {
	vis[p] = 1;
	for(int i = 0; i < G[p].size(); i++) if(bel[G[p][i]] == bel[p] && !vis[G[p][i]]) vis[G[p][i]] = 1, col[G[p][i]] = col[p] ^ 1, dfs(G[p][i]);
}
void calc(int id) {
	queue<int> q;
	for(int i = 0; i < vs[id].size(); i++) if(!vis[vs[id][i]] && sccind[vs[id][i]] == 0) q.push(vs[id][i]);
	while(!q.empty()) {
		int p = q.front(); q.pop();
		col[p] = vis[p] = 1;
		for(int i = 0; i < G[p].size(); i++) {
			if(bel[G[p][i]] == id && !vis[G[p][i]]) {
				vis[G[p][i]] = 1, col[G[p][i]] = 0;
				for(int j = 0; j < G[G[p][i]].size(); j++) {
					if(bel[G[G[p][i]][j]] != id) continue;
					if(vis[G[G[p][i]][j]]) continue;
					sccind[G[G[p][i]][j]]--;
					if(!sccind[G[G[p][i]][j]]) q.push(G[G[p][i]][j]);
				}
			}
		}
	}
	for(int i = 0; i < vs[id].size(); i++) if(!vis[vs[id][i]]) dfs(vs[id][i]);
	for(int i = 0; i < vs[id].size(); i++) {
		int v = vs[id][i];
		if(col[v]) {
			for(int j = 0; j < G[v].size(); j++) {
				int vv = G[v][j];
				if(!vis[vv]) {
					vis[vv] = 1;
					for(int k = 0; k < G[vv].size(); k++) if(bel[G[vv][k]] == bel[vv]) sccind[G[vv][k]]--;
				}
			}
		}
	}
}
signed main() {
	cin >> n >> m;
	for(int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		G[v].push_back(u);
	}
	for(int i = 1; i <= n; i++) if(!dfn[i]) Tarjan(i);
	for(int i = 1; i <= n; i++) {
		vs[bel[i]].push_back(i);
		for(int j = 0; j < G[i].size(); j++) {
			if(bel[i] != bel[G[i][j]]) GG[bel[i]].push_back(bel[G[i][j]]), ind[bel[G[i][j]]]++;
			else sccind[G[i][j]]++;
		}
	}
	queue<int> q;
	for(int i = 1; i <= cntb; i++) if(!ind[i]) q.push(i);
	while(!q.empty()) {
		int p = q.front(); q.pop();
		calc(p); // calc scc p
		for(int i = 0; i < GG[p].size(); i++) {
			ind[GG[p][i]]--;
			if(ind[GG[p][i]] == 0) q.push(GG[p][i]);
		}
	}
	int s = 0;
	for(int i = 1; i <= n; i++) s += col[i];
	cout << s << '\n';
	for(int i = 1; i <= n; i++) if(col[i]) cout << i << ' ';
	return 0;
}
```
