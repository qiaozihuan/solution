不错的题目。

一个较为显然的观察是，加边不可能使一个点支配的点变多，只会变少。

考虑先把支配树建出来。对于一个节点 $u$，分析什么时候它的受支配集会发生变化。

第一种情况自然是 $u$ 父亲的受支配集发生了变化，那么显然 $u$ 的受支配集也会发生变化，根据传递性即可得到。

第二种情况就是 $u$ 父亲不支配 $u$ 了，那么如果新加的边为 $s \rightarrow t$，必然有 $1 \rightarrow s \rightarrow t \rightarrow u$ 这一条路径，那么对于每个点，维护去掉该点父亲之后 $1$ 能走到哪些点以及哪些点能走到该点即可。

时间复杂度 $O(n^2+qn)$，瓶颈在于 $n$ 轮 bfs 预处理及查询。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> G[3005], iG[3005], tr[3005];
int n, m, q, dfn[3005], rdfn[3005], fa[3005], hd[3005], d[3005], f[3005], low[3005], siz[3005], tim;
bool sg[3005][3005], gt[3005][3005], vld[3005];
queue<int> Q;
mt19937 eng(time(0));
void dfs(int u){
	dfn[u] = ++tim;
	rdfn[tim] = u;
	for (auto v : G[u]){
		if (!dfn[v]){
			fa[v] = u;
			dfs(v);
		}
	}
}
int find(int x){
	if (f[x] == x)
		return x;
	int res = find(f[x]);
	if (dfn[hd[low[f[x]]]] < dfn[hd[low[x]]])
		low[x] = low[f[x]];
	return f[x] = res;
}
void buildtr(){
	for (int i = 1; i <= n; i++){
		hd[i] = f[i] = low[i] = i;
	}
	for (int t = n; t > 1; t--){
		int u = rdfn[t];
		for (auto v : iG[u]){
			if (!dfn[v])
				continue;
			find(v);
			if (dfn[hd[low[v]]] < dfn[hd[u]])
				hd[u] = hd[low[v]];
		}
		tr[hd[u]].emplace_back(u);
		f[u] = fa[u];
		u = fa[u];
		for (auto v : tr[u]){
			find(v);
			if (u == hd[low[v]])
				d[v] = u;
			else
				d[v] = low[v];
		}
		tr[u].clear();
	}
	for (int i = 2; i <= n; i++){
		int u = rdfn[i];
		if (hd[u] != d[u])
			d[u] = d[d[u]];
	}
	for (int i = n; i > 1; i--){
		int u = rdfn[i];
		++siz[u];
			siz[d[u]] += siz[u];
	}
	++siz[1];
}
void ini(){
	for (int t = 1; t <= n; t++){
		if (d[t] != 1){
			Q.push(1);
			sg[t][1] = 1;
		}
		while (!Q.empty()){
			int u = Q.front();
			Q.pop();
			for (auto v : G[u]){
				if (v == d[t])
					continue;
				if (!sg[t][v]){
					sg[t][v] = 1;
					Q.push(v);
				}
			}
		}
		if (d[t] != t){
			Q.push(t);
			gt[t][t] = 1;
		}
		while (!Q.empty()){
			int u = Q.front();
			Q.pop();
			for (auto v : iG[u]){
				if (v == d[t])
					continue;
				if (!gt[t][v]){
					gt[t][v] = 1;
					Q.push(v);
				}
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> q;
	for (int i = 1; i <= m; i++){
		int u, v;
		cin >> u >> v;
		G[u].emplace_back(v);
		iG[v].emplace_back(u);
	}
	dfs(1);
	buildtr();
//	for (int i = 1; i <= n; i++)
//		cout << d[i] << " ";
//	cout << "\n";
	ini();
	for (int i = 1; i <= n; i++)
		sg[0][i] = 1, gt[1][i] = 0;
//	gt[1][1] = 0;
	while (q--){
		int s, t;
		cin >> s >> t;
		int cnt = 0;
		for (int i = 1; i <= n; i++){
			if (sg[i][s] && gt[i][t])
				vld[i] = 1;
			else
				vld[i] = 0;
		}
		for (int i = 1; i <= n; i++){
			int u = rdfn[i];
			if (vld[d[u]])
				vld[u] = 1;
		}
		for (int i = 1; i <= n; i++)
			if (vld[i])
				++cnt;
	//	for (int i = 1; i <= n; i++)
	//		cout << vld[i] << " ";
	//	cout << "\n";
		cout << cnt << "\n";
	}
	return 0;
}
```
